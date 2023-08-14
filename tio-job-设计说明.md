## 背景与问题

1. 项目和产品开发中，多处都有与设备强相关的任务管理功能，用于配置、控制、管理设备，工作重复
2. 曾比较多的用到了批量设备方法调用、批量设置 shadow
3. 多系统实现不一、实现的结果好坏不同
4. 上层业务系统离设备较 tio（或 iothub）远，在实时性、性能、集成复杂度方面都不利

实例：
   1. OTA 任务下发要知道设备是否在线，不要无谓重试
   2. 业务平台需要监听设备上下线、并确认设备准备好接收任务后，才合适下发任务
   3. 以上二者都采用的 direct method 与设备通信，与其异步执行、记录历史任务状态的需求不匹配
   4. 当有大量任务并发时，如何控制并发速度（如 OTA 希望前100个设备OTA成功才大面积下发）、处理性能问题，需要各个上层系统处理÷

## 目的与目标
**目的：**

在 tio shadow、direct method 之外，补齐与设备交互强相关的任务管理的需求，并且通过任务管理（Job）提升 shadow、direct method 的易用性和实用性，
—— 将需要批量的异步执行、定时执行、关心每次执行状态的工作放到任务管理中。

**目标**：

提供一个通用的设备任务管理模块，管理好任务的生命周期、优先级等，并提供上层业务集成等接口。

### 设计要点简述

**特性**： 超时失败、重试、时间计划（暂不做维护时间窗口） （终止策略暂不做）
**与设备交互**： 主动获取任务、被动获取任务， 更新任务
**与上层应用交互**：管理（增、删、改、取消），查询。 暂不做 被动接收任务状态变化通知， AWS 中有 结合namespace 的 MQTT 通知 [参考](https://docs.aws.amazon.com/iot/latest/apireference/API_CreateJob.html#API_CreateJob_RequestSyntax)

### 与 AWS IoT Jobs 的异同
概念都是一致的。 
流程也一致。  
不同的主要有  

- tio 的 job 参照 azure 和 阿里云，支持设备直接方法调用和设置shadow
- 任务属性中增加“**操作类型**”（operation，如 ota、reboot） —— aws 将其放到可自定义的 job doc 中，没有约束，且不可作为查询条件。系统保留的操作类型为设备直接方法调用`$directMethod/`为前缀，比如 `$directMethod/turnOnLight`，  设置 shadow  `$updateShadow/`为前缀，比如  `$updateShadow/reportConfig`， 其对应有固定的 Job Doc 格式（见 API 文档）。其他为自定义job，需要和设备通过 job 的 topic 进行互动。
- 暂时不实现部分功能（比如终止策略）
## 核心概念
> 参考 [任务 - AWS IoT Core](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/iot-jobs.html)

### 基本概念  [任务关键概念 - AWS IoT Core](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/key-concepts-jobs.html)
以下是使用  Jobs 时需要了解的基本概念。
**任务（Job）**
任务是被发送到一台或多台连接到 tio 的设备并在这些设备上运行的远程操作。例如，您可以定义一个任务，该任务指示一组设备下载并安装应用程序或运行固件更新、重启、轮换证书或执行远程故障排除操作。
**任务文档 （Job Doc）**
任务文档是 UTF-8 编码的 JSON 文档，其中包含您的设备执行任务所需的信息，作为创建 Job 时的参数。
**目标 （Target）**
在创建任务时，您需要指定一系列目标，它们是应执行操作的设备。目标当前只能是 thingId 列表。
> 后续考虑增加“ thing group” —— 可以是静态由 thingId 组成，也可以通过定义 Shadow SQL 查询

**任务执行 （Task）**
任务执行是目标设备上的任务的实例。目标通过任务操作了类型和任务文档来开始执行任务。目标随后会执行指定的操作并将其进度报告给 tio。执行编号是特定目标上的任务执行的唯一标识符。 Jobs 服务提供的命令可跟踪目标上任务执行的进度以及某个任务跨所有目标的进度。
### 任务配置概念
以下概念可以帮助您了解如何配置任务。
**推出 （Rollout）**
您可以指定向目标发送待处理任务执行通知的速度。这样，您就可以创建一个分段推出以更好地管理更新、重启和其它操作。您可以使用静态推出速率来指定每分钟可通知的最大任务目标数。
**超时（Timeout）**
只要任务部署卡在 IN_PROGRESS 状态的时间超出预期，您就会收到任务超时通知。
**重试（Retry）—— 暂不支持**
通过任务重试，可以在任务失败和/或超时时重试任务执行。您最多可以重试 10 次任务执行。您可以监控和跟踪重试的进度以及任务执行是否成功。
推出配置特定于您的任务，而超时和重试配置特定于任务执行。
**调度（Schedule）**
配置任务的开始时间、结束时间、结束时的动作（停止任务推广、取消、强制取消）
![image.png](https://cdn.nlark.com/yuque/0/2022/png/535760/1669631136331-fb34ef17-f1a6-47f5-97b6-455f1ec0fdf6.png#averageHue=%23fefefe&clientId=u7771c629-51d2-4&from=paste&height=384&id=uf1151557&originHeight=1074&originWidth=1262&originalType=binary&ratio=1&rotation=0&showTitle=false&size=163685&status=done&style=none&taskId=u7b57da9c-9942-4866-972b-11d196538ee&title=&width=451)

## 任务和任务执行状态 [任务和任务执行状态 - AWS IoT Core](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/iot-jobs-lifecycle.html)
**任务状态（Job）**
```
                                           delete
                  ┌─────────────────────────────────────────────────┐
                  │                                                 │
                  │             ┌───────────────────────────────────┤
                  │             │          delete  force            │
                  │             │                                   │
                  │             │                                   ▼
 create job ──► WAITING ───► IN_PROGRESS ────────► COMPLETED ──────► REMOVING ─────► deleted from tio
                  │             │                           delete  ▲
                  │             │ cancel                            │
                  │             │                                   │delete
                  │             ▼                                   │
                  └───────► CANCELING ──────────► CANCELED ─────────┘

```



**任务执行状态（Task）**

| **任务执行状态** | **由设备发起？** | **由 tio 发起？** | **终端状态？** | **是否可以重试？** |
| --- | --- | --- | --- | --- |
| QUEUED | 否 | 是 | 否 | 不适用 |
| SENT | 否 | 是 | 否 | 不适用 |
| IN_PROGRESS | 是 | 否 | 否 | 不适用 |
| SUCCEEDED | 是 | 否 | 是 | 不适用 |
| FAILED | 是 | 否 | 是 | 是 |
| TIMED_OUT | 否 | 是 | 是 | 是 |
| REJECTED | 是 | 否 | 是 | 否 |
| CANCELED | 否 | 是 | 是 | 否 |

## 设备工作流程
> 如下工作流程仅针对于自定义类型的 Job ，对于设备直接方法调用和shadow更新类型的 Job 设备侧无需为 Job 再额外对接。
> 自定义 Job 暂未完全实现，设计上相应的 topic、数据类型等都已规划定义，后续实现和设备的交互。

1. 当设备首次联机时，它应订阅设备的 notify-next 主题。
2. 使用 jobId $next 调用 [DescribeJobExecution](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/jobs-mqtt-api.html#mqtt-describejobexecution) MQTT API 以获取下一个任务、其任务文档和其他详细信息，包括保存在 statusDetails 中的任何状态。如果任务文档具有代码文件签名，则您必须验证签名，然后才能继续处理任务请求。
3. 调用 [UpdateJobExecution](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/jobs-mqtt-api.html#mqtt-updatejobexecution) MQTT API 以更新任务状态。或者，要在一个调用中将此步骤与上一步骤合并，设备可调用 [StartNextPendingJobExecution](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/jobs-mqtt-api.html#mqtt-startnextpendingjobexecution)。
4. （可选）您可在调用 [UpdateJobExecution](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/jobs-mqtt-api.html#mqtt-updatejobexecution) 或 [StartNextPendingJobExecution](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/jobs-mqtt-api.html#mqtt-startnextpendingjobexecution) 时为 stepTimeoutInMinutes 设置值来添加步骤计时器。
5. 使用 [UpdateJobExecution](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/jobs-mqtt-api.html#mqtt-updatejobexecution) MQTT API 执行任务文档所指定的操作以报告任务的进度。
6. 通过使用此 jobId 调用 [DescribeJobExecution](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/jobs-mqtt-api.html#mqtt-describejobexecution) MQTT API 来继续监控任务执行。如果删除了任务执行，[DescribeJobExecution](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/jobs-mqtt-api.html#mqtt-describejobexecution) 将返回 ResourceNotFoundException。如果在设备运行任务时取消或删除了任务执行，则设备应能够恢复到有效状态。
7. 在任务完成后调用 [UpdateJobExecution](https://docs.aws.amazon.com/zh_cn/iot/latest/developerguide/jobs-mqtt-api.html#mqtt-updatejobexecution) MQTT API 以更新任务状态并报告成功或失败。
8. 由于此任务的执行状态已更改为最终状态，因此，可用于执行的下一个任务（如果有）将发生更改。设备将收到下一个待处理任务执行已更改的通知。此时，设备将按照步骤 2 中所述继续操作。

如果设备保持联机状态，则它在完成任务或添加新的待处理任务执行时，将继续收到下一个待处理任务执行的通知，包括其任务执行数据。在发生此情况时，设备将按照步骤 2 中所述继续操作。
## API
#### Status
```go
type Status string

const (
	StatusWaiting    Status = "WAITING"     // waiting to schedule
	StatusInProgress Status = "IN_PROGRESS" // tasks under job can be sent to device
	StatusCanceling  Status = "CANCELING"   // canceling, cancel tasks or has tasks running that can not be canceled
	StatusCanceled   Status = "CANCELED"    // canceled by api or schedule
	StatusCompleted  Status = "COMPLETED"   // all task in terminal status
	StatusRemoving   Status = "REMOVING"    // job is removing, job will be deleted after this status
)
```
#### TaskStatus
```go
type TaskStatus string

const (
	TaskQueued     TaskStatus = "QUEUED"      // waiting to schedule
	TaskSent       TaskStatus = "SENT"        // scheduled task, can be sent to device
	TaskInProgress TaskStatus = "IN_PROGRESS" // device report task in progress
	TaskFailed     TaskStatus = "FAILED"      // device report task failed
	TaskSucceeded  TaskStatus = "SUCCEEDED"   // device report task succeeded
	TaskCanceled   TaskStatus = "CANCELED"    // canceled by api or schedule
	TaskTimeOut    TaskStatus = "TIMED_OUT"   // takes too long time to stay in IN_PROGRESS status
	TaskRejected   TaskStatus = "REJECTED"    // rejected by device
)
```
#### Task
```go
type Task struct {
    JobId     string `json:"jobId"`
    TaskId    int64  `json:"taskId"`
    ThingId   string `json:"thingId"`
    Operation string `json:"operation"`

    ForceCanceled bool          `json:"forceCanceled"`
    Status        TaskStatus    `json:"status"`
    StatusDetails StatusDetails `json:"statusDetails"`
    Progress      uint8         `json:"progress"`
    QueuedAt      *int64        `json:"queuedAt"`
    StartedAt     *int64        `json:"startedAt"`
    CompletedAt   *int64        `json:"completedAt"`
    UpdatedAt     int64         `json:"updatedAt"`
    CreatedAt     int64         `json:"createdAt"`

    Version int `json:"version"`
}
```

### 任务设备 MQTT API
#### 任务设备数据类型
设备与tio交互时使用的数据类型
##### TTaskState
```go
type TTaskState struct {
    Status        TaskStatus    `json:"status"`
    StatusDetails StatusDetails `json:"statusDetails"`
    Progress      int           `json:"progress"` // 0 - 100
    Version       int           `json:"version"`
}
```
##### TTaskSummary
```go
type TTaskSummary struct {
	JobId     string `json:"jobId"`
	TaskId    int64  `json:"taskId"`
	Operation string `json:"operation"`

	QueuedAt  *int64 `json:"queuedAt"` // timestamp in ms
	StartedAt *int64 `json:"startedAt"`
	UpdatedAt int64  `json:"updatedAt"`

	Version int `json:"version"`
}
```
##### TTask
```go

type TTask struct {
	JobId     string `json:"jobId"`
	ThingId   string `json:"thingId"`
	TaskId    int64  `json:"taskId"`
	JobDoc    string `json:"jobDoc"`
	Operation string `json:"operation"`

	Status        TaskStatus    `json:"status"`
	StatusDetails StatusDetails `json:"statusDetails"`
	Progress      int           `json:"progress"` // 0 - 100
	QueuedAt      *int64        `json:"queuedAt"` // timestamp in ms
	StartedAt     *int64        `json:"startedAt"`
	UpdatedAt     int64         `json:"updatedAt"`

	Version int `json:"version"`
}
```
##### ErrResp
错误（rejected）响应的统一格式为：
```json
{
  "code": 200,
  "message": "OK",
  "timestamp": 1691052837000,
  "clientToken": "xxxx"
}
```
#### 接收任务通知
接收待执行任务列表通知
$iothub/things/_thingId_/jobs/notify    
Request: 空  
Response:  
```json
{
  "tasks" : [ TTaskSummary ... ],
  "timestamp": timestamp
}
```

接收下一个待执行任务通知（按任务状态（IN_PROGRESS > QUEUED）、创建时间排序的第一个）    
$iothub/things/_thingId_/jobs/notify-next    
Request: 空    
Response:    
```json
{
  "tasks" : TTask,
  "timestamp": timestamp,
}
```

#### 主动获取任务
获取任务列表    
$iothub/things/_thingId_/jobs/get   
$iothub/things/_thingId_/jobs/get/accepted 和 $iothub/things/_thingId_/jobs/get/rejected    
Request: 空    
Response:    
```json
{
  "inProgressTasks" : [ TTaskSummary ... ], 
  "queuedTasks" : [ TTaskSummary ... ],
  "timestamp" : 1489096425069,
  "clientToken" : "client-001"
}
```

获取具体任务
$iothub/things/_thingId_/jobs/_jobId_/get ， jobId 为 $next 时获取 next job    
```json
{ 
  "jobId" : "022",
  "thingId" : "MyThing",
  "taskId": long,
  "clientToken": "string" 
}
```

$iothub/things/_thingId_/jobs/_jobId_/get/accepted 和$iothub/things/_thingId_/jobs/_jobId_/get/rejected    
Response：    
```json
{
  "task": TTask,
  "timestamp": timestamp,
  "clientToken": "string"
}
```

获取并开始下一个任务    
$iothub/things/_thingId_/jobs/start-next    
```json
{ 
  "statusDetails": {
    "string": "job-execution-state"
    ...
  },
  "clientToken": "string"
}
```
Response:    
```json
{
  "task": TTask,
  "timestamp": timestamp,
  "clientToken": "string"
}
```
#### 更新任务
$iothub/things/_thingId_/jobs/_jobId_/update    
```json
{
  "taskId": long,
  "status": "job-execution-state",
  "statusDetails": { 
    "string": "string"
    ...
  },
  "progress": int, // 0-100
  "version": "number",
  "clientToken": "string"
}
```
$iothub/things/_thingId_/jobs/_jobId_/update/accepted 和 $iothub/things/_thingId_/jobs/_jobId_/update/rejected    
```json
{
  "taskState": TTaskState,
  "jobDoc": "string",
  "timestamp": timestamp,
  "clientToken": "string"
}
```
### 任务管理 HTTP API
> 以下做该要说明，具体参见 tio 的 [Swagger API 文档](https://ruffjs.github.io/tio/#/jobs)

#### 数据类型
##### JobDetail
```go
type Detail struct {
    JobId string `json:"jobId"`

    TargetConfig     TargetConfig      `json:"targetConfig"`
    JobDoc           map[string]any    `json:"jobDoc"`
    Description      string            `json:"description"`
    Operation        string            `json:"operation"`
    SchedulingConfig *SchedulingConfig `json:"schedulingConfig"`
    RolloutConfig    *RolloutConfig    `json:"rolloutConfig"`
    RetryConfig      *RetryConfig      `json:"retryConfig"`
    TimeoutConfig    *TimeoutConfig    `json:"timeoutConfig"`

    Status         Status         `json:"status"`
    ForceCanceled  bool           `json:"forceCanceled"`
    ProcessDetails ProcessDetails `json:"processDetails"`
    Comment        string         `json:"comment"`
    ReasonCode     string         `json:"reasonCode"`

    StartedAt   *int64 `json:"startedAt"`
    CompletedAt *int64 `json:"completedAt"`
    UpdatedAt   int64  `json:"updatedAt"`
    CreatedAt   int64  `json:"createdAt"`

    Version int `json:"version"`
}
```
##### JobSummary
```go
type Summary struct {
    JobId     string `json:"jobId"`
    Operation string `json:"operation"`

    Status      Status `json:"status"`
    StartedAt   *int64 `json:"startedAt"`
    CompletedAt *int64 `json:"completedAt"`
    UpdatedAt   int64  `json:"updatedAt"`
    CreatedAt   int64  `json:"createdAt"`

    Version int `json:"version"`
}
```
##### JobTask
```go
type Task struct {
    JobId     string `json:"jobId"`
    TaskId    int64  `json:"taskId"`
    ThingId   string `json:"thingId"`
    Operation string `json:"operation"`

    ForceCanceled bool          `json:"forceCanceled"`
    Status        TaskStatus    `json:"status"`
    StatusDetails StatusDetails `json:"statusDetails"`
    Progress      uint8         `json:"progress"`
    QueuedAt      *int64        `json:"queuedAt"`
    StartedAt     *int64        `json:"startedAt"`
    CompletedAt   *int64        `json:"completedAt"`
    UpdatedAt     int64         `json:"updatedAt"`
    CreatedAt     int64         `json:"createdAt"`

    Version int `json:"version"`
}
```
##### JobTaskSummary
```go
type TaskSummary struct {
    TaskId    int64  `json:"taskId"`
    JobId     string `json:"jobId"`
    ThingId   string `json:"thingId"`
    Operation string `json:"operation"`

    RetryAttempt uint8      `json:"retryAttempt"`
    Status       TaskStatus `json:"status"`
    Progress     uint8      `json:"progress"`
    QueuedAt     *int64     `json:"queuedAt"`
    StartedAt    *int64     `json:"startedAt"`
    CompletedAt  *int64     `json:"completedAt"`
    UpdatedAt    int64      `json:"updatedAt"`
    CreatedAt    int64      `json:"createdAt"`
}
```

#### API
> API path 省略了以下API共有的前缀，比如  /api/v1

API 返回值统一格式数据结构 RespData
```json
{
  code: int;
  message: string;
  data: T;
}
```
以下在说明接口返回值时仅说明 `data` 部分。
##### 创建任务 
`POST /jobs`
```json
{
  "jobId": "string", // 可选， 必须唯一
  "jobDoc": {},
  "description": "string",
  "operation": "string", 
  
  "targetConfig": {
    "type": "THING_ID",  // 后续考虑可以支持 QUERY 或 GROUP
    "things": ["string"] // thingId 列表
  }, 
  "rolloutConfig": {
    "maxPerMinute": int,
  },
  "schedulingConfig": {  // 可选
    "startTime": "string",
    "endTime": "string",
    "endTimeBehavior": "string", // STOP_ROLLOUT | CANCEL | FORCE_CANCEL
    // 维护窗口暂不实现
    "maintenanceWindows": [
      {
        "durationInMinutes": 70,
        "startTime": "cron(0 17 ? * MON *)"
      }
    ]
  },
  "retryConfig": {  // 可选，暂不实现
    "criteriaList": [ 
      { 
        "failureType": "FAILED | TIMED_OUT | ALL",
        "numberOfRetries": 1  // 0 - 10
      }
    ]
  },
  "timeoutConfig": { 
    "inProgressMinutes": long
  }
}

```
Resp： JobDetail
##### 更新任务
`PUT /jobs/{jobId}`
```json
{
  "description": "string",
  "retryConfig": { 
    "criteriaList": [ 
      { 
        "failureType": "string",
        "numberOfRetries": number
      }
    ]
  },
  "timeoutConfig": { 
    "inProgressMinutes": number
  }
}
```
Resp data 无
##### 取消任务
`PUT /jobs/{_jobId_}/cancel?force=_force_` 
  "force":  可选参数，true 时可取消 QUEUED、IN_PROGRESS 状态的任务执行，否则只是 QUEUED 状态的被取消
```json
{ 
  "comment": "string",
  "reasonCode": "string"
}
```
Resp 无
##### 取消任务执行
`PUT /things/{thingId}/jobs/{jobId}/cancel?force=force`
```json

{
  "version": number,
  "statusDetails": { 
    "string" : "string" 
  }
}
```
Resp 无
##### 删除任务
`DELETE /jobs/{jobId}?force=force`
force: 可选参数，true 时可删除状态为 IN_PROGRESS 的任务。否则只能删除终结状态的任务 ("COMPLETED" 、"CANCELED") 
Resp 无
##### 删除任务执行
`DELETE /things/{thingId}/jobs/{jobId}/task/{taskId}?force=force`
Resp 无
##### 获取任务详情
`GET /jobs/{jobId}`
Resp: JobDetail

##### 获取任务执行详情
`GET /things/{thingId}/jobs/{jobId}?taskId={taskId}`
Resp: JobTask
##### 获取任务列表
`GET /jobs?status=status&pageIndex=1&pageSize=10`
Resp
```json
[ JobSummary...]
```
##### 获取任务的执行列表
`GET /jobs/jobId/things?status=status&pageIdex=1&pageSize=10`
Resp
```json
[ JobTaskSummary...]
```
##### 获取设备的任务执行列表
`GET /things/{thingId}/jobs?status=status&pageIndex=1&pageSize=10`
Resp
```json
[ JobTaskSummary...]
```


