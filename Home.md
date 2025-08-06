# FuzzGIU wiki

这个文档中将介绍fuzzGIU的部分实现细节和插件开发相关内容。

# 实现细节

本章节中将介绍fuzzGIU的部分实现细节，从而让读者理解工具的工作原理，更好地进行插件的开发。

## 模糊测试相关结构体

fuzzGIU为了描述模糊测试的流程，定义了一套结构体，在`components/fuzzTypes/fuzzTypes.go`中。

`fuzzTypes` 包定义了模糊测试框架中所有核心数据结构，是连接框架各模块（预处理、请求发送、响应处理、插件系统等）的 "数据骨架"。这些结构体封装了测试任务的配置、请求 / 响应数据、插件信息及动态行为控制等关键信息，支撑起整个模糊测试流程的数据流和控制流。

### 核心基础类型

#### 1. `Plugin`：插件元数据结构

```go
type Plugin struct {
    Name string  // 插件名称
    Args []any   // 插件参数列表
}
```

**作用**：标准化插件的表示形式，为框架的扩展性提供基础

- `Name`：标识插件类型（如生成器、处理器、反应器等）
- `Args`：存储插件所需的参数，支持任意类型（通过 `any` 实现灵活性）
- 应用场景：payload 生成器（`PayloadTemp.Generators`）、payload 处理器（`PayloadTemp.Processors`）、自定义反应器（`Fuzz.React.Reactor`）等

#### 2. `Range`：数值范围类型

```go
type Range struct {
    Upper int  // 范围上限（闭合）
    Lower int  // 范围下限（闭合）
}
```

**作用**：表示整数的区间范围，用于响应匹配和过滤

- 应用场景：匹配响应状态码（`Match.Code`）、响应大小（`Match.Size`）、响应时间（`Match.Time`）等数值型条件
- 示例：`Range{Lower:200, Upper:299}` 表示匹配 200~299 的 HTTP 状态码

### 请求与响应相关类型

#### 3. `HTTPSpec`：HTTP 请求规范

```go
type HTTPSpec struct {
    Method     string   // HTTP方法（GET/POST等）
    Headers    []string // 请求头列表（格式："Key: Value"）
    Version    string   // HTTP版本（如"HTTP/1.1"）
    ForceHttps bool     // 是否强制使用HTTPS
}
```

**作用**：定义 HTTP 请求的核心规范，与 URL 和请求体共同构成完整请求

#### 4. `Req`：请求对象

```go
type Req struct {
    URL      string   // 请求URL
    HttpSpec HTTPSpec // HTTP请求规范（方法、头、版本等）
    Data     string   // 请求体数据（POST/PUT等方法使用）
}
```

**作用**：封装一个完整的请求，作为模糊测试的 "攻击载体"

- 包含 URL、HTTP 方法、头、请求体等所有请求必要信息
- 支持在预处理阶段被模糊测试关键字替换（生成实际攻击请求）

#### 5. `Resp`：响应对象

```go
type Resp struct {
    HttpResponse      *http.Response // 原始HTTP响应对象
    ResponseTime      time.Duration  // 响应时间
    Size              int            // 响应体大小（字节）
    Words             int            // 响应体单词数
    Lines             int            // 响应体行数
    HttpRedirectChain string         // HTTP重定向链（用箭头分隔）
    RawResponse       []byte         // 原始响应字节流
    ErrMsg            string         // 错误信息（请求失败时非空）
}
```

**作用**：记录请求后的响应数据，是模糊测试的核心分析对象

- 包含原始响应（`HttpResponse`、`RawResponse`）和衍生指标（大小、响应时间等）
- 支持错误追踪（`ErrMsg`）和重定向链记录（`HttpRedirectChain`），便于问题定位

#### 6. `SendMeta`：请求发送元数据

```go
type SendMeta struct {
    Request             *Req   // 待发送的请求
    Proxy               string // 代理服务器地址
    HttpFollowRedirects bool   // 是否自动跟随重定向
    Retry               int    // 错误重试次数
    RetryCode           string // 触发重试的状态码条件
    RetryRegex          string // 触发重试的响应内容正则
    Timeout             int    // 请求超时时间（毫秒）
}
```

**作用**：整合请求本身与发送控制参数，作为请求发送阶段的输入

- 控制请求发送策略：代理、超时、重试规则等
- 关联请求对象（`Request`）与发送配置，隔离请求内容与发送逻辑

### 响应处理与动态行为类型

#### 7. `Reaction`：响应动作指令

```go
type Reaction struct {
    Flag   uint32  // 动作标志位（控制后续行为）
    Output struct { // 输出信息
        Msg       string // 输出内容
        Overwrite bool   // 是否覆盖默认输出
    }
    NewJob *Fuzz // 新增任务（递归测试时使用）
    NewReq *Req  // 新增请求（动态生成新请求时使用）
}
```

**作用**：定义响应处理后的动作指令，实现测试流程的动态控制

- **核心字段**：`Flag`（通过位运算组合多种动作）

- **动作类型（对应常量定义）**：

  ```go
  // Reaction使用的flag
  const (
      ReactOutput   = 0x1  // 需要输出
      ReactAddJob   = 0x2  // 添加新任务
      ReactStopJob  = 0x4  // 停止当前任务
      ReactExit     = 0x8  // 退出程序
      ReactFiltered = 0x10 // 响应被过滤
      ReactMatch    = 0x20 // 响应匹配成功
      ReactAddReq   = 0x40 // 添加新请求
  )
  ```

  **作用**：通过位运算组合多个动作，实现响应处理的灵活控制

#### 8. `Match`：响应匹配 / 过滤规则

```go
type Match struct {
    Code  []Range // 匹配的状态码范围
    Lines []Range // 匹配的响应行数范围
    Words []Range // 匹配的响应单词数范围
    Size  []Range // 匹配的响应大小范围
    Regex string  // 匹配的响应内容正则
    Mode  string  // 匹配模式（"or"表示任一条件满足即匹配）
    Time  struct { // 匹配的响应时间范围
        Lower time.Duration
        Upper time.Duration
    }
}
```

**作用**：定义响应的匹配 / 过滤条件，用于筛选感兴趣的响应

- 支持多维度匹配：状态码、大小、内容、响应时间等
- `Mode="or"` 时采用 "或逻辑"（任一条件满足即匹配），默认采用 "与逻辑"（所有条件满足才匹配）
- 应用场景：`Fuzz.React.Matcher`（定义需要关注的响应）和 `Fuzz.React.Filter`（定义需要过滤的响应）

### Payload 与任务配置类型

#### 9. `PayloadTemp`：Payload 模板配置

```go
type PayloadTemp struct {
    Generators PlGen    // Payload生成器（来源）
    Processors []Plugin // Payload处理器（加工逻辑）
    PlList     []string // 实际使用的Payload列表
}
```

**作用**：管理单个模糊测试关键字的 Payload 生命周期

- `Generators`：定义 Payload 的生成方式（如从字典文件、插件生成）
- `Processors`：定义 Payload 的加工逻辑（如编码、变形等）
- `PlList`：最终生成并处理后的 Payload 列表，用于替换请求中的关键字

#### 10. `OutputSettings`：输出配置

```go
type OutputSettings struct {
    Verbosity    int    // 输出详细程度（0=简洁，1=详细等）
    IgnoreError  bool   // 是否忽略错误响应（不输出）
    OutputFormat string // 输出文件格式（如"json"、"txt"）
    OutputFile   string // 输出文件路径
    NativeStdout bool   // 是否输出到原生标准输出（而非UI界面）
}
```

**作用**：控制测试结果的输出行为，平衡信息展示与性能

- 支持多目标输出：文件、UI 界面、原生 stdout
- 可通过 `Verbosity` 控制输出细节，`IgnoreError` 过滤冗余错误信息

#### 11. `Fuzz`：模糊测试任务配置

```go
type Fuzz struct {
    Preprocess struct { // 预处理阶段配置
        PlTemp        map[string]PayloadTemp // 关键字-Payload映射
        Preprocessors []Plugin               // 全局预处理器
        Mode          string                 // 模糊模式（sniper/clusterbomb等）
        ReqTemplate   Req                    // 请求模板（含模糊关键字）
    }
    Send struct { // 发送阶段配置
        Proxies             []string // 代理列表（轮询使用）
        HttpFollowRedirects bool     // 是否跟随重定向
        Retry               int      // 重试次数
        // 其他发送配置（超时、重试条件等）
    }
    React struct { // 响应阶段配置
        Reactor          string         // 自定义反应器插件
        OutSettings      OutputSettings // 输出设置
        Filter           Match          // 过滤规则
        Matcher          Match          // 匹配规则
        RecursionControl struct {       // 递归测试控制
            RecursionDepth    int     // 当前递归深度
            MaxRecursionDepth int     // 最大递归深度
            Keyword           string  // 递归关键字
            StatCodes         []Range // 触发递归的状态码
            // 其他递归配置（触发正则、分隔符等）
        }
    }
    Misc struct { // 杂项配置
        PoolSize int // 协程池大小（并发数）
        Delay    int // 请求间隔时间（毫秒，控制速率）
    }
}
```

**作用**：整合模糊测试任务的所有配置，是单个测试任务的完整描述

- 按测试流程分为三个核心阶段配置：
  - `Preprocess`：定义关键字、Payload、请求模板和模糊模式
  - `Send`：定义请求发送策略（代理、超时、重试等）
  - `React`：定义响应处理逻辑（匹配、过滤、输出、递归等）
- `Misc` 控制任务的并发和速率，避免压垮目标系统

## 模糊测试调度框架

fuzzGIU将整个模糊测试过程分为3个阶段：**预处理阶段**、**发送阶段**与**反应阶段**。在`compnents/fuzz/stageXXX`目录下可以找到对应阶段的代码。

![stages.PNG (349×428)](https://raw.githubusercontent.com/nostalgist134/FuzzGIU/refs/heads/main/imgs/stages.PNG)

3个模糊测试阶段通过`fuzz`包中的`fuzz.go`组织调度，这个文件中最重要的是`doFuzz`函数，其函数原型为

```go
func doFuzz(fuzz1 *fuzzTypes.Fuzz, jobId int) time.Duration {
	// ...
}
```

这个函数用于处理并执行单个fuzz任务，并返回执行时间。其执行流程如下图

![doFuzz函数执行流程](https://raw.githubusercontent.com/nostalgist134/FuzzGIU/refs/heads/main/imgs/doFuzz.png)

`doFuzz` 函数是模糊测试任务的核心执行逻辑，负责单个模糊测试任务的完整生命周期管理，包括初始化、任务生成、并发执行、结果处理等。其执行流程可细分为 **10 个关键阶段**，每个阶段都有明确的职责和逻辑衔接，以下是详细拆解：

### **阶段 1：初始化与递归深度检查**

```go
timeStart := time.Now()
// 判断递归深度
if fuzz1.React.RecursionControl.RecursionDepth > fuzz1.React.RecursionControl.MaxRecursionDepth {
    return time.Since(timeStart)
}
```

- **作用**：记录任务开始时间，防止递归测试超出最大深度（避免无限递归）。
- **细节**：若当前递归深度已超过配置的`MaxRecursionDepth`，直接返回执行时间（0 或极小值），终止该任务。

### **阶段 2：协程池初始化 / 调整**

```go
if Rp == nil {
    Rp = rp.New(fuzz1.Misc.PoolSize)
    Rp.Start()
} else {
    Rp.Resize(fuzz1.Misc.PoolSize)
}
```

- **作用**：初始化或调整并发任务池（协程池），控制并行执行的任务数量。
- **细节**：
  - 首次执行时，根据配置的`PoolSize`创建新协程池并启动。
  - 非首次执行时（如递归任务），动态调整协程池大小以匹配当前任务配置。

### **阶段 3：任务预处理**

```go
fuzz1 = stagePreprocess.Preprocess(fuzz1, fuzz1.Preprocess.Preprocessors)
```

- **作用**：对模糊测试任务进行前置处理，为后续 Payload 生成和请求发送做准备。

- 可能的预处理操作

  ：

  - 解析原始请求模板（如 HTTP 方法、URL、 Headers 等）。
  - 初始化模糊关键字（待替换的变量）与 Payload 列表的映射关系。
  - 执行配置的预处理插件（如编码转换、格式校验等）。

### **阶段 4：模糊模式与任务数量计算**

```go
keywords := make([]string, 0)
loopLen := int64(1)
if len(fuzz1.Preprocess.PlTemp) == 0 {
    output.Log(fmt.Sprintf("job#%d has no fuzz keyword, skip", jobId), common.OutputToWhere)
    return time.Since(timeStart)
}
// 根据模糊模式计算loopLen（总任务数）
```

- **作用**：确定模糊测试的模式（如`sniper`/`clusterbomb`等），并计算总任务数量（`loopLen`）。
- **关键逻辑**：
  - 若没有模糊关键字（`PlTemp`为空），直接记录日志并终止任务。
  - 遍历所有模糊关键字，根据模式计算总任务数：
    - **sniper 模式**：每次替换一个关键字位置，总任务数 = 单个关键字的 Payload 数量 × 该关键字在请求中的出现次数。
    - **clusterbomb 模式**：生成所有关键字 Payload 的笛卡尔积，总任务数 = 各关键字 Payload 数量的乘积。
    - **pitchfork 模式**：同步替换所有关键字（以下标对齐），总任务数 = 最短 Payload 列表的长度。
    - **pitchfork-cycle 模式**：同步替换但短列表循环复用，总任务数 = 最长 Payload 列表的长度。

### **阶段 5：任务计数器初始化**

```go
output.SetTaskCounter(loopLen)
output.ClearTaskCounter()
```

- **作用**：初始化任务计数系统，用于跟踪总任务数和已完成任务数。
- **细节**：`SetTaskCounter`设置总任务量，`ClearTaskCounter`重置已完成计数（确保与当前任务匹配）。

### **阶段 6：模板解析与插件初始化**

```go
// 请求模板解析
reqTemplate := common.ParseReqTemplate(&fuzz1.Preprocess.ReqTemplate, keywords)
// 反应器插件初始化
var reactPlugin fuzzTypes.Plugin
if fuzz1.React.Reactor != "" {
    reactPlugin = plugin.ParsePluginsStr(fuzz1.React.Reactor)[0]
    // 安全检查：防止插件路径包含../或/..（路径遍历攻击）
}
// Payload处理器插件初始化
var plProcessorPlugins = make([][]fuzzTypes.Plugin, len(keywords))
for i, keyword := range keywords {
    plProcessorPlugins[i] = fuzz1.Preprocess.PlTemp[keyword].Processors
}
```

- **作用**：解析请求模板、加载并验证插件，为 Payload 处理和结果反应做准备。
- **关键操作**：
  - `ParseReqTemplate`：将原始请求模板转换为可替换 Payload 的结构化模板（标记关键字位置）。
  - 反应器插件（`reactPlugin`）：定义如何处理请求结果（如生成新任务、停止测试等）。
  - Payload 处理器插件：对原始 Payload 进行加工（如编码、变形等）。

### **阶段 7：URL Scheme 缓存优化**

```go
uScheme := tryGetUrlScheme(&fuzz1.Preprocess.ReqTemplate, keywords)
```

- **作用**：缓存 URL 的 scheme（如`http`/`https`），减少请求发送时的重复解析开销。
- **优化逻辑**：若 scheme 中不包含模糊关键字（即不会被 Payload 替换），则缓存；否则不缓存（因会动态变化）。

### **阶段 8：主循环生成并提交任务**

```go
for i := int64(0); i < loopLen; i++ {
    // 1. 获取SendMeta对象（从对象池复用，减少GC）
    send := (SendMetaPool.Get()).(*fuzzTypes.SendMeta)
    // 2. 配置发送参数（超时、重试、代理等）
    send.Timeout = fuzz1.Send.Timeout
    send.Proxy = fuzz1.Send.Proxies[i%int64(len(fuzz1.Send.Proxies))] // 代理轮询
    // 3. 根据模式生成当前循环的Payload组合
    payloadEachKeyword := generatePayloadsByMode(fuzz1, keywords, i)
    // 4. 定义任务函数（核心逻辑）
    task = func() *fuzzTypes.Reaction {
        // a. 处理Payload（应用处理器插件）
        processedPayloads := processPayloads(payloadEachKeyword, plProcessorPlugins)
        // b. 替换Payload到请求模板
        send.Request = replacePayloadsInTemplate(reqTemplate, processedPayloads)
        // c. 发送请求
        resp := stageSend.SendRequest(send, uScheme)
        // d. 生成反应（根据响应和反应器插件）
        reaction := stageReact.React(...)
        // e. 回收SendMeta对象
        SendMetaPool.Put(send)
        // f. 更新已完成任务计数
        output.AddTaskCounter()
        return reaction
    }
    // 5. 提交任务到协程池（失败则处理结果队列）
    if trySubmit(task, fuzz1, reactPlugin) {
        Rp.Clear()
        return time.Since(timeStart)
    }
    // 6. 处理已完成任务的结果（避免队列堆积）
    processCompletedTasks(Rp, &jobStop)
    // 7. 按配置延迟发送（控制请求频率）
    time.Sleep(time.Millisecond * time.Duration(fuzz1.Misc.Delay))
}
```

- **作用**：循环生成 Payload 组合，创建任务并提交到协程池，同时处理已完成任务的结果。

### **阶段 9：等待所有任务完成并处理剩余结果**

```go
// 等待协程池所有任务完成
for !Rp.Wait(time.Millisecond * 10) {
    for r := Rp.GetSingleResult(); r != nil; r = Rp.GetSingleResult() {
        if handleReaction(r, fuzz1, reactPlugin) {
            Rp.Clear()
            return time.Since(timeStart)
        }
    }
}
// 处理最后剩余的结果
for r := Rp.GetSingleResult(); r != nil; r = Rp.GetSingleResult() {
    if handleReaction(r, fuzz1, reactPlugin) {
        Rp.Clear()
        return time.Since(timeStart)
    }
}
```

- **作用**：确保所有提交的任务执行完成，并处理最后剩余的结果（反应）。
- **细节**：
  - `Rp.Wait`循环等待协程池任务完成，同时持续处理中间结果。
  - 最终遍历结果队列，处理所有未被处理的反应（如新增任务、停止信号等）。

### **阶段 10：返回任务执行时间**

```go
return time.Since(timeStart)
```

- **作用**：返回从任务开始到所有处理完成的总耗时，用于统计和日志记录。

## 各模糊测试阶段工作原理

### 预处理阶段

预处理阶段是模糊测试流程的**数据准备核心**，位于`components/fuzz/stagePreprocess`中。通过 `payloadGenerator`、`payloadProcessor` 和 `preprocessor` 三个模块的协作，将原始测试配置转换为可直接用于攻击请求的高质量 Payload。其核心目标是：根据用户配置生成原始 Payload，通过加工处理适配目标系统，并最终为请求替换阶段提供就绪的攻击载荷。以下是其工作原理的详细总结：

#### 阶段核心目标与定位

预处理阶段处于模糊测试流程的**初始环节**，上接用户配置（如模糊关键字、Payload 生成规则、加工需求），下连请求发送阶段（将处理后的 Payload 替换到请求模板中）。它解决了两个关键问题：

1. 如何从多样化的来源（文件字典、插件生成）获取原始 Payload；
2. 如何将原始 Payload 加工为适配目标系统的形式（如编码、变形、拼接），确保攻击有效性。

#### 核心模块协作流程

预处理阶段的工作通过三个模块的有序执行完成，形成 “配置解析→原始 Payload 生成→Payload 加工→就绪输出” 的完整链路：

##### 入口控制：`preprocessor` 模块（流程调度核心）

**核心文件**：`preprocessor.go`
**核心函数**：`Preprocess(fuzz *fuzzTypes.Fuzz, preprocessors []fuzzTypes.Plugin) *fuzzTypes.Fuzz`
**主要职责**：

- **全局配置预处理**：执行预处理器插件（`preprocessors`），动态调整测试配置（如修改请求模板、更新模糊模式、调整生成规则等），确保配置适配测试场景。
- **Payload 生成触发**：遍历所有模糊关键字（`fuzz.Preprocess.PlTemp`），为每个关键字调用 `payloadGenerator` 模块生成原始 Payload 列表（`PlList`），并填充到配置结构中。
- **数据流转控制**：作为预处理阶段的入口，串联 “配置调整” 与 “Payload 生成”，输出包含原始 Payload 的中间配置。

##### 原始 Payload 生成：`payloadGenerator` 模块

**核心文件**：`payloadGenerator.go`
**核心函数**：`GeneratePayloads(payloadGenerator fuzzTypes.PlGen) []string`
**主要职责**：根据生成器配置（`fuzzTypes.PlGen`）生成原始 Payload 列表，支持多样化来源：

- **文件字典（wordlist）**：通过 `readLines` 和 `getPayloadsWordlist` 函数从本地文件读取 Payload，支持多文件合并，自动过滤空行。

- **插件生成（plugin）**

  使用`generatePayloadsPlugin`函数调用插件生成 Payload，内置支持：

  - 整数序列生成（`int`插件）：按范围和进制生成整数字符串（如 10 进制 1-10、16 进制 a-f）；
  - 字符串全排列（`permute`插件）：非递归算法生成字符全排列，支持数量限制；
  - 自定义插件：通过 `plugin.PayloadGenerator` 接口扩展生成逻辑（如随机字符串、漏洞特征 Payload 等）。

- **边界保障**：确保生成的 Payload 列表非空（空列表时自动添加空字符串），避免后续流程异常。

##### Payload 加工处理：`payloadProcessor` 模块

**核心文件**：`payloadProcessor.go`
**核心函数**：`PayloadProcessor(payload string, plugins []fuzzTypes.Plugin) string`
**主要职责**：对原始 Payload 进行加工处理，使其适配目标系统的解析规则，提升攻击有效性：

- 内置加工逻辑

  ：支持常用 Payload 变形需求：

  - 编码转换：URL 编码（`urlencode`）、Base64 编码（`base64`）；
  - 字符处理：转义双引号（`addslashes`）、清理冗余斜杠（`stripslashes`）；
  - 结构调整：添加后缀（`suffix`）、重复拼接（`repeat`）等。

- **自定义加工扩展**：通过插件接口支持复杂需求，将当前 Payload 作为首个参数传入插件，实现动态变形（如加密、多步编码组合等）。

- **顺序执行**：按插件列表顺序依次加工，支持组合逻辑（如 “Base64 编码→URL 编码→添加后缀”）。

### 发送阶段

请求发送阶段是模糊测试流程的**执行核心**，负责将预处理阶段生成的就绪请求（包含加工后的 Payload）发送到目标系统，并将响应数据结构化后传递给后续的响应处理阶段。该阶段的核心目标是：**精准执行请求发送逻辑，适配多种协议，处理发送过程中的异常（超时、重试等），并返回统一格式的响应数据**。其中，`SendRequest` 函数是该阶段的核心实现，下文将详细解析其工作原理。

#### 请求发送阶段的整体定位与核心目标

请求发送阶段处于模糊测试流程的**中间枢纽**：

- 上接预处理阶段：接收经过加工的请求模板（`Req`）和发送配置（超时、代理、重试策略等）；
- 下连响应处理阶段：将发送结果（响应数据或错误信息）封装为标准化的 `Resp` 结构，供 `stageReact` 模块分析。

该阶段的核心目标包括：

1. **多协议支持**：适配 HTTP/HTTPS、WebSocket（WS/WSS）、DNS 等多种协议，满足不同测试场景需求；
2. **发送策略控制**：实现超时控制、代理转发、自动重试等功能，确保请求执行的稳定性；
3. **响应标准化**：将不同协议的响应数据转换为统一格式，简化后续处理逻辑；
4. **性能优化**：通过缓存、对象复用等机制减少冗余操作（如重复解析 URL），提升发送效率。

#### 核心数据结构：请求发送的 “配置载体”

请求发送阶段的核心数据交互通过 `SendMeta` 结构体实现，它是连接预处理配置与发送逻辑的桥梁：

```go
type SendMeta struct {
    Request             *Req   // 预处理后的请求对象（含Payload）
    Proxy               string // 代理服务器地址（如"http://127.0.0.1:8080"）
    HttpFollowRedirects bool   // 是否自动跟随HTTP重定向
    Retry               int    // 错误重试次数
    RetryCode           string // 触发重试的HTTP状态码条件（如"500,502"）
    RetryRegex          string // 触发重试的响应内容正则条件
    Timeout             int    // 请求超时时间（毫秒）
}
```

- `Request`：包含待发送的请求细节（URL、方法、头、请求体等），由预处理阶段生成；
- 其他字段：控制发送行为的策略配置，确保请求按预期执行（如通过代理绕过目标限制，通过重试处理临时网络错误）。

#### 核心函数解析：`SendRequest` 工作原理

`SendRequest` 函数是请求发送阶段的**执行入口**，负责根据协议类型路由请求、执行发送逻辑，并返回标准化响应。其函数签名如下：

```go
func SendRequest(meta *fuzzTypes.SendMeta, scheme string) *fuzzTypes.Resp
```

##### 协议识别与性能优化：`scheme` 处理

```go
var uScheme string
if scheme != "" {
    uScheme = scheme  // 使用预处理阶段缓存的scheme，避免重复解析
} else {
    u, err := url.Parse(meta.Request.URL)  // 解析URL获取协议类型
    if err != nil {  // URL解析失败，返回错误响应
        retResp = &fuzzTypes.Resp{ErrMsg: err.Error()}
        return retResp
    }
    uScheme = u.Scheme
}
```

**核心优化**：复用预处理阶段通过`fuzz.go`文件中 `tryGetUrlScheme` 缓存的 `scheme`（协议类型），避免重复调用 `url.Parse` 解析 URL，减少性能开销。
**协议类型**：`uScheme` 可能为 `http`、`https`、`ws`、`wss`、`dns` 或自定义协议（通过插件扩展）。

#### 协议路由：按协议类型分发请求

`SendRequest` 根据 `uScheme`（协议类型）将请求路由到对应的发送器，实现多协议支持：

```go
switch uScheme {
case "http", "https", "":  // HTTP/HTTPS协议（空scheme默认按HTTP处理）
    resp, sendErr := sendRequestHttp(
        meta.Request, meta.Timeout, meta.HttpFollowRedirects,
        meta.Retry, meta.RetryCode, meta.RetryRegex, meta.Proxy
    )
    // 错误处理：将发送错误记录到响应中
    if sendErr != nil && resp != nil && resp.ErrMsg == "" {
        resp.ErrMsg = sendErr.Error()
    }
    retResp = resp

case "ws", "wss":  // WebSocket协议
    retResp = sendRequestWs(meta.Request, meta.Timeout, meta.Retry, meta.RetryRegex)

case "dns":  // DNS协议
    retResp = sendRequestDns(meta.Request, meta.Timeout)

default:  // 自定义协议（通过插件扩展）
    p := fuzzTypes.Plugin{Name: uScheme}
    retResp = plugin.SendRequest(p, meta)
}
```

##### HTTP/HTTPS 协议发送（最核心场景）

`sendRequestHttp` 函数处理 HTTP/HTTPS 请求，支持丰富的发送策略：

- **超时控制**：通过 `meta.Timeout` 限制请求执行时间，避免长期阻塞；
- **重定向处理**：根据 `meta.HttpFollowRedirects` 决定是否自动跟随 3xx 重定向，并记录重定向链（`HttpRedirectChain`）；
- **重试机制**：当请求失败、响应状态码匹配 `RetryCode` 或响应内容匹配 `RetryRegex` 时，自动重试 `meta.Retry` 次；
- **代理支持**：通过 `meta.Proxy` 配置代理服务器，实现请求转发（如通过 Burp Suite 抓包分析）。

##### 其他协议发送

- **WebSocket（WS/WSS）**：`sendRequestWs` 处理 WebSocket 握手与消息交互，支持超时和重试配置；
- **DNS**：`sendRequestDns` 执行 DNS 查询，获取解析结果；
- **自定义协议**：通过插件机制扩展（如 FTP、SMTP 等），`plugin.SendRequest` 调用对应插件的发送逻辑。

#### 响应标准化与错误处理

无论哪种协议，`SendRequest` 最终返回统一格式的 `Resp` 结构体，确保后续响应处理阶段无需关注协议差异：

```go
// 确保响应非空，避免后续空指针异常
if retResp == nil {
    return &fuzzTypes.Resp{ErrMsg: "nil response"}
}
// 确保原始响应字节流非空
if retResp.RawResponse == nil {
    retResp.RawResponse = []byte("")
}
return retResp
```

`Resp` 结构体包含关键响应信息：

- 原始数据：`HttpResponse`（HTTP 原始响应）、`RawResponse`（原始字节流）；
- 衍生指标：`ResponseTime`（响应时间）、`Size`（响应大小）、`Lines`/`Words`（响应内容统计）；
- 错误信息：`ErrMsg` 记录发送过程中的错误（如超时、连接失败等）。

### 反应阶段

反应阶段是模糊测试流程的**动态控制核心**，负责根据目标系统的响应结果调整测试策略，实现任务扩展、结果筛选和流程控制。该阶段通过 `stageReact.React` 函数（位于`fuzz/stageReact`包中）生成响应动作指令（`Reaction`），通过 `fuzz.handleReaction` 函数（位于`fuzz`包中）执行这些指令，形成 “响应分析→动作生成→动作执行” 的完整闭环。其核心目标是：**基于响应数据动态优化测试流程，提升漏洞发现效率，实现测试的智能化与自动化**。

####  `stageReact.React`：响应分析与动作指令生成

`React` 函数是反应阶段的 “决策中心”，根据响应数据、测试配置和插件逻辑生成具体的动作指令（`Reaction`）。其函数签名为：

```go
func React(fuzz1 *fuzzTypes.Fuzz, reqSend *fuzzTypes.Req, resp *fuzzTypes.Resp,
    reactPlugin fuzzTypes.Plugin, keywordsUsed []string, payloadEachKeyword []string,
    recursionPos []int) *fuzzTypes.Reaction
```

##### 递归任务生成：动态扩展测试深度

递归用于进行深度模糊测试，`React` 函数会根据响应条件生成新的递归任务：

```go
if fuzz1.React.RecursionControl.RecursionDepth < fuzz1.React.RecursionControl.MaxRecursionDepth &&
    (resp.HttpResponse != nil && valInRanges(resp.HttpResponse.StatusCode, fuzz1.React.RecursionControl.StatCodes) ||
    common.RegexMatch(resp.RawResponse, fuzz1.React.RecursionControl.Regex)) && recursionPos != nil {
    // 复制当前任务配置
    recursionJob = common.CopyFuzz(fuzz1)
    // 递增递归深度，避免无限递归
    recursionJob.React.RecursionControl.RecursionDepth++
    // 在请求各字段中插入新模糊关键字
    recursionJob.Preprocess.ReqTemplate.URL, currentPos = insertRecursionMarker(...)
    // 处理Method、Headers、Data等其他字段...
}
```

**触发条件**：

- 当前递归深度未达配置的最大值（`MaxRecursionDepth`）；
- 响应状态码匹配递归状态码范围（`StatCodes`），或响应内容匹配递归正则（`Regex`）；
- 存在有效的递归位置标记（`recursionPos`，记录 Payload 替换位置）。

**生成过程**：

- 复制当前任务配置（`fuzz1`）生成新任务（`recursionJob`）；
- 通过 `insertRecursionMarker` 函数在请求的 URL、HTTP 方法、头、数据等字段中插入新的模糊关键字（`recKeyword`），为下一轮测试准备新的请求模板；
- 新任务将被添加到任务队列，实现测试深度的动态扩展。

##### 响应匹配与过滤：筛选有价值结果

`React` 函数通过 `matchResponse` 函数判断响应是否符合预期，决定是否输出结果或过滤冗余数据：

```go
// 调用matchResponse判断响应是否被过滤或匹配
filtered := matchResponse(resp, &fuzz1.React.Filter)
matched := matchResponse(resp, &fuzz1.React.Matcher)
if filtered { reaction.Flag |= fuzzTypes.ReactFiltered }
if matched { reaction.Flag |= fuzzTypes.ReactMatch }

// 决定是否输出结果
if !filtered && matched || !fuzz1.React.OutSettings.IgnoreError && resp.ErrMsg != "" {
    reaction.Flag |= fuzzTypes.ReactOutput
}
```

**匹配 / 过滤逻辑**（`matchResponse` 函数）：

- 支持多维度规则：响应状态码（`Code`）、大小（`Size`）、单词数（`Words`）、行数（`Lines`）、内容正则（`Regex`）、响应时间（`Time`）；
- 支持两种匹配模式：`Mode="or"`（任一规则满足即匹配）、默认 “与” 模式（所有规则满足才匹配）；
- 过滤（`Filter`）与匹配（`Matcher`）独立配置：过滤规则用于排除无关响应，匹配规则用于标记感兴趣的响应。

**输出触发条件**：响应未被过滤且匹配成功，或发生错误且不忽略错误时，触发结果输出（`ReactOutput`）。

##### 插件扩展与协议特定处理

为增强灵活性，`React` 函数支持协议特定处理和自定义反应器插件，若配置了自定义反应器，则通过`plugin.React`调用插件逻辑生成响应动作，覆盖默认处理规则：

```go
if fuzz1.React.Reactor != "" {
    common.PutReaction(reaction)
    reaction = plugin.React(reactPlugin, reqSend, resp) // 插件生成自定义Reaction
}
```

##### 递归任务整合与追溯信息添加

- **递归任务整合**：若插件未生成新任务但存在递归任务，将递归任务添加到 `Reaction` 中（`Flag |= ReactAddJob`）；
- **追溯信息添加**：为动态生成的任务（`AddReq`/`AddJob`）添加 `keyword:payload` 追溯信息，便于跟踪任务来源，使用随机 `infoMarker` 避免内容冲突。

#### `fuzz.handleReaction`：动作指令执行与流程控制

`handleReaction` 函数是反应阶段的 “执行器”，负责解析 `Reaction` 中的动作指令并执行，其函数签名为：

```go
func handleReaction(r *fuzzTypes.Reaction, fuzz1 *fuzzTypes.Fuzz, reactPlugin fuzzTypes.Plugin) bool
```

根据 `Reaction.Flag` 中的标志位，执行以下核心动作：

##### 添加新任务（`ReactAddJob`）

当 `Flag` 包含 `ReactAddJob`时，将新任务添加到任务队列（`JQ`），并更新任务计数器：

```go
if r.Flag&fuzzTypes.ReactAddJob != 0 && r.NewJob != nil {
    JQ.AddJob(r.NewJob) // 添加到任务队列
    output.SetJobCounter(output.GetCounterSingle(output.TotalJob) + 1) // 更新计数器
}
```

**作用**：实现测试任务的动态扩展（如递归测试中生成的新任务），使测试深度可根据响应自动增加。

##### 停止当前任务（`ReactStopJob`）

当 `Flag` 包含 `ReactStopJob` 时，标记任务停止并返回 `true`，终止当前任务流程：

```go
if r.Flag&fuzzTypes.ReactStopJob != 0 {
    output.Log("job stopped by react", common.OutputToWhere)
    stopJob = true
}
```

**作用**：在满足特定条件（如发现目标崩溃、达到测试阈值）时终止任务，避免无效测试。

##### 添加新请求任务（`ReactAddReq`）

当 `Flag` 包含 `ReactAddReq` 且存在 `NewReq` 时，创建新的发送任务并提交到协程池：

```go
if r.Flag&fuzzTypes.ReactAddReq != 0 && r.NewReq != nil {
    newSend := (SendMetaPool.Get()).(*fuzzTypes.SendMeta) // 从对象池获取SendMeta
    newTask := func() *fuzzTypes.Reaction { // 定义新任务逻辑
        // 配置发送参数（超时、重试等）
        newSend.Request = r.NewReq
        resp := stageSend.SendRequest(newSend, "") // 发送新请求
        // 生成新请求的反应
        reaction := stageReact.React(fuzz1, newSend.Request, resp, reactPlugin, ...)
        SendMetaPool.Put(newSend) // 回收SendMeta对象
        return reaction
    }
    trySubmit(newTask, fuzz1, reactPlugin) // 提交任务到协程池
}
```

**作用**：支持基于响应动态生成新请求（如根据响应中的 URL 生成后续请求），扩展测试广度。

##### 程序退出（`ReactExit`）

当 `Flag` 包含 `ReactExit` 时，清理输出资源并终止程序：

```go
if r.Flag&fuzzTypes.ReactExit != 0 {
    output.FinishOutput(common.OutputToWhere)
    output.ScreenClose()
    os.Exit(0)
}
```

**作用**：在紧急情况（如发现严重漏洞需立即终止）或测试完成时正常退出程序。

## 插件接口

插件接口位于`compnents/plugin/caller.go` 中，是模糊测试框架实现**插件扩展功能**的核心模块，负责与外部共享库（动态链接库）交互，将框架内部的数据结构与插件逻辑衔接，支持通过插件扩展预处理、Payload 生成、请求发送、响应处理等核心功能。

### 核心功能概述

该包通过一组标准化接口实现框架与插件的交互，覆盖模糊测试全流程的扩展需求：

- 预处理扩展（`Preprocess`）：通过插件动态调整测试配置
- Payload 生成扩展（`PayloadGenerator`）：通过插件生成自定义 Payload
- Payload 加工扩展（`PayloadProcessor`）：通过插件处理 Payload（如加密、变形）
- 请求发送扩展（`SendRequest`）：通过插件支持自定义协议发送
- 响应处理扩展（`React`）：通过插件实现复杂响应分析逻辑

这些功能均通过调用动态链接库实现。在`windows`下，插件载体为go编写，`c-shared`模式编译的动态链接库；而在`linux`、`macOS`系统中，插件载体则为go标准库的`plugin`包编写的动态链接库。

接口函数接收的参数可分为两类：

+ 各类**fuzz结构体指针**，这类参数在模糊测试各阶段中根据测试逻辑自动生成，即为README中提到的**默认参数**
+ `fuzzTypes.Plugin`类型参数，用于传递插件自定义参数

### 核心接口函数：框架与插件的交互入口

每个接口函数对应模糊测试流程的一个扩展点，实现 “框架数据→共享库输入→共享库输出→框架数据” 的转换链路。

#### 预处理扩展：`Preprocess`

```go
func Preprocess(p fuzzTypes.Plugin, fuzz1 *fuzzTypes.Fuzz) *fuzzTypes.Fuzz
```

**功能**：通过插件修改测试配置（`*fuzzTypes.Fuzz`），支持动态调整测试策略
**执行流程**：

1. **数据序列化**：将原始测试配置（`fuzz1`）序列化为 JSON 字节流（`fuzzJson`），作为插件输入
2. **调用共享库**：通过`callSharedLib`调用预处理插件（路径`RelPathPreprocessor`），传递插件信息和 JSON 数据
3. **结果解析**：共享库返回处理后的 JSON 数据指针，通过`parseJson`转换为`[]byte`
4. **反序列化**：将 JSON 数据反序列化为新的`*fuzzTypes.Fuzz`对象，作为预处理结果返回

**应用场景**：动态修改请求模板、调整模糊模式、更新 Payload 生成规则等。

#### Payload生成器：`PayloadGenerator`

```go
func PayloadGenerator(p fuzzTypes.Plugin) []string
```

**功能**：通过插件生成自定义 Payload 列表，扩展框架的 Payload 来源
**执行流程**：

1. **调用共享库**：通过`callSharedLib`调用 Payload 生成插件（路径`RelPathPlGen`），传递插件信息
2. **结果解析**：共享库返回字符串切片指针，通过`bytes2Strings`转换为 Go 的`[]string`
3. **返回结果**：返回生成的 Payload 列表

**应用场景**：生成复杂规则的 Payload（如随机 UUID、特定格式的加密字符串、漏洞特征 Payload 等）。

#### Payload处理器：`PayloadProcessor`

```go
func PayloadProcessor(p fuzzTypes.Plugin) string
```

**功能**：通过插件加工单个 Payload（如编码、加密、拼接等）
**执行流程**：

1. **调用共享库**：通过`callSharedLib`调用 Payload 处理器插件（路径`RelPathPlProc`），传递插件信息和待处理 Payload（通过`p.Args`传入）
2. **结果解析**：共享库返回处理后的字符串指针，通过`unsafe.Pointer`转换为 Go 字符串
3. **内存安全处理**：使用`strings.Builder`复制字符串内容，避免共享库内存被释放后导致的悬空指针问题
4. **返回结果**：返回加工后的 Payload

**关键设计**：通过`strings.Builder`复制字符串，确保数据由 Go 的 GC 管理，避免跨语言内存管理问题。

**其它注意事项**：payload处理器其实有默认参数，其默认参数位于`p.Args[0]`，为要处理的payload，这个参数是通过`stagePreprocess.PayloadProcessor`处理的，这是早期设计失误导致的。

#### 请求发送器：`SendRequest`

```go
func SendRequest(p fuzzTypes.Plugin, m *fuzzTypes.SendMeta) *fuzzTypes.Resp
```

**功能**：通过插件发送请求，支持框架未直接支持的协议（如 FTP、SMTP 等）
**执行流程**：

1. **数据序列化**：将请求元数据（`m`，包含请求内容、超时、代理等）序列化为 JSON
2. **调用共享库**：通过`callSharedLib`调用请求发送插件（路径`RelPathReqSender`），传递插件信息和 JSON 数据
3. **结果解析**：共享库返回响应数据指针，通过`parseJson`转换为`[]byte`
4. **反序列化**：将 JSON 数据反序列化为`*fuzzTypes.Resp`对象，包含响应状态、内容、错误等信息

**应用场景**：发送非 HTTP 协议的请求（如 DNS 查询、WebSocket 消息、自定义二进制协议等）。

#### 响应处理：`React`

```go
func React(p fuzzTypes.Plugin, req *fuzzTypes.Req, resp *fuzzTypes.Resp) *fuzzTypes.Reaction
```

**功能**：通过插件分析响应并生成动作指令（如新增任务、停止测试等）
**执行流程**：

1. **数据序列化**：将请求（`req`）和响应（`resp`）分别序列化为 JSON
2. **调用共享库**：通过`callSharedLib`调用响应处理插件（路径`RelPathReactor`），传递插件信息和两个 JSON 数据
3. **结果解析**：共享库返回反应指令（`Reaction`）的 JSON 指针，通过`parseJson`转换为`[]byte`
4. **反序列化**：将 JSON 数据反序列化为`*fuzzTypes.Reaction`对象，包含动作标志、新任务等信息
5. **资源管理**：通过`common.GetNewReaction`从对象池获取`Reaction`对象，确保资源高效复用

**应用场景**：实现复杂的响应分析逻辑（如检测特定漏洞特征、根据响应动态生成新请求等）。

# 插件开发

fuzzGIU提供一套插件开发相关的工具链[[FuzzGIUPluginKit](https://github.com/nostalgist134/FuzzGIUPluginKit)](https://github.com/nostalgist134/FuzzGIUPluginKit)（以下简称为`fgpk`）用以辅助插件的开发，详细用法在其README中有介绍。

## 插件项目结构

通过`fgpk`的`gen`子命令可以根据插件类型生成相应的go项目模板：

```powershell
.\fgpk.exe gen -d .\testtest -t TYPE_OF_PLUGIN
```

生成的项目目录结构为

```shell
baseDir/
	components/
		fuzzTypes/
			fuzzTypes.go
		helper/
			helper files
	go.mod
	main.go
```

其中`main.go`文件包含不同类型的插件所需实现的函数，将在下文中详细介绍。

而`components`目录下的两个包的作用分别为：

+ `fuzzTypes`包：和主程序的`fuzzTypes`包一样，包含所有fuzz相关结构体的声明
+ `helper`包：这个包中包含了一系列可能在插件开发过程中使用到的辅助函数，当前版本提供的大体上可以分为3类——各类fuzz结构体的复制函数、用于发送各类网络请求的函数以及通用函数

### 插件函数

插件项目的`main.go`文件为插件所要实现的插件函数，其根据插件类型的不同而有所不同，具体如下：

+ **payload生成器（PayloadGenerator）**

  ```go
  package main
  
  func PayloadGenerator(/* CUSTOM ARGUMENTS HERE */) []string {
  	return []string{}
  }
  ```

+ **payload处理器（PayloadProcessor）**

  ```go
  package main
  
  func PayloadProcessor(payload string, /* CUSTOM ARGUMENTS HERE */) string {
      return ""
  }
  ```

+ **预处理器（Preprocess）**

  ```go
  package main
  
  import "MODULE_NAME/components/fuzzTypes"
  
  func Preprocess(fuzz *fuzzTypes.Fuzz, /* CUSTOM ARGUMENTS HERE */) *fuzzTypes.Fuzz {
  	return &fuzzTypes.Fuzz{}
  }
  ```

+ **请求发送器（SendRequest）**

  ```go
  package main
  
  import "MODULE_NAME/components/fuzzTypes"
  
  func SendRequest(sendMeta *fuzzTypes.SendMeta) *fuzzTypes.Resp {
  	return &fuzzTypes.Resp{}
  }
  ```

+ **反应器（React）**

  ```go
  package main
  
  import "MODULE_NAME/components/fuzzTypes"
  
  func React(req *fuzzTypes.Req, resp *fuzzTypes.Resp, /* CUSTOM ARGUMENTS HERE */) *fuzzTypes.Reaction {
  	return &fuzzTypes.Reaction{}
  }
  ```

## 插件代码编写

### 如何编写插件代码

在[[插件函数](https://github.com/nostalgist134/FuzzGIU/wiki/_new#%E6%8F%92%E4%BB%B6%E5%87%BD%E6%95%B0)](#插件函数)章节列出了所有类型的插件的插件函数，而插件逻辑本质上就是这些插件函数。无论是什么类型的插件，开发者只需实现对应的插件函数，返回对应类型的返回值即可。编写完成后，可以使用`fgpk`的`build`命令构建。

### 注意事项

若插件带默认参数，其默认参数的类型和名字都不允许更改。

在`main.go`中可编写不导出函数，供插件函数调用。但若除`main.go`之外还需要其它的go文件，**需要在`components`文件夹下面新建包或文件，然后在`main.go`中导入，不能在基目录下创建go文件**，这是因为`fgpk`编译时只会传入单个文件，而不是目录下全部文件。

除请求发送器之外的所有类型插件都支持自定义参数列表，在不破坏默认参数的情况下可以添加任意基本类型（`bool`、`int`、`string`以及`float`）的自定义参数。但在`windows`系统下，加上默认参数，函数总共最多只能有25个（忘了是不是这么多了，反正有最大个数限制）参数，这是go语言对syscall.LoadDLL本身的限制。

### 可能有用的插件编写技巧

`fgpk`的`build`命令提供了一个`-k`选项，用于保留编译时产生的临时文件。若对插件进行测试时无法定位问题具体所在，可指定这个选项，能够保留过程中生成的`wrapped.go`文件，在文件中插入调试代码，再用go编译器手动对`wrapped.go`进行编译（在`windows`下指定`-buildmode=c-shared`，`linux或macOS指定-buildmode=plugin`）。

由于golang为静态链接，其编译的文件占空间通常比较大。对于多个同类型的插件，可在插件函数中添加一个参数作为分发器，然后在函数中使用switch语句根据这个参数将不同的插件逻辑分发到另外的函数中，从而达到单个插件文件包含多个插件逻辑的效果，节省空间和编译时间。



目前就先写这么多，别的等想到了再写。