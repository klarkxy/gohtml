# GoHtml

使用 Go 动态生成 HTML 的轻量级流式构建库。

## 安装

```bash
go get github.com/klarkxy/gohtml
```

## 核心特性

- **`GoTag`**：表示单个 HTML 标签，支持链式嵌套、属性设置、自闭合标签与 `String()` 格式化输出。
- **`GoHtml`**：表示完整 HTML 文档（`head` / `meta` / `link` / `body` / `script`），支持 `String()` 缩进输出与 `MinString()` 紧凑输出。
- **语义化快捷方法**：内置常见 HTML 标签与属性方法（见 [`api.go`](api.go)、[`attr.go`](attr.go)、[`self.go`](self.go)、[`singleattr.go`](singleattr.go)）。
- **Bootstrap 子包**：提供 [`bootstrap/`](bootstrap/) 快速生成 Bootstrap 3 / 4 页面骨架。

## 快速开始

### 基础标签与属性

```go
package main

import (
	"fmt"

	"github.com/klarkxy/gohtml"
)

func main() {
	p := gohtml.Tag("p").Text("Hello World!")
	fmt.Println(p.String())

	a := gohtml.Tag("a").Attr("href", "https://www.zhihu.com/").Text("打开知乎")
	fmt.Println(a.String())
}
```

输出：

```html
<p>
  Hello World!
</p>
<a href="https://www.zhihu.com/">
  打开知乎
</a>
```

设置多个属性时，可链式调用 `Attr`，也可在单次调用中传入多组键值对；自闭合标签调用 `.Self()`：

```go
btn := gohtml.Tag("button").Attr("type", "button", "href", "https://www.zhihu.com/").Text("打开知乎")
meta := gohtml.Tag("meta").Attr("http-equiv", "X-UA-Compatible").Attr("content", "IE=edge").Self()
```

### 标签嵌套与语义化写法

```go
form := gohtml.Form()
form.H2().Text("Please Sign In")
form.Input().Type("username").Placeholder("Username").Required().Autofocus()
form.Input().Type("password").Placeholder("Password").Required()
divLabel := form.Div().Label()
divLabel.Input().Type("checkbox").Value("Remember me")
divLabel.Text("Remember me.")
form.Button().Type("submit").Text("Sign in")
fmt.Println(form.String())
```

### 构建完整 HTML 页面（`GoHtml`）

`gohtml.NewHtml()` 生成包含标准文档结构的页面对象，可通过 `Html()`、`Head()`、`Body()`、`Meta()`、`Link()`、`Script()` 组装内容，并使用 `String()` 或 `MinString()` 输出：

```go
page := gohtml.NewHtml()
page.Html().Lang("zh-CN")
page.Meta().Charset("utf-8")
page.Meta().Name("viewport").Content("width=device-width, initial-scale=1")
page.Link().Href("https://cdn.jsdelivr.net/npm/bootstrap@3.3.7/dist/css/bootstrap.min.css").Rel("stylesheet")
page.Head().Title().Text("Bootstrap 101 Template")
page.Body().H1().Text("Hello World!")
page.Script().Src("https://cdn.bootcss.com/jquery/3.4.1/jquery.min.js")

fmt.Println(page.String())
```

更多完整示例见 [`example/`](example/) 与 [`bootstrap/README.md`](bootstrap/README.md)。

## 开发与构建

```bash
go build ./...
go vet ./...
go test ./...
```

标签/属性快捷方法代码由 [`tools/apimaker.go`](tools/apimaker.go) 根据 `tools/*.txt` 生成。

## License

本项目采用 [MIT License](LICENSE)。
