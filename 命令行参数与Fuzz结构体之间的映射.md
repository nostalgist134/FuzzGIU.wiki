# 命令行参数与Fuzz结构体之间的映射

在 [FuzzGIU模糊测试结构体](https://github.com/nostalgist134/FuzzGIU/wiki/FuzzGIU%E9%83%A8%E5%88%86%E5%AE%9E%E7%8E%B0%E7%BB%86%E8%8A%82#%E6%A8%A1%E7%B3%8A%E6%B5%8B%E8%AF%95%E7%9B%B8%E5%85%B3%E7%BB%93%E6%9E%84%E4%BD%93) 章节我解释了工具使用各个结构体的内部细节与作用，而 [README](https://github.com/nostalgist134/FuzzGIU/blob/main/README.md) 中介绍了各类命令行参数的用法，但尚未详细解释命令行参数是如何映射到Fuzz结构体中的，本页中将给出对照表。

## 参数-Fuzz结构体对照表

### 1. 通用 / 全局参数

通用参数会传入`fuzz`结构体的各个子结构中。

| CLI 参数             | 对应结构体字段                         | 说明                    |
| :------------------- | :------------------------------------- | :---------------------- |
| `-u <url>`           | `fuzz.Preprocess.ReqTemplate.URL`      | 请求模板 URL            |
| `-d <data>`          | `fuzz.Preprocess.ReqTemplate.Data`     | 请求体（POST/PUT 数据） |
| `-r <file>`          | `fuzz.Preprocess.ReqTemplate` **整体** | 解析为完整 Req 结构     |
| `-t <n>`             | `fuzz.Misc.PoolSize`                   | 协程池并发数            |
| `-delay <n>`         | `fuzz.Misc.Delay`                      | 每个任务间隔            |
| `-delay-gran <unit>` | `fuzz.Misc.DelayGranularity`           | 间隔单位（ns/us/ms/s）  |
| `-timeout <n>`       | `fuzz.Send.Timeout`                    | 单次请求超时            |

------

### 2. 请求级参数

| CLI 参数      | 对应结构体字段                                       | 说明                             |
| :------------ | :--------------------------------------------------- | :------------------------------- |
| `-X <verb>`   | `fuzz.Preprocess.ReqTemplate.HttpSpec.Method`        | HTTP 方法                        |
| `-H <header>` | `fuzz.Preprocess.ReqTemplate.HttpSpec.Headers`       | 追加到 Headers 数组              |
| `-b <cookie>` | 同上                                                 | Cookie 被合并成 `Cookie: ...` 头 |
| `-s`          | `fuzz.Preprocess.ReqTemplate.HttpSpec.ForceHttps`    | 强制 HTTPS                       |
| `-http2`      | `fuzz.Preprocess.ReqTemplate.HttpSpec.Version = "2"` | 强制 HTTP/2                      |
| `-F`          | `fuzz.Send.HttpFollowRedirects`                      | 是否跟随 3xx                     |
| `-x <proxy>`  | `fuzz.Send.Proxies`                                  | 代理地址列表                     |
| `-ra`         | `stageSend.HTTPRandomAgent = true`                   | 全局随机 UA                      |

------

### 3. Match / Filter 规则

这些参数会被填充到`fuzz.React.Matcher/Filter`子结构中，具体如下：

| CLI 参数          | 对应结构体字段                   | 说明              |
| :---------------- | :------------------------------- | :---------------- |
| `-mc / -fc`       | `Matcher.Code` / `Filter.Code`   | 状态码区间        |
| `-ms / -fs`       | `Matcher.Size` / `Filter.Size`   | 响应大小区间      |
| `-ml / -fl`       | `Matcher.Lines` / `Filter.Lines` | 响应行数区间      |
| `-mw / -fw`       | `Matcher.Words` / `Filter.Words` | 响应词数区间      |
| `-mr / -fr`       | `Matcher.Regex` / `Filter.Regex` | 正则表达式        |
| `-mt / -ft`       | `Matcher.Time` / `Filter.Time`   | 响应时间区间      |
| `-mmode / -fmode` | `Matcher.Mode` / `Filter.Mode`   | `or` / `and` 逻辑 |

------

### 4. 错误与重试

| CLI 参数       | 对应结构体字段         | 说明             |
| :------------- | :--------------------- | :--------------- |
| `-retry <n>`   | `fuzz.Send.Retry`      | 最大重试次数     |
| `-retry-code`  | `fuzz.Send.RetryCode`  | 触发重试的状态码 |
| `-retry-regex` | `fuzz.Send.RetryRegex` | 触发重试的正则   |

------

### 5. Payload 相关

| CLI 参数                     | 对应结构体字段                                               | 说明             |
| :--------------------------- | :----------------------------------------------------------- | :--------------- |
| `-w <file>::<kw>`            | `fuzz.Preprocess.PlTemp[kw].Generators{Type:"wordlist", Gen:...}` | 字典文件         |
| `-pl-gen <expr>::<kw>`       | 同上，但 `Type:"plugin"`                                     | 插件生成器       |
| `-pl-processor <expr>::<kw>` | `fuzz.Preprocess.PlTemp[kw].Processors`                      | payload 处理器链 |
| `-mode <mode>`               | `fuzz.Preprocess.Mode`                                       | 关键字替换模式   |

------

### 6. 递归扫描

| CLI 参数              | 对应结构体字段                                  | 说明                             |
| :-------------------- | :---------------------------------------------- | :------------------------------- |
| `-R`                  | 整体递归开关                                    | 触发 `RecursionControl` 相关字段 |
| `-rec-depth <n>`      | `fuzz.React.RecursionControl.MaxRecursionDepth` | 最大深度                         |
| `-rec-code <list>`    | `...RecursionControl.StatCodes`                 | 触发状态码                       |
| `-rec-regex <re>`     | `...RecursionControl.Regex`                     | 触发正则                         |
| `-rec-splitter <sep>` | `...RecursionControl.Splitter`                  | 路径分隔符                       |

------

### 7. 插件参数

| CLI 参数          | 对应结构体字段                  | 说明                      |
| :---------------- | :------------------------------ | :------------------------ |
| `-preproc <expr>` | `fuzz.Preprocess.Preprocessors` | 预处理插件链              |
| `-react <expr>`   | `fuzz.React.Reactor`            | 响应处理器插件（仅 1 个） |

------

### 8. 输出控制

| CLI 参数                 | 对应结构体字段                               | 说明        |
| :----------------------- | :------------------------------------------- | :---------- |
| `-o <file>`              | `fuzz.React.OutSettings.OutputFile`          | 结果文件    |
| `-fmt <native/xml/json>` | `fuzz.React.OutSettings.OutputFormat`        | 文件格式    |
| `-v <0-3>`               | `fuzz.React.OutSettings.Verbosity`           | 详细程度    |
| `-ie`                    | `fuzz.React.OutSettings.IgnoreError = true`  | 忽略错误    |
| `-ns`                    | `fuzz.React.OutSettings.NativeStdout = true` | 原生 stdout |

## 其它注意事项

命令行参数结构体`Opt`及其设置逻辑位于`compnents/options`包中；`Opt`结构体通过项目根目录下`opt2fuzz.go`文件中的`opt2fuzz`函数转化为`fuzzTypes.Fuzz`结构体，这一函数负责正确地将`Opt`结构体转为`Fuzz`结构体，并在出现问题时及时退出。若对实际转化过程存疑可查看`options`包与`opt2fuzz.go`中的代码。