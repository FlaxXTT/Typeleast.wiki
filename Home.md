<p align="center">
  <img src="https://raw.githubusercontent.com/FlaxXTT/Typeleast/main/docs/media/icon-256.png" alt="TypeLeast" width="88">
</p>

# TypeLeast 使用与开发指南

**按一下，说话。再按一下，文字写到光标处。**

TypeLeast 是 Mac 和 Windows 上的语音输入工具。语音在本机识别；需要整理或翻译时，文字交给你选择的模型处理。

[下载最新版](https://github.com/FlaxXTT/Typeleast/releases/latest) · [项目网站](https://typeleast.promptking.workers.dev) · [B 站讲解](https://www.bilibili.com/video/BV1eQnH6zESN/) · [GitHub 仓库](https://github.com/FlaxXTT/Typeleast)

## 第一次使用

1. 下载适合系统的安装包。Mac 支持 Apple 芯片、macOS 13 及以上；Windows 支持 64 位 Windows 10 1809 及以上或 Windows 11。Intel Mac 停留在 v1.17.1。
2. 打开应用，按引导允许麦克风；Mac 还需允许辅助功能。
3. 在模型设置中选择并下载语音识别模型。新安装不预选、不自动下载。升级保留现有可用模型。
4. 如需整理或翻译，配置 OpenAI 兼容服务，点击「测试连接」。服务商用量由你的账户承担；也可配置兼容的本机服务。
5. 把光标放进输入框，按听写键说话，再按一次结束。

| 操作 | Mac 默认值 | Windows 默认值 |
|---|---|---|
| 开始／结束听写 | Fn（🌐）或 ⌥Space | 右 Alt |
| 取消当前录音 | Esc | Esc |
| 粘贴上一条 | ⌃⌘V | Ctrl + Shift + Alt + V |
| 翻译 | ⇧⌥Space | 在设置中选择按键 |

快捷键可在设置中调整。Mac 使用 Fn 时，在系统键盘设置中将「按下 🌐 键时」设为「无操作」。

## 选择怎样表达

| 功能 | 用途 |
|---|---|
| 自然整理 | 处理明确改口、口头禅、重复、标点与数字，保留原意和中英文术语。 |
| 精简整理 | 压缩口语，保留意图、条件和关键事实，提高可读性。 |
| 提示词 Beta | 通过多轮补充核对需求，点击生成后再起草和审查。 |
| 翻译 | 正常流程先在原语言中整理并校验，再调用模型翻译；失败时按既有回退规则处理。 |
| 词典 | 保存术语写法和明确纠错；自动加入的词也可编辑或删除。 |
| 扩展 | 安装词库或风格数据插件，为特定领域提供写法提示。 |
| 历史与活动 | 查看、搜索和重试支持的历史条目，查看本机使用统计。 |

录音条显示当前整理档位。侧栏可切换档位；语言变体与界面语言分别设置。中文繁体转换只在明确为中文或粤语的适用结果中执行。

## 语音模型：先看资源需求

安装包**不包含模型权重**，普通应用更新不会自动下载或切换大模型。

| 主列表选项 | 特点 | 模型下载 |
|---|---|---|
| Qwen3-ASR-0.6B INT8 | 多语种 · 中英混说 · 较小体积 | 约 0.99 GB |
| Qwen3-ASR-1.7B FP16 | 多语种 · 中英混说 · 较大容量 | 约 4.73 GB |

1.7B 包的前端为 FP32，编码器和解码器为 FP16。Mac 实测加载峰值约 **12.5 GiB**，比 0.6B 更慢、内存占用更多。更大模型或更高精度不保证每条语音更准确。

SenseVoice、FireRed 和 Fun-ASR 位于默认收起的「其他模型」区域。可登记已有兼容文件或导入支持的本地 ONNX；移除登记不删除原权重。只导入可信来源的文件。独立加载进程不是操作系统安全沙箱。

[模型来源、精度、兼容范围和实测结果](https://github.com/FlaxXTT/Typeleast/blob/main/docs/%E8%AF%AD%E9%9F%B3%E6%A8%A1%E5%9E%8B%E4%B8%8E%E7%B2%BE%E5%BA%A6.md)

## 数据会去哪里

- **语音识别**在本机运行。使用内置识别流程时，不把音频发给整理服务。
- **整理与翻译**会把识别文字发送到你选择的服务。相关词典条目也可随请求发送；开启光标上下文选项后，还会带上允许读取的输入框上下文和窗口信息。
- **风格插件**的说明随适用的整理请求发送；它不会额外调用模型，但会增加一些 token。
- **密钥**由系统凭据存储管理。程序会尝试遮盖请求中的疑似密钥和密码；自动脱敏不能替代你对敏感内容的判断。
- **历史和保留录音**加密存放在本机。保留录音用于短时重试，约 5 分钟后清理。粘贴会使用系统剪贴板，第三方剪贴板工具可能记录文字。
- **更新、模型下载、插件市场**需要联网。市场只在打开或手动刷新时读取目录；按下载源设置，可能使用公共镜像。

## 开发插件

现有扩展是单个 JSON 数据文件，支持**词库**与**风格**，不运行插件代码。词库仅提供与本次话语相关的术语；风格仅在适用档位中增加写法说明。关闭或移除扩展后，核心听写和整理仍可使用。

开发者按规范准备 `.typeleast-plugin` 文件，声明内容来源与许可证，生成目录后提交 PR。维护者审核并合并、网站部署完成后，插件才进入市场。

[插件规范](https://github.com/FlaxXTT/Typeleast/blob/main/docs/%E6%8F%92%E4%BB%B6%E8%A7%84%E8%8C%83.md) · [提交与审核流程](https://github.com/FlaxXTT/Typeleast/blob/main/market/README.md) · [官网扩展页](https://typeleast.promptking.workers.dev/extensions)

## 文档导航

| 我想了解 | 从这里开始 |
|---|---|
| 安装、权限和常见问题 | [README](https://github.com/FlaxXTT/Typeleast/blob/main/README.md) |
| 每版改了什么 | [CHANGELOG](https://github.com/FlaxXTT/Typeleast/blob/main/CHANGELOG.md) |
| 模块边界、本机接口和构建 | [架构与交接](https://github.com/FlaxXTT/Typeleast/blob/main/docs/%E6%9E%B6%E6%9E%84%E4%B8%8E%E4%BA%A4%E6%8E%A5.md) |
| 跨语言重写与接口验收 | [开发者验收测试](https://github.com/FlaxXTT/Typeleast/blob/main/tests/conformance/README.md) |
| 麦克风、快捷键、粘贴等真机检查 | [人工验收清单](https://github.com/FlaxXTT/Typeleast/blob/main/tests/conformance/manual-checklist.md) |
| 发行包签名与限制 | [代码签名政策](https://github.com/FlaxXTT/Typeleast/blob/main/docs/CODE_SIGNING_POLICY.md) |

## 遇到问题

先记录应用版本、系统版本、使用的识别模型和完整错误提示，再通过 [GitHub Issues](https://github.com/FlaxXTT/Typeleast/issues) 提交。不要上传 API Key、私人听写、录音或未脱敏日志。

[最新发行版](https://github.com/FlaxXTT/Typeleast/releases/latest)提供当前下载入口。较早的演示画面可能与现行界面不同；行为边界以当前版本和对应文档为准。
