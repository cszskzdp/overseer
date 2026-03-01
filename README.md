# overseer 
## 该源码引用（[jpillora/overseer](https://github.com/jpillora/overseer)），做了一小点调整

`overseer` 这是一个用于在 Go（golang）语言中创建可监控、能优雅重启、可自动升级的二进制文件的工具包。该项目的主要目标是简化自升级二进制文件的创建过程，使其能与标准进程管理器兼容；其次，它还应提供一个简洁且简单的 API，并具有合理的默认设置。

![overseer diagram](https://docs.google.com/drawings/d/1o12njYyRILy3UDs2E6JzyJEl0psU4ePYiMQ20jiuVOY/pub?w=566&h=284)

通常，优雅的重启是由活动进程（深蓝色）完成的，它会关闭其监听器，并将这些匹配的监听套接字文件（绿色）传递给一个新启动的进程。这种重启会导致任何前台进程监控错误地检测到程序崩溃。监督者试图通过使用一个小进程来执行此套接字文件交换，并从活动进程中代理信号和退出代码来解决这个问题。

### 特点

* 简单
* 适用于进程管理器（如 systemd、upstart、supervisor 等）
* 优雅、零停机时间的重启
* 简单的自动升级二进制文件

### 安装

```sh
go get github.com/cszskzdp/overseer
```

### 演示例子

该程序与进程管理器配合使用，支持平稳、零停机时间的重新启动，并能够自行升级其二进制文件。

``` go
package main

import (
	"fmt"
	"log"
	"net/http"
	"time"

	"github.com/cszskzdp/overseer"
	"github.com/cszskzdp/overseer/fetcher"
)

//create another main() to run the overseer process
//and then convert your old main() into a 'prog(state)'
func main() {
	overseer.Run(overseer.Config{
		Program: prog,
		Address: ":3000",
		Fetcher: &fetcher.HTTP{
			URL:      "http://localhost:4000/binaries/myapp",
			Interval: 1 * time.Second,
		},
	})
}

//prog(state) runs in a child process
func prog(state overseer.State) {
	log.Printf("app (%s) listening...", state.ID)
	http.Handle("/", http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "app (%s) says hello\n", state.ID)
	}))
	http.Serve(state.Listener, nil)
}
```

**如何工作**

* `overseer` 使用主进程来检查并安装升级程序，同时使用子进程来运行 `Program`。
* 主进程会监听 `Address` 所设置的端口。
* 应用程序的主要代码都是放在 `Program`，并由子进程进行运行。
* 所有子进程的管道都与主进程相连。
* 主进程接收到的所有信号都会被转发至子进程。
* `Fetcher` 在单独的协程中运行，并按照预先设定的时间间隔检查是否有更新。当 `Fetcher` 返回有效的二进制流（即 `io.Reader` 对象）时，主进程会将其保存到临时位置，进行验证后替换当前的二进制文件，并启动一个优雅的重启过程。
* `fetcher.HTTP` 接受一个 `URL`，它会通过 HEAD 请求持续监测该 URL 的状态，直到检测到有变化。一旦检测到变化，我们就会执行 `GET` 操作获取该 `URL` 的内容，并将其以流的形式传输回 `overseer`。此外，还有 `fetcher.S3` 可供参考。
* 一旦接收到二进制文件，就会使用一个简单的回显令牌对其进行运行，以确认其为 `overseer` 二进制文件。
* 除了特定的重启情况外，活跃的子进程退出将会导致主进程以相同的代码执行退出。因此，**`overseer` 并不是一个进程管理器**。

### 更多例子

访问 [example/](example/) 目录和运行 `example.sh`, 您可以看到以下输出结果:

```sh
$ cd example/
$ sh example.sh
BUILT APP (1)
RUNNING APP
app#1 (c7940a5bfc3f0e8633d3bf775f54bb59f50b338e) listening...
app#1 (c7940a5bfc3f0e8633d3bf775f54bb59f50b338e) says hello
app#1 (c7940a5bfc3f0e8633d3bf775f54bb59f50b338e) says hello
BUILT APP (2)
app#2 (3dacb8bc673c1b4d38f8fb4fad5b017671aa8a67) listening...
app#2 (3dacb8bc673c1b4d38f8fb4fad5b017671aa8a67) says hello
app#2 (3dacb8bc673c1b4d38f8fb4fad5b017671aa8a67) says hello
app#1 (c7940a5bfc3f0e8633d3bf775f54bb59f50b338e) says hello
app#1 (c7940a5bfc3f0e8633d3bf775f54bb59f50b338e) exiting...
BUILT APP (3)
app#3 (b7614e7ff42eed8bb334ed35237743b0e4041678) listening...
app#3 (b7614e7ff42eed8bb334ed35237743b0e4041678) says hello
app#3 (b7614e7ff42eed8bb334ed35237743b0e4041678) says hello
app#2 (3dacb8bc673c1b4d38f8fb4fad5b017671aa8a67) says hello
app#2 (3dacb8bc673c1b4d38f8fb4fad5b017671aa8a67) exiting...
app#3 (b7614e7ff42eed8bb334ed35237743b0e4041678) says hello
```

**注意：** `app#1` 将持续运行，直至最后一个请求被关闭。

#### 仅采用优雅的重启方式

```go
func main() {
	overseer.Run(overseer.Config{
		Program: prog,
		Address: ":3000",
	})
}
```

向 `main` 主进程发送 `SIGUSR2` 信号( `Config.RestartSignal` ) ，即手动触发重启操作。

#### 仅使用自动升级，无需重启

```go
func main() {
	overseer.Run(overseer.Config{
		Program: prog,
		NoRestart: true,
		Fetcher: &fetcher.HTTP{
			URL:      "http://localhost:4000/binaries/myapp",
			Interval: 1 * time.Second,
		},
	})
}
```

您的二进制文件将会自动更新替换并重新启动，适用于创建能够自动升级的命令行应用程序。

#### 通过动态 `URL` 获取不同平台的二进制更新文件

```go
func main() {
	overseer.Run(overseer.Config{
		Program: prog,
		Fetcher: &fetcher.HTTP{
			URL: "http://localhost:4000/binaries/app-"+runtime.GOOS+"-"+runtime.GOARCH,
			//e.g.http://localhost:4000/binaries/app-linux-amd64
		},
	})
}
```

### 常见问题

* 主进程的 `overseer.Config` 无法通过升级进行更改，必须重新启动主进程。
	* 因此, `Addresses` 只能通过重新启动主进程来更改。
* 目前会调用 `mv` 命令来移动文件，因为 `mv` 能够处理跨分区的移动操作，而 `os.Rename` 则不能。
* 应用程序中的 `init()` 初始化函数在启动时会运行两次，一次在主进程中，一次在子进程中。


