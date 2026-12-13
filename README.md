# HiBoss Releases

[HiBoss](https://github.com/CplusHua/HiBoss) 的二进制发布仓库，供 Homebrew Tap [cplushua/hiboss](https://github.com/CplusHua/homebrew-hiboss) 下载使用。本仓库不包含源代码。

## 发布内容

HiBoss 的发布分为两个相互独立的组件，各自对应一个 Homebrew formula：

| Release 标签 | 内容 | Formula |
| --- | --- | --- |
| `v<版本号>` | `hiboss` 主程序（macOS universal） | `hiboss` |
| `voice-<内容标识>` | 语音组件：sherpa-onnx 运行库、Kokoro 语音合成模型、SenseVoice 语音识别模型 | `hiboss-voice` |

语音组件的标签由其全部文件内容的 SHA-256 摘要生成。只有当运行库或模型发生变化时才会发布新的语音组件；主程序更新时，`brew upgrade` 仅下载主程序，不会重复下载模型。

## 安装

```sh
brew install cplushua/hiboss/hiboss-voice cplushua/hiboss/hiboss
```

## 许可证

各第三方组件的许可证随语音组件分发，位于其 `licenses/` 目录；详见 HiBoss 的 THIRD_PARTY_NOTICES。
