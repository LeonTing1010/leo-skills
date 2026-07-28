---
name: jimeng-generator
description: "Generate images using 即梦AI (Jimeng / Dreamina) via the official `dreamina` CLI. Use when user wants to generate images, create AI artwork, or produce photos from text descriptions. Prerequisites: `dreamina` CLI installed and logged in (`dreamina login`)."
---

# 即梦图片生成器

通过即梦官方 CLI **`dreamina`** 调用即梦AI 生成图片。（不要用 opencli——即梦有自己的官方 CLI。）

## 快速开始

```bash
# 1. 确认登录态与额度（生成消耗 credit）
dreamina user_credit

# 2. 文生图（异步任务，--poll 秒数内轮询等结果）
dreamina text2image --prompt="a cat portrait" --ratio=1:1 --resolution_type=2k --poll=150
```

返回 JSON 里 `result_json.images[].image_url` 即生成图 URL，`curl -sL -o out.png "<url>"` 下载。

## text2image 参数

| flag | 说明 |
|---|---|
| `--prompt` | 生成提示词（中英文均可；具体、含构图/配色/主体更稳） |
| `--ratio` | `21:9` `16:9` `3:2` `4:3` `1:1` `3:4` `2:3` `9:16` |
| `--model_version` | `3.0` `3.1` `4.0` `4.1` `4.5` `4.6` `5.0`（省略=默认；5.0 最新） |
| `--resolution_type` | `3.0/3.1`→`1k`/`2k`；`4.x`/`5.0`→`2k`/`4k`（省略=模型默认） |
| `--poll` | 提交后轮询 N 秒（0=只提交不等，用 `query_result` 取） |

比例速查：微信公众号封面≈`21:9`；小红书/竖版海报`3:4` 或 `9:16`；方图`1:1`。

## 常见用法

```bash
# 中文 prompt
dreamina text2image --prompt="一个穿着汉服的古典美女，写实风格" --ratio=3:4 --poll=150

# 宽幅 banner（封面）
dreamina text2image --prompt="极简科技感插画，几何、留白、无文字" --ratio=21:9 --model_version=5.0 --resolution_type=2k --poll=150

# 只提交、稍后取结果
dreamina text2image --prompt="cyberpunk city, neon" --ratio=16:9 --poll=0
dreamina query_result --submit_id=<id>

# 历史任务
dreamina list_task
```

## 其他生成器（同一 CLI）

`image2image` 图生图 · `image_upscale` 放大 · `text2video` / `image2video` / `multiframe2video` / `frames2video` / `multimodal2video` 视频。用 `dreamina <subcommand> -h` 看各自参数。

## 前提条件

1. 安装官方 CLI `dreamina`（已在 `~/.local/bin/dreamina`）。
2. 登录：`dreamina login`（agent/远程场景用 `dreamina login --headless`）。
3. 验证：`dreamina user_credit` 能返回额度即就绪。
