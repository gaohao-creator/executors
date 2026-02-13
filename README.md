## executors

## 简介

`executors` 是一个基于 Go 泛型的轻量级任务执行与调度库。
它提供线程池执行器、`Future` 异步结果模型，以及延迟执行、固定频率和 CRON 表达式调度能力。
你可以用它快速构建并发任务处理流程，统一管理任务提交、结果回调与调度生命周期。
适合用于后台任务、批处理作业和简单的定时任务编排场景。


## Example

```go
package main

import (
	"context"
	"fmt"
	"time"

	"github.com/gaohao-creator/executors"
)

func main() {
	executor := executors.NewPoolScheduleExecutor(executors.WithMaxConcurrent(10))
	defer executor.Shutdown(context.Background())

	cancel, err := executor.ScheduleFuncAtCronRate(
		func(ctx context.Context) {
			fmt.Println("hello", time.Now().Format(time.RFC3339))
		},
		executors.CRONRule{
			Expr:     "*/1 * * * *",
			Timezone: "Local",
		},
	)
	if err != nil {
		panic(err)
	}
	defer cancel()

	time.Sleep(3 * time.Minute)
}

```
