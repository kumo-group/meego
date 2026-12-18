# Meego

**Meego** is a customized fork of [Beego](https://github.com/beego/beego), based on **Beego v2.3.10**.

It is maintained and extended for Kumo's application ecosystem, incorporating customizations and enhancements to meet Kumo's application development requirements.

Meego retains the original Beego architecture and development philosophy while providing a foundation for Kumo-specific application development.

## Upstream

- **Original project:** [Beego](https://github.com/beego/beego)
- **Upstream version:** [v2.3.10](https://github.com/beego/beego/releases/tag/v2.3.10)
- **Documentation:** [Beego Documentation](https://doc.meoying.com/en-US/beego/developing/)
- **Source code:** [github.com/beego/beego](https://github.com/beego/beego)

## Quick Start

### Create a project

```bash
mkdir hello
cd hello
```

### Initialize the Go module

```bash
go mod init hello
```

### Install Meego

```bash
go get github.com/beego/meego@latest
```

### Create `hello.go`

```go
package main

import "github.com/beego/meego/server/web"

func main() {
    web.Run()
}
```

### Download dependencies

```bash
go mod tidy
```

### Build and run

```bash
go build -o hello hello.go
./hello
```

Open [http://localhost:8080](http://localhost:8080) in your browser.

## Features

Meego inherits the core capabilities of Beego, including:

- RESTful API development
- MVC architecture
- Modular application structure
- Automatic API documentation
- Annotation-based routing
- Namespace-based routing
- Development tools
- Full-stack web application and API support

## Modules

Meego inherits the following modules from the Beego ecosystem:

- [ORM](https://github.com/beego/beedoc/tree/master/en-US/mvc/model)
- [Session](https://github.com/beego/beedoc/blob/master/en-US/module/session.md)
- [Logs](https://github.com/beego/beedoc/blob/master/en-US/module/logs.md)
- [Config](https://github.com/beego/beedoc/blob/master/en-US/module/config.md)
- [Cache](https://github.com/beego/beedoc/blob/master/en-US/module/cache.md)
- [Context](https://github.com/beego/beedoc/blob/master/en-US/module/context.md)
- [Admin](https://github.com/beego/beedoc/blob/master/en-US/module/admin.md)
- [HTTP Client](https://github.com/beego/beedoc/blob/master/en-US/module/httplib.md)
- [Task](https://github.com/beego/beedoc/blob/master/en-US/module/task.md)
- [Internationalization](https://github.com/beego/beedoc/blob/master/en-US/module/i18n.md)

## Relationship with Beego

Meego is an independent fork of Beego, not an official Beego release.

The project is based on Beego v2.3.10 and includes modifications and extensions developed specifically for Kumo's applications.

Original Beego components and their associated copyrights remain attributed to their respective authors and contributors.

## License and Copyright

Meego is distributed under the Apache License, Version 2.0.

This project contains code derived from [Beego](https://github.com/beego/beego), originally developed by the Beego contributors.

Copyright and license notices from the original project are retained where applicable.

Kumo-specific modifications and extensions are maintained by Kumo.

For the full license text, see [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## Acknowledgements

Thanks to the Beego authors and contributors for their work on the original project.
