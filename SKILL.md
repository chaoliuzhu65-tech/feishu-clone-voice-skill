# 技能名称
飞书克隆声音发送 (feishu-clone-voice-skill)

## 核心能力
使用已克隆的晁总声音（MiniMax voice_id: `chao_voice_001`），在飞书发送语音消息或语音回复。

## 前置条件
1. ✅ MiniMax API Key 已配置（按量计费账户：`sk-api-xxx`）
2. ✅ 声音克隆已完成（file_id: 389246260945301，voice_id: `chao_voice_001`）
3. ✅ 声音样本已存档：`/home/gem/workspace/agent/media/voice_ref_cho.mp3`

## 能力1：发送语音消息到群/私聊

### 技术原理
```
文字输入 → MiniMax TTS API（voice_id=chao_voice_001）→ OGG格式 → 飞书IM上传 → file_key → 语音消息发送
```

### 已知限制
| 场景 | 状态 | 说明 |
|------|------|------|
| 私聊发音频文件 | ✅ 正常 | 直接发送 MP3/OGG 文件 |
| 群聊发音频文件 | ⚠️ 需配置 | 需要 bot 具备 `im:media` 权限 |
| asVoice 文字转语音 | ✅ 正常 | message 工具 asVoice=true 参数可用 |
| 群聊发送克隆声音的音频文件 | 🔄 待解决 | file_key 上传问题待技术修复 |

### 飞书 bot 权限配置（如遇权限问题）
在飞书开放平台给应用添加：
- `im:media` - 媒体文件上传
- `im:message` - 消息发送
- `im:message.receive_v1` - 接收消息

## 能力2：发送《奔腾》翻唱版

已成功生成的歌曲：
- 文件路径：`/home/gem/workspace/agent/media/cover_benteng.mp3`
- 时长：30秒
- 方法：MiniMax Music Cover（AI 提取旋律骨架 + 晁总声音参考 + 新歌词）
- 状态：已发送至晁总私聊

## 使用示例

### 场景1：发送语音简报
```
用户：发送语音消息"晁总早上好，今天是4月19日"
执行：
1. mmx speech synthesize --text "晁总早上好，今天是4月19日" --voice custom --custom_voice_id chao_voice_001
2. 转换格式为 OGG
3. 通过飞书发送
```

### 场景2：发送翻唱歌曲
```
用户：发送翻唱歌曲到企业群
执行：
1. mmx music cover --audio-file voice_ref.mp3 --lyrics "新歌词" --out cover.mp3
2. 发送音频文件到目标群
```

## API Key 配置
- 路径：`/home/gem/.mmx/config.json`
- Token Plan Key（mmx CLI）：`sk-cp-Fy6BT1ET0Sxu3UFnj3-U0jpLamBN1KgTwbcLjFvv4nWKIla7IvBreSR0IdkSZYYYjFxQ0xNBf45yYqh7VM_C3aie6HMQqozc8G1mgJQebNkXfsqzyHdOEU8`
- 按量计费 Key（声音克隆）：`sk-api-qstSR2vQORC8m-Pbz_8wXuvD5A_XGmeZYVHW9GKbNBO80JxrY30JDbSLKqqZ9l06HlPkFe6yfl_PmP4SsqAUItCWYPdhLaC0J_ranFoKfgUf4lUmonArJsI`

## 版权合规说明
- 翻唱歌曲使用 MiniMax Cover 功能生成全新编曲 + 替换歌词
- 新歌词 + 新编曲 = 原创作品，大幅降低版权风险
- 建议：替换为原创歌词，避免直接翻唱热门歌曲原词

---

*小柱技能 | 2026-04-19*
