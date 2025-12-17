`Fuzzer`对象是[libfgiu](https://github.com/nostalgist134/FuzzGIU/tree/main/libfgiu)库提供给外部使用的主要对象，通过`libfgiu.NewFuzzer`即可获取此对象，调用其接口方法即可实现FuzzGIU的全部功能，并且还能实现部分命令行/http api模式下无法实现的功能。

## libfgiu.NewFuzzer

`libfgiu.NewFuzzer`用于分配一个新的`Fuzzer`对象，其函数声明为

```go
func NewFuzzer(concurrency int, apiConf ...WebApiConfig) (*Fuzzer, error)
```

`concurrency`参数用于控制`Fuzzer`的并发任务数；`apiConf`为可选参数，用来控制是否开启http api模式以及api使用的配置，其类型`libfgiu.WebApiConfig`如下

```go
type WebApiConfig struct {
	ServAddr     string // 监听地址
	TLS          bool   // 是否启用https
	CertFileName string // 若启用https，使用的证书
	CertKeyName  string // 若启用https，使用的密钥
}
```

返回`*libfgiu.Fuzzer`对象指针与错误信息。

**注意**：`Fuzzer`对象仅仅在`apiConf`参数完全不传入的情况下才不开启http api模式，如果传入了此参数，无论是否为空，都会开启http api模式，留空的字段会使用默认值

```go
const (
	defServAddr        = "127.0.0.1:11451"
	defApiCertFileName = "fuzzgiu.cert"
	defApiCertKeyName  = "fuzzgiu.key"
)
```

代替。

## libfgiu.Fuzzer

`libfgiu.Fuzzer`对象没有任何导出字段，仅有导出接口函数，本节中将介绍每个导出接口函数的用法。

### Fuzzer.Start

此函数用于启动`Fuzzer`对象，在调用此函数后，对象才会开始处理其任务列表中的任务

```go
func (f *Fuzzer) Start() error 
```

如果一个`Fuzzer`对象已经停止了（调用了`Fuzzer.Stop`），则不能再次启动而复用此对象，必须调用`NewFuzzer`函数分配新对象。

### Fuzzer.Submit

`Submit`函数用于提交一个fuzz任务，其函数声明为

```go
func (f *Fuzzer) Submit(job *fuzzTypes.Fuzz) (int, error)
```

若提交成功返回`任务id, nil`，否则返回`-1, 错误信息`。

### Fuzzer.Do

```go
func (f *Fuzzer) Do(job *fuzzTypes.Fuzz) (jid int, timeLapsed time.Duration, newJobs []*fuzzTypes.Fuzz, err error)
```

用于阻塞地运行一个任务，返回其任务id、运行时间、衍生任务与错误信息。此函数能够绕过`Fuzzer`对象的部分生命周期判断，因此在非特殊情况下不建议使用。

### Fuzzer.Wait

```go
func (f *Fuzzer) Wait()
```

此函数用于阻塞等待`Fuzzer`对象，直到其处于空闲（即没有任务或者可能的衍生任务需要处理）状态。

### Fuzzer.Stop

```go
func (f *Fuzzer) Stop() error
```

与`Start`函数对应，此函数用于停止`Fuzzer`对象的运行。在此之后，`Fuzzer`对象的生命周期结束，无法重启或者向其中提交任务。若还要使用`Fuzzer`的功能，则需调用`NewFuzzer`获取一个新对象使用。

### Fuzzer.Status

```go
func (f *Fuzzer) Status() int8
```

获取一个`Fuzzer`对象目前所处的状态，可能的返回值为

```go
const (
	FuzzerStatInit    = 0 // 刚使用NewFuzzer函数分配，还未调用Start函数启动
	FuzzerStatRunning = 1 // 正在运行
	FuzzerStatStopped = 2 // 停止运行
)
```

### Fuzzer.StartHttpApi/StopHttpApi/GetApiToken

```go
func (f *Fuzzer) StartHttpApi(apiConf WebApiConfig) error

func (f *Fuzzer) StopHttpApi() error

func (f *Fuzzer) GetApiToken() string
```

这3个函数与http api模式相关，`Start/StopHttpApi`用于启动/停止http api模式；`GetApiToken`用于在http api模式启动的情况下，获取api的16位随机token。

### Fuzzer.GetJob/GetJobIds/StopJob

这3个函数用于根据任务id操控任务，或者获取任务id。其声明如下

```go
// GetJob 获取当前协程池中一个正在运行的任务的任务上下文，并且标记1次占用，防止使用时就被关闭
// 注意，目前版本暂不支持获取到jobCtx后更改，否则可能出现并发安全问题，获取后需要手动调用
// jobCtx.Release方法释放，否则会导致关闭时阻塞
func (f *Fuzzer) GetJob(jid int) (jobCtx *fuzzCtx.JobCtx, ok bool) 

// GetJobIds 获取当前任务池中运行的所有任务的任务id列表
func (f *Fuzzer) GetJobIds() []int

// StopJob 根据任务id停止一个任务
func (f *Fuzzer) StopJob(jid int) error
```

`GetJobIds`用于获取当前`Fuzzer`中正在运行的所有任务的id（在任务队列中尚未运行的任务以及提交失败的任务id不记录），这个任务id与Submit函数中返回的id是一样的。

`GetJob`通过任务id获取对应任务的`fuzzCtx.JobCtx`结构。如果任务id有效，则返回`JobCtx指针, true`，否则返回`nil, false`。在FuzzGIU的设计中，对于fuzz任务的操控主要借助于`fuzzCtx.JobCtx`来完成，具体的操作方法下文中会详细介绍。需要注意的是如果不使用此结构，需要手动调用`JobCtx.Release`方法来释放其占用，否则任务关闭会一直阻塞。

`StopJob`用于根据任务id停止一个任务，如果成功，返回`nil`，否则返回错误信息。

## fuzzCtx.JobCtx

`JobCtx`对象是FuzzGIU用于控制单个任务的主要对象，其声明为

```go
// JobCtx 单个fuzz任务上下文 inspired by eprocess win kernel
type JobCtx struct {
	JobId     int
	ParentId  int
	Job       *fuzzTypes.Fuzz
	RP        IFaceRP // 改为使用interface，这样就避免引用rp包导致引用循环
	OutputCtx *output.Ctx
	GlobCtx   context.Context
	Cancel    context.CancelFunc
	occupied  sync.WaitGroup
	closeOnce sync.Once
}
```

其中的大部分字段都是导出的，可以直接访问，不过目前版本中暂不支持对值进行修改，否则可能引发并发安全问题。`JobCtx`提供了一系列用于控制任务/获取任务信息的接口

```go
// Close 关闭任务上下文，释放其资源
func (jc *JobCtx) Close() error

// Stop 停止当前任务
func (jc *JobCtx) Stop()

// Pause 暂停当前任务
func (jc *JobCtx) Pause()

// Resume 继续执行当前任务
func (jc *JobCtx) Resume()

// Occupy 将jobCtx标记为占用，防止关闭
func (jc *JobCtx) Occupy()

// Release 将jobCtx占用数减一
func (jc *JobCtx) Release()

// GetJobInfo 获取当前任务的任务信息
func (jc *JobCtx) GetJobInfo() *fuzzTypes.Fuzz

// GetJobId 获取任务id
func (jc *JobCtx) GetJobId() int

// GetParentId 获取父任务id
func (jc *JobCtx) GetParentId() int
```

在`Fuzzer`对象中通过`GetJob`即可获取特定任务的`JobCtx`结构，并根据这些接口对任务进行一定的控制。不过正如上文所述，`Fuzzer.GetJob`为了防止`JobCtx`一返回就被关闭，会自动调用`JobCtx.Occupy`，操作完成后需要手动关闭，否则`JobCtx`会在任务结束后调用的`Close`函数上阻塞。

## Output.Ctx

上文中的`fuzzCtx.JobCtx`带有一个指向`Output.Ctx`结构的指针，这个结构是FuzzGIU用来控制任务输出流的主要结构，其声明如下

```go
package outCtx
// ...
type OutputCtx struct {
	Id             int
	TviewOutputCtx *tvw.Ctx
	FileOutputCtx  *fo.Ctx
	ChanOutputCtx  *co.Ctx
	StdoutCtx      *stdout.Ctx
	HttpCtx        *httpOutput.Ctx
	ToWhere        int32
	Counter        *counter.Counter
	Wg             sync.WaitGroup
}

package output
// ...
type (
	Ctx    outCtx.OutputCtx // outCtx.OutputCtx仅定义类成员，类方法在此文件中定义
)
```

这个结构开放了所有的成员，每个成员代表一个输出流的输出上下文，且每个成员都开放了`Output`、`Close`与`Log`函数，从`JobCtx`中拿到这个成员之后，即可对输出流进行操控，或者根据需求输出任意信息。

### OutputCtx.ChanOutputCtx

在`OutputCtx`中，对于go库集成的需求，最重要的是`OutputCtx.ChanOutputCtx`成员。当`fuzzTypes.Fuzz`任务提交时指定了`FuzzControl.OutSettings.ToWhere |= outputFlag.OutToChan`时就会启用管道输出。

`OutputCtx.ChanOutputCtx`提供了直接访问输出接口的方法，可在go代码中直接使用

```go
// OutputChan 获取当前ctx的输出管道
func (c *Ctx) OutputChan() <-chan *outputable.OutObj

// GetSingleOutObj 从管道中取出一个输出对象
func (c *Ctx) GetSingleOutObj() (*outputable.OutObj, bool)

// GetChanCap 获取管道的Cap
func (c *Ctx) GetChanCap() int

// GetChanCurUsed 获取管道Len
func (c *Ctx) GetChanCurUsed() int
```