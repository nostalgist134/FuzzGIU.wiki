[[fuzzTypes包](https://github.com/nostalgist134/FuzzGIU/tree/main/components/fuzzTypes)](https://github.com/nostalgist134/FuzzGIU/tree/main/components/fuzzTypes)定义了FuzzGIU的fuzzing执行流中使用的所有对象，在这个包中最重要的对象是`fuzzTypes.Fuzz`，它定义了执行单个fuzzing任务所需的全部信息：

```go
// Fuzz 测试任务结构，包含执行单个fuzz任务所需的所有信息
type Fuzz struct {
    // 任务id
    Id int `json:"id,omitempty"`
    // 预处理阶段的设置
    Preprocess FuzzStagePreprocess `json:"preprocess,omitempty"`
    // 请求阶段的设置
    Request FuzzStageRequest `json:"request,omitempty"`
    // 响应阶段的设置
    React FuzzStageReact `json:"react,omitempty"`
    // 任务控制设置
    Control FuzzControl `json:"control,omitempty"`
}
```

本文中将以此结构体为引，按照FuzzGIU定义的fuzzing的执行流解释包中各个对象的定义。

FuzzGIU任务的执行与调度逻辑位于[[fuzz包](https://github.com/nostalgist134/FuzzGIU/tree/main/components/fuzz)](https://github.com/nostalgist134/FuzzGIU/tree/main/components/fuzz)中，`fuzzTypes.Fuzz`在此包中的流动路径为`[fuzz.NewJobCtx](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/fuzz.go#L341)`->`fuzz.DoJobByCtx`->`fuzz.doJobInter`：任务首先会去往[fuzz.NewJobCtx](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/fuzz.go#L341)函数中，生成一个包含此任务的上下文结构，然后[[fuzz.DoJobByCtx](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/fuzz.go#L397)](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/fuzz.go#L397)根据此任务上下文进行输出的初始化，再交由[[fuzz.doJobInter](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/fuzz.go#L184)](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/fuzz.go#L184)执行具体逻辑。

## 任务全局控制-`Fuzz.Control`

`Fuzz.Control`字段定义了fuzzing任务中的性能、发包速度、迭代以及输出控制参数，其类型为导出类型`FuzzControl`

```go
type FuzzControl struct {
    PoolSize   int           `json:"pool_size,omitempty"`   // 使用的协程池大小
    Delay      time.Duration `json:"delay,omitempty"`       // 每次提交任务前的延迟
    OutSetting OutputSetting `json:"out_setting,omitempty"` // 输出设置
    IterCtrl   Iteration     `json:"iter_ctrl,omitempty"`   // 迭代控制
}
```

### `FuzzControl.PoolSize`

指定本任务使用的并发协程数，为避免频繁创建与停止协程带来的开销，所有任务均采用固定大小的协程池。每个任务执行前根据此字段获取一个固定大小的池，执行过程中不再改变并发数

```go
func NewJobCtx(job *fuzzTypes.Fuzz, parentId int, ctx context.Context,
	cancel context.CancelFunc) (jobCtx *fuzzCtx.JobCtx, err error) {
	//...
	// 分配一个新的协程池
	var routinePool *rp.RoutinePool
	routinePool, err = rp.NewRp(job.Control.PoolSize) // fuzz.go#L355
	if err != nil {
		return
	}
    //...
}
```

### `FuzzControl.Delay`

指定当前任务在每次发包前的停顿时间，用于控制发包速度

```go
func doJobInter(jobCtx *fuzzCtx.JobCtx) (timeLapsed time.Duration, newJobs []*fuzzTypes.Fuzz, err error) {
	// ...
	// fuzz主循环，若循环尾为-1则代表无限循环，什么时候结束取决于迭代器逻辑
	for i := iter.Start; i < iter.End || iter.End == fuzzTypes.InfiniteLoop; i++ {
        // ...
		jobStop, newJobsTmp = trySubmit(jobCtx, task, rp.ExecMajor)
		// ...
        time.Sleep(job.Control.Delay) // fuzz.go#L320
```

### `FuzzControl.OutSetting`

任务输出设置，其类型为`fuzzTypes.OutputSetting`

```go
type OutputSetting struct {
    Verbosity    int    `json:"verbosity,omitempty"`     // 输出详细程度
    OutputFile   string `json:"output_file,omitempty"`   // 输出文件名
    OutputFormat string `json:"output_format,omitempty"` // 文件输出格式
    HttpURL      string `json:"http_url,omitempty"`      // 将结果POST到http url上
    ChanSize     int    `json:"chan_size,omitempty"`     // 使用管道输出时，管道的大小
    ToWhere      int32  `json:"to_where,omitempty"`      // 输出到什么地方（文件、屏幕、管道）
}
```

在`fuzz.NewJobCtx`中，会根据此字段为任务上下文设置一个输出上下文，用于隔离各个任务的输出

```go
func NewJobCtx(job *fuzzTypes.Fuzz, parentId int, ctx context.Context,
	cancel context.CancelFunc) (jobCtx *fuzzCtx.JobCtx, err error) {
	// ...
    // 新建一个输出上下文
	var outCtx *output.Ctx
	outCtx, err = output.NewOutputCtx(&job.Control.OutSetting, jobCtx, jid) // fuzz.go#L375
```

### `FuzzControl.IterCtrl`

任务迭代设置，其类型为`fuzzTypes.Iteration`

```go
type Iteration struct {
    Start    int    `json:"start"`    // 迭代起始下标
    End      int    `json:"end"`      // 迭代终止下标
    Iterator Plugin `json:"iterator"` // 迭代器
}
```

包含迭代起始下标、迭代终止下标与迭代器。`Start`与`End`用于指定迭代起始下标与迭代尾下标。

工具通过命令行启动时，迭代起始/终止总为0，此时`fuzz.doJobInter`会根据当前任务的fuzzing占位符个数与每个占位符绑定的payload列表长度计算`End`下标并使用，但使用http api提交/libfgiu库提交/插件衍生的任务可以通过手动设置`End`下标来自行控制迭代的终止（指定正整数，或指定-1表示无限迭代），亦可手动设置`Start`来控制迭代起始下标，因为内置逻辑不修改或手动计算迭代起始下标

```go
func doJobInter(jobCtx *fuzzCtx.JobCtx) (timeLapsed time.Duration, newJobs []*fuzzTypes.Fuzz, err error) {
    // ...
	iter := &(job.Control.IterCtrl)
	// 确认迭代终点与使用的执行函数
	iterName := job.Control.IterCtrl.Iterator.Name
	if iter.End == 0 { // 迭代长度只有当非0时才计算，否则使用预置的 fuzz.go#L218
		// sniper模式或者递归模式，仅允许单个fuzz关键字
		if iterName == "sniper" || job.React.RecursionControl.MaxRecursionDepth > 0 {
			// ...
		} else { // 多关键字模式
			iterLength = iterLen(job.Control.IterCtrl.Iterator, lengths) // 计算迭代长度 #L226
		}
		iter.End = iterLength
	}
    // ...
    // fuzz主循环，若循环尾为-1则代表无限循环，什么时候结束取决于迭代器逻辑
	for i := iter.Start; i < iter.End || iter.End == fuzzTypes.InfiniteLoop; i++ { // #L272
```

#### `IterCtrl.Iterator`

`Iterator`字段用于指定迭代器，用于描述**迭代长度**与**每次迭代时使用的payload组合**。这类组件既有内置实现，也预留了插件实现接口，其类型为`fuzzTypes.Plugin`

```go
// Plugin 标记插件名和参数
type Plugin struct {
    Name string `json:"name,omitempty"`
    Args []any  `json:"args,omitempty"`
}
```

这个Plugin类型即由命令行中指定的**伪函数表达式**转化而来（见README），或者自行提交时指定。

插件迭代器可能有自定义参数，但内置迭代器均无自定义参数。

迭代器由两部分组成：`IterLen`与`IterIndex`。`IterLen`接收的上下文参数为`lengths []int`，表示每个fuzzing占位符绑定的payload列表长度，返回一个`int`表示的迭代总长度；`IterIndex`接收`lengths []int, ind int`两个上下文参数，前者与`IterLen`的同名参数相同，后者为当前迭代下标，返回一个`[]int`表示的“每个fuzzing占位符应该用的是第几个payload”（实际实现上通过传入一个`out []int`写入返回值）。

```go
for i := iter.Start; i < iter.End || iter.End == fuzzTypes.InfiniteLoop; i++ { // fuzz主循环
    // ...
    task := fuzzCtx.GetTaskCtx()
    *task = tc
    payloads := resourcePool.StringSlices.Get(len(keywords))
    task.IterInd = i
    // 根据迭代器决定迭代下标
    if iter.Iterator.Name != "sniper" && job.React.RecursionControl.MaxRecursionDepth <= 0 {
        // 计算当前下标对应的payload组合(iterIndexes) #L288
        iterIndex(lengths, i, iterIndexes, iter.Iterator) 
        hasValid := false
        for j, _ := range keywords {
           // 根据iterIndexes选择payload
        }
        // 若下标全为无效值，则认为迭代结束
        if !hasValid {
            break
        }
        task.Payloads = payloads
    } else { /*sniper模式或者递归模式*/ }
}
```

注意到迭代的结束不仅取决于是否达到迭代终点，还取决于`IterIndex`返回的结果，若结果全为无效下标，则迭代自动终止。

内置的迭代器有`clusterbomb`与`pitchfork(-cycle)`3种（`sniper`实际上是“伪迭代器”，因为工具目前暂不支持单个关键字多次出现的下标跟踪，这种模式走的不是和其它3种一样的逻辑），位于[[iterator.go](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/iterator.go)](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/iterator.go)。

为了解释迭代器的概念，首先需要了解`Fuzz`对象的`Preprocess`字段中的子字段`PlMeta`

```go
type FuzzStagePreprocess struct {
    PlMeta map[string]*PayloadMeta
	//...
}
type PayloadMeta struct {
    // ...
    PlList []string
}
```

这个字段是一个map类型，键为fuzzing占位符，值为一个包含了payload列表的复合结构`*fuzzTypes.PayloadMeta`，payload生成后，FuzzGIU会根据这个map生成一个固定顺序的`keywords`、`lengths`以及`payloadLists`切片，每个切片长度一样，且同下标的元素分别为fuzzing占位符、占位符对应的payload列表长度、占位符对应的payload列表，从而消除了map的无序性。

```go
// getKeywordsPayloads 遍历map，获取一个关键字排列顺序以及对应顺序的payload列表长度与payload列表集
func getKeywordsPayloads(job *fuzzTypes.Fuzz) (keywords []string, lengths []int, payloadLists [][]string) {
	n := len(job.Preprocess.PlMeta)
	keywords = make([]string, 0, n)
	lengths = make([]int, 0, n)
	payloadLists = make([][]string, 0, n)
	for kw, pt := range job.Preprocess.PlMeta {
		keywords = append(keywords, kw)
		lengths = append(lengths, len(pt.PlList))
		payloadLists = append(payloadLists, pt.PlList)
	}
	return
}
```

注意到这个`lengths`实际上就是`IterIndex`与`IterLen`所使用的。

假设要对下面这个http包进行fuzzing，占位符分别为`API_PATH`、`JSON_PARAM`与`JSON_VAL`

```http
POST /api/API_PATH HTTP/1.1
Host: a.com
Content-Length: 24
User-Agent: milaogiu browser (21.1)
Accept: application/json
Content-Type: application/json
Connection: keep-alive

{"JSON_PARAM":JSON_VAL}
```

且占位符绑定的payload列表如下

>{
>	"API_PATH":{"download","upload","token"}
>	"JSON_PARAM":{"id","name","key"}
>	"JSON_VAL":{"1","2",""\test\\""}
>}

FuzzGIU生成的`keywords`、`lengths`与`payloadLists`为`{"API_PATH","JSON_PARAM","JSON_VAL"}`、`{3,3,3}`与`{{"download","upload","token"},{"id","name","key"},{"1","2",""\test\\""}}`

以内置的迭代器举例，`clusterbomb`生成payloadLists的所有payload组合，其`IterLen`与`IterIndex`函数为

```go
func iterLenClusterbomb(lengths []int) int {
	ret := 1
	for _, l := range lengths {
		ret *= l
	}
	return ret
}
func iterIndexClusterbomb(lengths []int, ind int, out []int) {
	for i := len(lengths) - 1; i >= 0; i-- {
		out[i] = ind % lengths[i]
		ind /= lengths[i]
	}
}
```

上文的场景中，不同的ind生成的out切片分别为

>ind=0 -> [0 0 0]
>ind=1 -> [0 0 1]
>ind=2 -> [0 0 2]
>ind=3 -> [0 1 0]
>ind=4 -> [0 1 1]
>ind=5 -> [0 1 2]
>
>...

在fuzz主循环单次循环中，`iterIndex`计算完成后，就会根据`iterIndexes`（也就是`out`切片）在`payloadLists`找到对应的payload并使用

```go
iterIndex(lengths, i, iterIndexes, iter.Iterator) // fuzz.go#L288
hasValid := false
for j, _ := range keywords { // 根据下标选择每个关键字对应的payload
    if iterIndexes[j] < 0 || iterIndexes[j] >= lengths[j] {
        payloads[j] = ""
    } else {
        payloads[j] = payloadLists[j][iterIndexes[j]] // 选择对应的payload
        hasValid = true
    }
}
```

`i=0`时，生成的payloads切片为`{"download","id","1"}`；

`i=1`时，为`{"download","id","2"}`

`i=2`时，为`{"download","id","\"test\""}`

以此类推。而自定义的iterator插件也只需实现`IterIndex`接口

```go
package main

/* IterLen接口可选，若不实现，fgpk会默认生成一个返回-1（无限循环）的接口，需依赖IterIndex的逻辑退出
func IterLen(lengths []int){
	return -1
}
*/

func IterIndex(lengths []int, ind int, /* CUSTOM ARGUMENTS HERE */) []int {
	// IMPLEMENT YOUR CODE HERE
	return []int{}
}

```

这样就将确定**迭代长度**与**每次迭代时使用的payload组合**的逻辑解耦出来并可自定义。

需要注意的是，由于map类型的遍历顺序是随机的，因此`IterIndex`与`IterLen`接收到的`lengths`切片与其说是“序列”，不如说是“集合”。即使占位符数完全相同，各个占位符对应的payload列表长度也完全相同，这两个接口接收到的`lengths`切片其顺序也可能发生变化。自行实现迭代器时，需要尽量确保`lengths`切片在任何顺序下，总能返回一样的结果，特别是`IterLen`。

## 单次fuzzing的3个阶段

FuzzGIU将模糊测试的单次测试抽象成3个阶段：预处理（StagePreprocess）、请求（StageRequest）与反应（StageReact），分别对应同名的fuzz包子包。在Fuzz对象中，也有3个子结构对应这些阶段的控制参数。

### 预处理阶段-`Fuzz.Preprocess`

`Fuzz.Preprocess`描述了预处理阶段的控制参数，其类型为`fuzzTypes.FuzzStagePreprocess`

```go
type FuzzStagePreprocess struct {
    PlMeta          map[string]*PayloadMeta // 任务使用的占位符与对应的payload信息
    Preprocessors   []Plugin    // 自定义预处理器（生成payload后使用）
    PreprocPriorGen []Plugin    // 自定义预处理器（生成payload前）
    ReqTemplate     Req         // 含有fuzz关键字的请求模板
}
```

其中`PlMeta`为每个fuzzing占位符对应的payload元信息，键为fuzzing占位符，值为`*fuzzTypes.PayloadMeta`类型

```go
type PayloadMeta struct {
    Generators PlGen    `json:"generators,omitempty"`
    Processors []Plugin `json:"processors,omitempty"`
    PlList     []string `json:"pl_list,omitempty"`
}
```

####  `PayloadMeta`对象

`PlList`字段上文已经解释过，不再赘述。

字段`Generators`为`fuzzTypes.PlGen`类型，描述了当前占位符的payload生成源

```go
// PlGen payload生成源
PlGen struct {
    Wordlists []string `json:"wordlists,omitempty"` // 从字典
    Plugins   []Plugin `json:"plugins,omitempty"`   // 从payloadGenerator插件
}
```

payload生成逻辑位于[[payloadGenerator.go](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stagePreprocess/payloadGenerator.go)](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stagePreprocess/payloadGenerator.go)中。

```go
// PayloadGenerator 根据payloadGenerator生成payload
// 返回[]string类型 - 生成的payload
func PayloadGenerator(gen fuzzTypes.PlGen, outCtx *output.Ctx) []string {
	wordlists := gen.Wordlists
	plugins := gen.Plugins
	// 根据generator生成payload
	payloads := getPayloadsWordlist(wordlists, outCtx)
	payloads = append(payloads, generatePayloadsPlugin(plugins, outCtx)...)
	if len(payloads) == 0 {
		payloads = append(payloads, "")
	}
	return payloads
}
// getPayloadsWordlist 从文本文件中直接读取payload
func getPayloadsWordlist(files []string, outputCtx *output.Ctx) []string {
	payloads := make([]string, 0)
	for _, file := range files {
		lines, err := readLines(file)
		if err != nil {
			outputCtx.LogFmtMsg("read file %s failed - %v", file, err)
			continue
		}
		payloads = append(payloads, lines...)
	}
	return payloads
}
// generatePayloadsPlugin 使用插件生成payload
func generatePayloadsPlugin(generatorPlugins []fuzzTypes.Plugin, outCtx *output.Ctx) []string {
	payloads := make([]string, 0)
	for _, p := range generatorPlugins {
		switch p.Name {
        //case 内置的生成器:...
		default:
			payloadsGen := plugin.PayloadGenerator(p, outCtx)
			payloads = append(payloads, payloadsGen...)
		}
	}
	return payloads
}
```

`Processors`字段为payload使用的处理器链，payload处理逻辑位于[[payloadProcessor.go](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stagePreprocess/payloadProcessor.go)](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stagePreprocess/payloadProcessor.go)中。

```go
// PayloadProcessor 对单个payload进行处理
func PayloadProcessor(outCtx *output.Ctx, payload string, plugins []fuzzTypes.Plugin) string {
	processedPayload := payload
	for _, p := range plugins { // 遍历payload处理器链
		switch p.Name {
		case "urlencode":
			processedPayload = urlencode(processedPayload)
		case "addslashes":
			processedPayload = addslashes(processedPayload)
        // case 其它的内置payloadProcessor
		default:
			tmp := fuzzTypes.Plugin{Name: p.Name, Args: resourcePool.AnySlices.Get(len(p.Args) + 1)}
			tmp.Args[0] = processedPayload
			copy(tmp.Args[1:], p.Args)
			processedPayload = plugin.PayloadProcessor(tmp, outCtx)
			resourcePool.AnySlices.Put(tmp.Args)
		}
	}
	return processedPayload
}

```

若Processor链上有多个处理器，这些处理器会按顺序作用于payload上，且payload处理器为插件预留了接口。即使单任务环境下，payloadProcessor也是在并发情况下调用的

```go
// fuzz.go中
if iterName == "sniper" || job.React.RecursionControl.MaxRecursionDepth > 0 { // 注册任务执行器，从#L232开始
    routinePool.RegisterExecutor(taskSingleKeyword, rp.ExecMajor)
} else {
    routinePool.RegisterExecutor(taskMultiKeyword, rp.ExecMajor)
}
// ...
routinePool.RegisterExecutor(taskNoKeywords, rp.ExecMinor)
routinePool.Start()
// fuzz主循环，若循环尾为-1则代表无限循环，什么时候结束取决于迭代器逻辑
for i := iter.Start; i < iter.End || iter.End == fuzzTypes.InfiniteLoop; i++ {
    //...
    task := fuzzCtx.GetTaskCtx()
    *task = tc
    // ... 生成当前迭代使用的payload列表
    jobStop, newJobsTmp = trySubmit(jobCtx, task, rp.ExecMajor) // 并发提交任务 fuzz.go#L314
    // ...
}

// https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/taskExecutors.go中
func taskSingle(Multi)Keyword(c *fuzzCtx.TaskCtx) *fuzzTypes.Reaction {
	// ...
    for j, eachPlProc := range plProc {
        payloads[j] = stagePreprocess.PayloadProcessor(c.JobCtx.OutputCtx, payloads[j], eachPlProc)
    }
    // ...
}
```

这样可以让需要请求网络资源的payload处理器可通过并发来避免耗时。

#### `Preprocess.Preprocessors`与`Preprocess.PreprocPriorGen`

由README可知，`Preprocessor`类插件允许FuzzGIU在任务运行前对任务本身进行修改，这两个参数就是`Fuzz`对象中指定的`Preprocessor`插件，`Preprocessor`插件的调用逻辑位于[[preprocessor.go](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stagePreprocess/preprocessor.go)](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stagePreprocess/preprocessor.go)中。

```go
// fuzz.go中
job = stagePreprocess.Preprocess(job, jobCtx.OutputCtx, true) // payload生成前，fuzz.go#L196
err = ValidateJob(job) // 在预处理完成后再判断一次任务是否合法
if err != nil {
    return
}
genPayloads(jobCtx)
// ... 计算迭代长度，确定迭代模式等逻辑
job = stagePreprocess.Preprocess(job, jobCtx.OutputCtx, false) // payload生成后，fuzz.go#L238
err = ValidateJob(job)
if err != nil {
    return
}

// stagePreprocess.Preprocessor.go中
func Preprocess(f *fuzzTypes.Fuzz, outCtx *output.Ctx, priorGen bool) *fuzzTypes.Fuzz {
	preprocessors := f.Preprocess.Preprocessors
	if priorGen {
		preprocessors = f.Preprocess.PreprocPriorGen
	}
	if len(preprocessors) == 0 {
		return f
	}
	// 遍历预处理器链
	for _, p := range preprocessors {
		f = plugin.Preprocess(p, f, outCtx)
	}
	return f
}

```

预处理器的调用为链式调用，和payload处理器类似。注意到预处理器有两个调用入口，一个位于payload列表和迭代终点计算前，一个位于计算之后。位于payload列表计算之前的预处理器无法感知到payload列表和迭代下标，因此功能上可能会受到一定限制，但调用时的数据传递负担较小；而位于计算之后的预处理器能够感知到payload列表，功能完整无限制，但调用时的数据传递负担大。

#### `Preprocess.ReqTemplate`请求模板

`Preprocess.ReqTemplate`定义了包含fuzzing占位符的请求模板，其类型为`fuzzTypes.Req`

```go
type HTTPSpec struct {
    Method      string   `json:"method,omitempty" xml:"method,omitempty"`
    Headers     []string `json:"headers,omitempty" xml:"headers>header,omitempty"`
    Proto       string   `json:"proto,omitempty" xml:"proto,omitempty"`
    ForceHttps  bool     `json:"force_https,omitempty" xml:"force_https,omitempty"`
    RandomAgent bool     `json:"http_random_agent,omitempty"`
}
// Req 请求对象
type Req struct {
    URL      string   `json:"url,omitempty" xml:"url,omitempty"`             // 请求url
    HttpSpec HTTPSpec `json:"http_spec,omitempty" xml:"http_spec,omitempty"` // http相关的设置与字段
    Fields   []Field  `json:"fields,omitempty" xml:"fields,omitempty"`       // 请求中的额外字段
    Data     []byte   `json:"data,omitempty" xml:"data,omitempty"`           // 数据载体
}
```

请求模板中的任意`string`或者`[]byte`子字段均可插入fuzzing占位符。每一个发送的请求均通过将占位符替换为对应payload得到。不过这个模板并不直接用于替换，为了性能考量，FuzzGIU自行实现了一个模板替换系统，将`ReqTemplate`预解析后再根据解析得到的模板进行替换

```go
// fuzz.go中
parsedTmpl := tmplReplace.ParseReqTmpl(&job.Preprocess.ReqTemplate, keywords) // fuzz.go#L213

// taskExecutors.go中
*rc = fuzzTypes.RequestCtx{/*请求上下文配置*/}
// ...
var cacheId int32
// ...
rc.Request, cacheId = repTmpl.Replace(payloads, -1)
/* 也有使用：
rc.Request, cacheId = repTmpl.Replace(payloads, i/snipLen)
rc.Request, cacheId, tracks = repTmpl.ReplaceTrack(payloads[0], i/snipLen)
*/
defer tmplReplace.ReleaseReqCache(cacheId)
// ...
resp := stageRequest.DoRequest(rc, uScheme) // 实际使用的是通过repTmpl.Replace得到的请求
reaction := stageReact.React(c.JobCtx, rc.Request, resp, keywords, payloads, recPos)
return reaction
```

替换的payload列表则通过上文提到的iterator逻辑生成

```go
var tc = fuzzCtx.TaskCtx{/*在循环中不变的配置*/}
for i := iter.Start; i < iter.End || iter.End == fuzzTypes.InfiniteLoop; i++ {
    task := fuzzCtx.GetTaskCtx()
    payloads := resourcePool.StringSlices.Get(len(keywords)) // 实际替换的payload切片 fuzz.go#L283
    task.IterInd = i
    if iter.Iterator.Name != "sniper" && job.React.RecursionControl.MaxRecursionDepth <= 0 {
        // ... 计算iterIndexes
        for j, _ := range keywords {
            if iterIndexes[j] < 0 || iterIndexes[j] >= lengths[j] {
                payloads[j] = ""
            } else {
                payloads[j] = payloadLists[j][iterIndexes[j]] // 多关键字模式，使用长度大于1的切片
                hasValid = true
            }
        }
        // ...
        task.Payloads = payloads
    } else { // sniper模式或者递归模式
        //...设置在循环中变化的配置
        payload := payloadLists[0][i%snipLen]
        payloads[0] = payload // sniper或递归模式，仅使用单个fuzz占位符，因此只有单个payload
        task.Payloads = payloads
    }
    jobStop, newJobsTmp = trySubmit(jobCtx, task, rp.ExecMajor)
}
```

### 请求阶段配置-`Fuzz.Request`

`Fuzz.Request`指定了请求阶段的配置参数，其类型为`fuzzTypes.FuzzStageRequest`

```go
// FuzzStageRequest fuzz任务请求阶段使用的信息
FuzzStageRequest struct {
    Proxies             []string `json:"proxies,omitempty"`               // 使用的代理
    HttpFollowRedirects bool     `json:"http_follow_redirects,omitempty"` // 是否重定向
    Retry               int      `json:"retry,omitempty"`                 // 错误重试次数
    RetryCodes          Ranges   `json:"retry_codes,omitempty"`           // 返回特定状态码时重试
    RetryRegex          string   `json:"retry_regex,omitempty"`           // 返回匹配正则时重试
    Timeout             int      `json:"timeout,omitempty"`               // 超时时间
}
```

代码对于此对象的调用相对简单，仅在各个[[taskExecutor](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/taskExecutors.go)](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/taskExecutors.go)发送请求前将这些信息封装到一个包含请求的请求上下文`fuzzTypes.RequestCtx`中

```go
type RequestCtx struct {
    Request             *Req   `json:"request,omitempty"`               // 发送的请求
    Proxy               string `json:"proxy,omitempty"`                 // 使用的代理
    Retry               int    `json:"retry,omitempty"`                 // 错误重试次数
    RetryCodes          Ranges `json:"retry_codes,omitempty"`           // 返回特定状态码时重试
    RetryRegex          string `json:"retry_regex,omitempty"`           // 返回匹配正则时重试
    Timeout             int    `json:"timeout,omitempty"`               // 超时
    HttpFollowRedirects bool   `json:"http_follow_redirects,omitempty"` // http重定向
}

// taskExecutors.go中
func taskXXX(c *fuzzCtx.TaskCtx) *fuzzTypes.Reaction {
	// ...
	job := c.JobCtx.Job
	// ...
	*rc = fuzzTypes.RequestCtx{
		Retry:               job.Request.Retry,
		HttpFollowRedirects: job.Request.HttpFollowRedirects,
		RetryCodes:          job.Request.RetryCodes,
		RetryRegex:          job.Request.RetryRegex,
		Timeout:             job.Request.Timeout,
	}
    // 代理轮询
	if len(job.Request.Proxies) > 0 {
		rc.Proxy = job.Request.Proxies[i%len(job.Request.Proxies)]
	}
    //...
    resp := stageRequest.DoRequest(rc, uScheme)
}
```

这个`RequestCtx`也是内置协议以及`requester`插件接口所接收的参数，请求协议确定以及发送逻辑位于[[doRequest.go](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stageRequest/doRequest.go)](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stageRequest/doRequest.go)中。

```go
// DoRequest 根据RequestCtx请求上下文发送请求
func DoRequest(rCtx *fuzzTypes.RequestCtx, scheme string) *fuzzTypes.Resp {
	// ...
    var (
		ret     *fuzzTypes.Resp
		uScheme string
	)
	// ...计算uScheme
	switch uScheme {
	case "http", "https", "": // 若没有scheme，默认使用http
		// ...http的逻辑
	case "ws", "wss":
		// ...websocket的逻辑
	default: // requester插件接口
		p := fuzzTypes.Plugin{Name: uScheme}
		ret = plugin.DoRequest(p, rCtx)
	}
	//...
	return ret
}
```

可以发现，`RequestCtx`中包含的配置信息只会直接发给对应的请求模块，工具本身并不会使用任何手段强制请求模块必须使用内部的配置，因此`requester`插件可能忽略也可能采用这些配置，取决于其具体实现。

### 反应阶段配置-`Fuzz.React`

`Fuzz.React`指定了任务最后也是最复杂的反应阶段的相关配置，其类型为`fuzzTypes.FuzzStageReact`

```go
// ReactRecursionControl fuzz任务响应阶段的递归控制信息
type ReactRecursionControl struct {
    RecursionDepth    int    `json:"recursion_depth,omitempty"`     // 当前递归深度
    MaxRecursionDepth int    `json:"max_recursion_depth,omitempty"` // 最大递归深度
    Keyword           string `json:"keyword,omitempty"`             // 递归模板关键字
    StatCodes         Ranges `json:"stat_codes,omitempty"`          // 匹配的状态码
    Regex             string `json:"regex,omitempty"`               // 匹配正则
    Splitter          string `json:"splitter,omitempty"`            // 分隔payload与递归关键字的分隔符
}

// FuzzStageReact fuzz任务响应阶段相关信息
type FuzzStageReact struct {
    Reactor          Plugin                // 响应处理插件
    Filter           Match                 // 过滤
    Matcher          Match                 // 匹配
    IgnoreError      bool                  // 是否忽略发送过程中出现的错误
    RecursionControl ReactRecursionControl // 递归控制
}
```

这个阶段的主要执行逻辑位于[[react.go](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stageReact/react.go)](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stageReact/react.go)中，其中最重要的函数是[[stageReact.React](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stageReact/react.go#L61)](https://github.com/nostalgist134/FuzzGIU/blob/main/components/fuzz/stageReact/react.go#L61)，这个函数接收请求阶段发送的请求与响应，并产出一个reaction对象

```go
// React 通过req和resp结构根据特定规则生成一个reaction结构，指示fuzz流程的下一步动作
func React(jobCtx *fuzzCtx.JobCtx, reqSend *fuzzTypes.Req, resp *fuzzTypes.Resp,
	keywordsUsed []string, payloadEachKeyword []string, recursionPos []int) *fuzzTypes.Reaction
```

#### 递归控制-`React.RecursionControl`

在`stageReact.React`中，最开始会根据此字段决定是否生成递归任务，这一字段的类型为`fuzzTypes.ReactRecursionControl`

```go
type ReactRecursionControl struct {
    RecursionDepth    int    `json:"recursion_depth,omitempty"`     // 当前递归深度
    MaxRecursionDepth int    `json:"max_recursion_depth,omitempty"` // 最大递归深度
    Keyword           string `json:"keyword,omitempty"`             // 递归模板关键字
    StatCodes         Ranges `json:"stat_codes,omitempty"`          // 匹配的状态码
    Regex             string `json:"regex,omitempty"`               // 匹配正则
    Splitter          string `json:"splitter,omitempty"`            // 分隔payload与递归关键字的分隔符
}
```

其中的`StatCodes`、`Regex`是递归匹配条件，当两个条件任一匹配，且`RecursionDepth`<`MaxRecursionDepth`时，生成递归任务

```go
func React(jobCtx *fuzzCtx.JobCtx, reqSend *fuzzTypes.Req, resp *fuzzTypes.Resp,
	keywordsUsed []string, payloadEachKeyword []string, recursionPos []int) *fuzzTypes.Reaction {
    //...
	// 递归模式添加新任务
	if fuzz1.React.RecursionControl.RecursionDepth < fuzz1.React.RecursionControl.MaxRecursionDepth &&
		(resp.HttpResponse != nil &&
			fuzz1.React.RecursionControl.StatCodes.Contains(resp.HttpResponse.StatusCode) ||
			common.RegexMatch(resp.RawResponse, fuzz1.React.RecursionControl.Regex)) && recursionPos != nil {
		recursionJob = deriveRecursionJob(fuzz1, reqSend, recursionPos)
	}

	// 添加递归任务
	if recursionJob != nil {
		reaction.Flag |= fuzzTypes.ReactAddJob
		reaction.NewJob = recursionJob
    }
    //...
}
```

FuzzGIU允许对请求的**任何字段**的**任何位置**插入的占位符进行递归，不仅是url，亦允许`sniper`模式与递归同时启用，为了实现这一功能，当递归模式启用时，会使用带替换下标追踪的替换函数

```go
func taskSingleKeyword(c *fuzzCtx.TaskCtx) *fuzzTypes.Reaction { //fuzz/taskExecutors.go#L67
	// ...
    var recPos []int
	var cacheId int32
	// payload替换
	if job.Control.IterCtrl.Iterator.Name == "sniper" && // 同时启用sniper和递归
		job.React.RecursionControl.RecursionDepth <= job.React.RecursionControl.MaxRecursionDepth {
		rc.Request, recPos, cacheId = repTmpl.ReplaceTrack(payloads[0], i/snipLen)
	} else if job.React.RecursionControl.RecursionDepth <=
		job.React.RecursionControl.MaxRecursionDepth { // 只启用递归
		rc.Request, recPos, cacheId = repTmpl.ReplaceTrack(payloads[0], -1)
	} else { // 只启用sniper
		rc.Request, cacheId = repTmpl.Replace(payloads, i/snipLen)
    }
    //...
```

`recPos`是一个记录了当前生成的请求中payload替换位置信息的`[]int`切片，这个切片也会被一并传入`stageReact.React`中，从而根据此信息生成递归衍生任务 

```go
    reaction := stageReact.React(c.JobCtx, rc.Request, resp, keywords, payloads, recPos)
	return reaction
}

// stageReact.React的片段
if isRecursive && recursionPos != nil {
    // recursionPos即为taskSingleKeyword传入的recPos
    recursionJob = deriveRecursionJob(fuzz1, reqSend, recursionPos) 
}
```

递归替换位置信息切片是扁平的一维[]int切片，其信息密度较高，导致`deriveRecursionJob`的逻辑相对复杂，故此处不详细解释此函数运行原理。这里仅解释递归任务的生成方式以及`ReactRecursionControl`的剩余字段是如何影响递归任务生成的。

假设有一个http请求模板如下，其fuzzing占位符为`PATH`

```http
POST /api/doSomething?qurey=PATH HTTP/1.1
Host: a.com
Content-Length: 24
User-Agent: milaogiu browser (21.1)
Accept: application/json
Content-Type: application/json
Connection: keep-alive

path=PATH
```

假设`PATH=/etc`时响应匹配了递归条件，此时的实际请求为

```http
POST /api/doSomething?qurey=/etc HTTP/1.1
Host: a.com
Content-Length: 24
User-Agent: milaogiu browser (21.1)
Accept: application/json
Content-Type: application/json
Connection: keep-alive

path=/etc
```

递归任务使用的模板通过往替换的payload尾部插入`ReactRecursionControl.Splitter`与`ReactRecursionControl.Keyword`生成，假设`ReactRecursionControl.Splitter="/"`，`ReactRecursionControl.Keyword="PATH"`，则生成的请求模板为

```http
POST /api/doSomething?qurey=/etc/PATH HTTP/1.1
Host: a.com
Content-Length: 24
User-Agent: milaogiu browser (21.1)
Accept: application/json
Content-Type: application/json
Connection: keep-alive

path=/etc/PATH
```

这即为递归任务使用的请求模板。

FuzzGIU支持递归与`sniper`模式同时启用，这种情况略微复杂一些。同样使用上文中的请求模板，`sniper`模式会先让url部分的占位符遍历payload列表中的所有payload，将请求体中的占位符替换为空，并发送这些请求。假设`ReactRecursionControl`的值不变，url部分的`PATH=/etc`时，递归条件匹配了，则生成的请求模板为

```http
POST /api/doSomething?qurey=/etc/PATH HTTP/1.1
Host: a.com
Content-Length: 24
User-Agent: milaogiu browser (21.1)
Accept: application/json
Content-Type: application/json
Connection: keep-alive

path=
```

当url部分的占位符遍历完payload列表了，就轮到请求体部分的占位符遍历payload列表。假设请求体部分的`PATH=/var`时匹配了递归条件，生成的请求模板则为

```http
POST /api/doSomething?qurey= HTTP/1.1
Host: a.com
Content-Length: 24
User-Agent: milaogiu browser (21.1)
Accept: application/json
Content-Type: application/json
Connection: keep-alive

path=/var/PATH
```

这样就通过一个`sniper`+递归模式，生成了两个子任务。

#### `React.Matcher`与`React.Filter`

在递归处理完成后，FuzzGIU就使用`React.Matcher`与`React.Filter`（类型均为`fuzzTypes.Match`）来匹配与过滤响应包，响应包类型为`fuzzTypes.Resp`

```go
type Match struct {
    Code  Ranges    `json:"code,omitempty"`
    Lines Ranges    `json:"lines,omitempty"`
    Words Ranges    `json:"words,omitempty"`
    Size  Ranges    `json:"size,omitempty"`
    Regex string    `json:"regex,omitempty"`
    Mode  string    `json:"mode,omitempty"`
    Time  TimeBound `json:"time,omitempty"`
}

// Range 表示一个范围中的全部整数，上下界都是闭合的
type Range struct {
    Upper int `json:"upper,omitempty"`
    Lower int `json:"lower,omitempty"`
}

type Ranges []Range

// Resp 响应对象
type Resp struct {
    HttpResponse      *http.Response
    ResponseTime      time.Duration
    Size              int
    Words             int
    Lines             int
    HttpRedirectChain string         
    RawResponse       []byte         
    ErrMsg            string
}
```

`stageRequest.DoRequest`内置的协议会根据`fuzzTypes.Resp.RawResponse`计算其统计数据（`Size`、`Words`与`Lines`）。自定义的`requester`可能计算这些统计数据，也可能留空。但若需要计算这些统计数据，`fuzzTypes.Resp`提供了`Statistic`接收器方法，无需自行实现计算逻辑。

`Match`对象提供了`MatchResponse(*fuzzTypes.Resp)`接收器用于匹配响应数据，默认的reactor使用此接收器进行匹配，其逻辑比较直白，这里就不解释了。当`React.Filter.MatchResponse`为假，且`React.Matcher.MatchResponse`为真时，将`Reaction`的`ReactOutput`设置为开启，从而将结果输出到输出流中。

```go
// 决定是否过滤，自定义reactor若没有标识响应是否会被过滤，根据Matcher和Filter确定
filtered := fuzz1.React.Filter.MatchResponse(resp)
matched := fuzz1.React.Matcher.MatchResponse(resp)
if filtered {
    reaction.Flag |= fuzzTypes.ReactFiltered
}
if matched {
    reaction.Flag |= fuzzTypes.ReactMatch
}
// 仅当没被标记为过滤，且被标记为匹配，或者出错时输出
if !filtered && matched || !fuzz1.React.IgnoreError && resp.ErrMsg != "" {
    reaction.Flag |= fuzzTypes.ReactOutput
}
```

#### 反应器插件-`React.Reactor`

在执行完默认的响应包匹配后，`React`函数会检查`React.Reactor`插件名是否为空，如果不为空，则调用`Reactor`插件

```go
// reactor插件调用 react.go#L79
if fuzz1.React.Reactor.Name != "" {
    pluginReaction := plugin.React(fuzz1.React.Reactor, reqSend, resp)
    if pluginReaction.Flag&fuzzTypes.ReactMerge != 0 { // 将默认响应逻辑产生的reaction归并
        mergeReaction(pluginReaction, reaction)
    } else {
        resourcePool.PutReaction(reaction)
        reaction = pluginReaction
    }
}
```

回顾README的内容，`Reactor`插件接口为

```go
func React(*fuzzTypes.Req, *fuzzTypes.Resp, /*用户自定义参数*/) *fuzzTypes.Reaction
```

因此反应流程可以由插件完全接管，亦可在插件返回的`Reaction`中指定`ReactMerge`这个标志位，从而配合默认的反应逻辑补全插件未处理的部分。

```go
type Reaction struct {
    Flag   uint32 `json:"flag,omitempty"` // 响应标志
    Output struct {
        Msg       string `json:"msg,omitempty"`       // 输出信息
        Overwrite bool   `json:"overwrite,omitempty"` // 输出信息是否覆盖默认输出信息
    } `json:"output,omitempty"`
    NewJob *Fuzz `json:"new_job,omitempty"` // 如果要添加新任务，新任务结构体指针
    NewReq *Req  `json:"new_req,omitempty"` // 如果要添加新请求，新请求结构体指针
}

const (
	ReactOutput = 1 << iota
	ReactAddJob
	ReactStopJob
	ReactFiltered
	ReactMatch
	ReactAddReq
    ReactMerge
)
```

在此之后，`React`函数会根据获取到的`Reaction`决定是否输出，若当前的`Reaction`指定了添加新任务/请求，还会在输出后在`Reaction`中添加追溯信息。

```go
// 生成并输出消息
if reaction.Flag&fuzzTypes.ReactOutput != 0 {
    o := output.GetOutputObj()
    defer output.PutOutputObj(o)
    o.Msg = reaction.Output.Msg
    if !reaction.Output.Overwrite {
        // 不覆盖默认输出信息，则加入默认输出信息
    }
    outCtx.Output(o)
}
// 输出消息后添加追溯信息(keyword:payload对)，易于追踪，由于消息已经输出，所以改Msg段没问题
if reaction.Flag&fuzzTypes.ReactAddReq != 0 || reaction.Flag&fuzzTypes.ReactAddJob != 0 {
    AppendReactTraceInfo(reaction, keywordsUsed, payloadEachKeyword)
}
return reaction
```

至此，`stageReact.Reat`函数就结束了，但是对`Reaction`对象的处理还未结束。所有这里返回的`Reaction`对象最终都会放入协程池的结果队列中，在fuzz.go中，任务添加后，以及程序退出前都会从协程池结果中取出这些`Reaction`对象并藉由`fuzz.handleReaction`处理。

```go
for r := routinePool.GetSingleResult(); r != nil; r = routinePool.GetSingleResult() {
    stopJob, addReq, newJobsFromHandle = handleReaction(jobCtx, r)
	//...
}
```

`fuzz.handleReaction`的总体流程如下

```go
// handleReaction 处理反应 fuzz.go#L60
func handleReaction(jobCtx *fuzzCtx.JobCtx, r *fuzzTypes.Reaction) (stopJob bool, addReq bool,
	newJobs []*fuzzTypes.Fuzz) {
	defer resourcePool.PutReaction(r)
	if r.Flag&fuzzTypes.ReactAddJob != 0 && r.NewJob != nil {
		//...输出追溯信息
		newJobs = append(newJobs, r.NewJob)
		jobCtx.OutputCtx.Counter.Complete(counter.CntrDerivedJobs)
	}
	if r.Flag&fuzzTypes.ReactStopJob != 0 {
        // ...
		jobCtx.RP.Clear()
		stopJob = true
	}
	if r.Flag&fuzzTypes.ReactAddReq != 0 && r.NewReq != nil {
		addReq = true
		newTask := fuzzCtx.GetTaskCtx()
		*newTask = fuzzCtx.TaskCtx{
			JobCtx:      jobCtx,
			ViaReaction: r,
		}
		var newJobsFromTrySub []*fuzzTypes.Fuzz
		stopJob, newJobsFromTrySub = trySubmit(jobCtx, newTask, rp.ExecMinor)
		//...
	}
	return
}
```

如README中所述，`Reactor`插件能够反过来调控fuzzing流程本身，就是通过这个函数实现的。这个函数会根据返回的`Reaction.Flag`决定是否添加新任务/新请求或停止当前任务的执行。

`fuzz.doJobInter`在fuzz主循环结束后，会从协程池中收集所有的结果，在确保不漏之后，就会退出

```go
// fuzz主循环，若循环尾为-1则代表无限循环，什么时候结束取决于迭代器逻辑
for i := iter.Start; i < iter.End || iter.End == fuzzTypes.InfiniteLoop; i++ {
    //...
}

newJobs = append(newJobs, drainRp(jobCtx)...)
return
```

然后，`fuzzTypes.Fuzz`的生命周期就结束了。