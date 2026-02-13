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
	"time"

	"github.com/gaohao-creator/executors"
)

type Person struct {
	Name string
}

func main() {

	executor := executors.NewPoolExecutorService[Person](executors.WithMaxConcurrent(10))

	callable := executors.CallableFunc[Person](func(ctx context.Context) (Person, error) {
		time.Sleep(1 * time.Second)
		return Person{
			Name: "future",
		}, nil
	})

	f1, err := executor.Submit(callable)
	if err != nil {
		panic(err)
	}
	// get, block until async task completed
	got, err := f1.Get(context.Background())
	if err != nil {
		panic(err)
	}
	println(got.Name)

	f2, _ := executor.Submit(callable)
	// then, add callback when call succeed
	f2.Then(func(val Person) {
		println(val.Name)
	})

	f3, _ := executor.Submit(callable)
	// catch, add callback when call failed
	f3.Catch(func(err error) {
		println(err.Error())
	})
}

```
