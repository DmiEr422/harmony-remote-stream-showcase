# HRS 远控用到了哪些开源项目？

[返回项目介绍](README.md)

HRS 在月光薇薇的鸿蒙客户端上开发了连接首页、画面偏好和 USB 操作界面。Windows 端由 HRS 控制台协调串流、临时扩展屏与退出恢复。下面按画面从电脑到平板的路径列出主要组件。

## 从 Windows 送出画面

| 项目 | 在 HRS 中的作用 |
| --- | --- |
| [Sunshine](https://github.com/LizardByte/Sunshine) · 2026.914.233613 | 独立运行的串流主机，负责捕获、编码和发送桌面，并接收远端输入。 |
| [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver) · 26.12.3.103 | USB 扩展模式使用的 Windows 虚拟显示驱动。镜像现有主屏无需新增显示器。 |

## 在鸿蒙平板上接收和控制

| 项目 | 在客户端中的作用 |
| --- | --- |
| [月光薇薇 · moonlight-harmony](https://github.com/AlkaidLab/moonlight-harmony/tree/836c3d8a667befbdfabce96b2dab241bf3a2cc68) | 鸿蒙客户端的开发基础，提供配对、串流界面、原生解码和输入适配。感谢 AlkaidLab 和 [Moonlight](https://github.com/moonlight-stream) 社区。 |
| [moonlight-common-c](https://github.com/qiin2333/moonlight-common-c) | 使用鸿蒙上游选用的分支，处理串流协议、媒体接收与输入。 |
| [ENet](https://github.com/cgutman/enet) · [nanors](https://github.com/sleepybishop/nanors) | 分别提供基于 UDP 的可靠通信和 Reed–Solomon 纠错。 |
| [OpenSSL](https://github.com/openssl/openssl) · [ohos-openssl](https://github.com/ohos-rs/ohos-openssl) | 客户端原生加密库及其鸿蒙构建。 |
| [Opus](https://opus-codec.org/) · [Moonlight Audio Haptics](https://github.com/AlkaidLab/moonlight-audio-haptics) | 音频解码与音频触感处理。触感 SDK 的依赖还包括 libfvad / WebRTC VAD。 |

## HRS 传输层

下表覆盖 hrs-direct 0.2.10 在 Cargo.toml 中声明的直接依赖，含平台专用项。不同线路按需使用相应模块。

| 用途 | Rust 库 |
| --- | --- |
| 端点、连接与中转 | [iroh](https://crates.io/crates/iroh)、[iroh-relay](https://crates.io/crates/iroh-relay)、[noq-proto](https://crates.io/crates/noq-proto) |
| 异步任务、网络与缓冲 | [tokio](https://crates.io/crates/tokio)、[socket2](https://crates.io/crates/socket2)、[bytes](https://crates.io/crates/bytes) |
| TLS 与信任根 | [rustls](https://crates.io/crates/rustls)、[tokio-rustls](https://crates.io/crates/tokio-rustls)、[webpki-roots](https://crates.io/crates/webpki-roots) |
| 密码运算、随机数与内存清零 | [ring](https://crates.io/crates/ring)、[getrandom](https://crates.io/crates/getrandom)、[zeroize](https://crates.io/crates/zeroize) |
| 系统接口 | [windows-sys](https://crates.io/crates/windows-sys)、[libc](https://crates.io/crates/libc) |

上游资料提到的 EasyTier 未作为本次平板构建的直连运行库。HDC 是 USB 调试工具，AVCodec 和 XComponent 是鸿蒙系统接口，NVENC 是主机硬件编码能力。

## 版本与许可

依据 2026-12-24 的主机 1.4.4 和平板 1.0.0.857 工程、原生构建清单、子模块与上游声明整理。月光薇薇采用 [GPLv3](https://github.com/AlkaidLab/moonlight-harmony/blob/836c3d8a667befbdfabce96b2dab241bf3a2cc68/LICENSE)。各组件保留原作者的版权及许可。本页用于说明技术来源，不包含完整的传递依赖清单或软件发行所需的全部许可材料。
