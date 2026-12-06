# 影律 KAGEOTO 直传

AstroBox V2 插件，面向小米手环 11 标准版（固件 `4.100.179`）。插件内置影律快应用 RPK、配套 Canopus 原生模块、影律专用 QAIC 网桥和 CanopusConnect 歌曲直传。

- 插件版本：`1.0.12`
- API Level：4（WASI 3）
- 内置：影律 RPK `2.0.49`、Canopus 模块 `0.1.15`
- 影律包身份：`app.kageoto.watch.mi`（不复用方圆表 `app.kageoto.watch`）

## 1.0.12 更新

- 修复手环 11 生成购买二维码时的请求体错误和付款状态轮询。
- 为 QQ 音乐与网易云音乐的 POST 请求按实际字节数标明长度。
- 已安装影律 2.0.49 的用户只需更新并启用 AstroBox 插件。

## 安装前准备

1. 手环上安装并启用 **Canopus 模块管理器**。
2. 安装并启用和固件匹配的 **蓝牙音频扩展模块（BluetoothAudio）**。

## 安装步骤

1. 在 AstroBox 插件页本地导入 ABP 或在插件市场安装本插件并启用。
2. 插件页点「安装影律到手环」，等安装队列里的快应用任务完成。
3. 点「保存配套 Canopus 模块」，把 `.canopus` 文件保存到手机。
4. AstroBox 安装队列点右上角「+」，选择该文件加入队列并安装。
5. 手环 Canopus 管理器「模块」页启用影律模块，重启手环并切回管理器激活表盘点「Run」。
6. 打开手环上的影律，允许互联和 CanopusConnect 权限，回插件页刷新手环连接。

插件不能把 Canopus 模块提交到安装队列，模块只能由用户在队列中选择文件安装。

## 仓库结构

- `index.txt`：AstroBox 插件市场的作者仓库索引，`dist` 指向构建产物目录。
- `dist/manifest.json`：插件清单。
- `dist/kageoto_band11_connect.wasm`：插件入口组件（内含 RPK 与原生模块）。
- `dist/icon.png`：插件图标。

## 权限

`canopusconnect.send`、`canopusconnect.listen`、`device`、`queue`、`interconnect`、`register_interconnect_recv`。
