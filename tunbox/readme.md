## sing-box tun 文档

### 目录结构

手动将文件上传到路由器对应目录

```
/etc/
  ├── init.d/
  │   └── tunbox *          # tunbox.init
  └── tunbox/
      ├── providers.json    # 订阅数据
      ├── sub *             # 订阅生成核心程序
      └── template.json     # 配置文件模板
```

> [!TIP]
> 1. 带 * 的文件须要可执行权限，依赖 `jq` 。
> 2. template.json 为生成配置文件的模板，采用 [Toperlock/sing-box-subscribe](https://github.com/Toperlock/sing-box-subscribe) 规范。
> 3. sub 文件来自 [rainbend/sing-box-subscribe-cli](https://github.com/rainbend/sing-box-subscribe-cli) 项目。仓库内为 arm64 版本，其它平台自行下载二进制文件替换。

---

### 日常使用

按格式将订阅地址写入 `/etc/tunbox/providers.json` 后，即可通过命令行或系统启动项页面进行操作

启用 tunbox 服务
```shell
/etc/init.d/tunbox enable
```
使用以下命令立即启动 tunbox
```shell
/etc/init.d/tunbox start
```
使用以下命令使 tunbox 重新启动
```shell
/etc/init.d/tunbox restart
```
使用以下命令停止运行 tunbox
```shell
/etc/init.d/tunbox stop
```
禁用 tunbox 服务
```shell
/etc/init.d/tunbox disable
```

### 定时重启/更新订阅

使用系统定时任务功能实现
```shell
13 0 * * * /etc/init.d/tunbox restart
```
