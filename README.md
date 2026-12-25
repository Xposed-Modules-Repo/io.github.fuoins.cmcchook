# cmcc-hook

中国移动 App（包名 `com.greenpoint.android.mc10086.activity`）的 Xposed/LSPosed 模块，用于自动完成签到、福利中心与权益任务，并提供优惠券核销验证码自动读取、多账号隔离和请求抓包诊断等辅助功能。

- **模块包名**：`io.github.fuoins.cmcchook`
- **适配版本**：中国移动 App 最新版（12.5.9）
- **源码仓库**：https://github.com/fuoins/cmcc-hook
- **支持/反馈**：https://github.com/fuoins/cmcc-hook

## 主要功能

- 一键签到、福利任务、权益任务、周三/周六等周期性活动
- 优惠券核销短信验证码自动读取（含系统电话进程框架层通道）
- 多账号按 UID 隔离，任务状态与凭证互不干扰
- 请求抓包与诊断日志，便于排查任务执行情况
- 脚本凭证提取（供外部签到脚本使用）

## 下载

| 内容 | 地址 |
| :--- | :--- |
| 模块 APK（公开版，最新） | [Releases](https://github.com/fuoins/cmcc-hook/releases/latest) |
| Zygisk 伴随模块（v1.6 zip，要刷入） | [Releases](https://github.com/fuoins/cmcc-hook/releases/latest) |

## 安装与启用

1. 在 LSPosed 中启用本模块，作用域至少勾选「中国移动」。
2. 刷入 Zygisk 伴随模块：从 Releases 下载 `cmcc-zygisk-companion-v1.6.zip`，Magisk / KernelSU → 模块 → 从本地安装，刷完重启手机 —— APK 和这个 zip 两个都要装。
3. 若需短信验证码自动读取，另需勾选「电话服务」`com.android.phone` 及小米的 `com.xiaomi.phone`（系统应用，需先在 LSPosed 打开「显示系统应用」），并重启手机；同时在系统设置里关闭「验证码安全保护」、给中国移动放行「通知类短信」。
4. 升级后建议强停中国移动或重启一次，并在日志头确认版本号是新的。

## 免责声明

本项目仅供个人学习与研究使用。自动化签到/任务可能违反中国移动 App 的用户协议，存在触发风控、影响账号或奖励的风险。请仅用于本人账号，风险自负；作者不对任何后果负责。
