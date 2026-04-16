---
name: openclaw-tts
description: 文字转语音（TTS），将文本生成语音文件并发送为飞书音频消息。触发条件：用户说"读出来"、"转语音"、"语音回复"、"发语音"。
---

# openclaw-tts

使用 edge-tts 将文字转为语音，以飞书音频卡片形式发送。

## 依赖

- Python 包：`edge-tts`（已安装在系统中）
- 无需 API key

## 核心流程

### 1. 生成语音文件

```python
import asyncio, edge_tts

async def generate(text, voice="zh-CN-XiaoxiaoNeural", output="/vol1/@apphome/trim.openclaw/data/workspace/tts.mp3"):
    await edge_tts.Communicate(text, voice).save(output)

asyncio.run(generate("要读的文本"))
```

### 2. 发送到飞书

生成的文件放在 workspace 目录（`/vol1/@apphome/trim.openclaw/data/workspace/`），用 `MEDIA:./tts.mp3` 发送。

**关键：** 文件必须放在 workspace 目录下，不能放在 media/outbound 目录，否则 `mediaLocalRoots` 未配置会导致路径解析失败。

### 3. 发送格式

在回复中包含：
```
MEDIA:./tts.mp3
```

后面跟上文字说明，如"这是语音"。

## 常用中文语音

| 名称 | 特点 |
|------|------|
| zh-CN-XiaoxiaoNeural | 女声，温柔（推荐默认） |
| zh-CN-YunxiNeural | 男声，自然 |
| zh-CN-ZhiyuNeural | 女声，活泼 |

## 示例

用户说"读出来：今天天气不错"

```python
import asyncio, edge_tts
async def tts():
    await edge_tts.Communicate("今天天气不错", "zh-CN-XiaoxiaoNeural").save("/vol1/@apphome/trim.openclaw/data/workspace/tts.mp3")
asyncio.run(tts())
```

回复：
```
MEDIA:./tts.mp3
今天天气不错
```

## 注意

- 文件名统一用 `tts.mp3`，方便复用
- 回复内容较长时，先确认用户要不要转语音
- edge-tts 生成的 mp3 文件，飞书可以正常播放
- 飞书显示为绿色音频卡片（非原生语音条，但可点击播放）
