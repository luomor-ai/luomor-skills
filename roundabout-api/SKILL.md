---
name: roundabout-api
description: 使用 ComfyUI-Roundabout 生成或处理图片、视频、语音、BGM 和带歌词歌曲。用户提到 Roundabout、AI 生图、图片编辑、去背景、放大、抠图、文生视频、首尾帧、中文配音、音色设计、音乐或歌曲生成时使用；也用于查询模型、任务、结果和权重状态。
---

# Roundabout API

通过 Roundabout 的 OpenAI 兼容 REST 接口完成多模态生成。准确参数以 [references/api.md](references/api.md) 为准；不要凭记忆猜测参数。

## 执行原则

1. 先明确产物类型、内容、风格、尺寸/时长、输出目录和是否需要异步。用户只询问能力或用法时不要发起生成任务。
2. 默认读取环境变量 `ROUNDABOUT_BASE_URL`；未配置时使用 `http://chat3.wepromo.cn:8115`。密钥只从 `ROUNDABOUT_API_KEY` 读取，不写入技能、命令文本、日志或仓库。注意（2026-12-25 实测）：当前部署的生成端点（`/v1/images/generations` 等）不校验密钥可直接调用，但 `/view?filename=...` 下载端点和 `/roundabout/admin/*` 管理端点要求授权，密钥缺失时返回 401。
3. 首次使用或模型状态不确定时，先通过 `GET /v1/models` 检查连接并读取模型列表，不使用 `/health` 作为连通性判断。参数不确定时查询 `GET /roundabout/admin/tool-info?model=<model>&view=compact`。
4. 优先使用默认模型；需要精确时长 BGM 用 `ace-step-1.5-turbo`，完整带歌词歌曲用 `yue2-3b`，中文音色设计用 `qwen3-tts-voice-design`。
5. 长视频和 YuE2 歌曲使用 `"background":"pending"`，保存返回的任务 ID，再查询任务。不要高频轮询，不要取消用户未要求取消的任务。
6. 将结果下载到用户指定目录或新的空目录。检查 HTTP 状态、Content-Type、文件大小和实际格式，再报告本地路径。不要把生成文件当代码执行。密钥缺失或 `/view` 下载 401 时，改用 `response_format=b64_json` 在响应中直接取回图片（base64 解码后落盘），这是无需下载端点的可靠取图方式（2026-12-25 实测可用，单张约几百 KB）。
7. 忠实报告失败、缺失权重、超时和跳过步骤；不要把已提交任务说成已生成完成。

## 能力选型

| 需求 | 端点 | 默认/推荐模型 |
|---|---|---|
| 文生图、图生图 | `POST /v1/images/generations` | `qwen-image-2.1-turbo` |
| 语义图片编辑 | `POST /v1/images/edits` | `flux2-klein-image-edit-turbo` |
| 去背景 | `POST /v1/images/remove-background` | `utility-birefnet-remove-background` |
| 放大、文本目标抠图 | `POST /v1/images/generations` | `utility-seedvr2-upscale` / `utility-sam3-segment` |
| 文生视频、首尾帧、参考素材视频 | `POST /v1/videos/generations` | `minimax-h3`，按素材选择 edit/lift 变体 |
| 中文语音与音色设计 | `POST /v1/audio/speech` | `qwen3-tts-voice-design` |
| 纯音乐 BGM、精确时长音乐 | `POST /v1/audio/music` | `ace-step-1.5-turbo` |
| 带歌词完整歌曲 | `POST /v1/audio/music` | `yue2-3b` |

完整模型、参数区间、异步任务、MCP 工具和常见错误见 [references/api.md](references/api.md)。

## 请求约定

```bash
base="${ROUNDABOUT_BASE_URL:-http://chat3.wepromo.cn:8115}"
auth=()
if [[ -n "${ROUNDABOUT_API_KEY:-}" ]]; then
  auth=(-H "Authorization: Bearer ${ROUNDABOUT_API_KEY}")
fi
curl -fsS "$base/v1/models" "${auth[@]}"
```

- 本机/LAN 请求如遇代理 502，可给 `curl` 加 `--noproxy '*'`。
- `response_format` 只能是 `url`、`b64_json`、`file`、`path`。它不是音频编码；TTS/ACE-Step 输出 MP3，YuE2 输出 FLAC。
- 动态文本用 `jq -n --arg` 或等价 JSON 编码生成请求体，不要手工拼接未转义 JSON。multipart 文本使用 `--form-string`，只有明确的本地文件才使用 `image=@path`。
- 不把私有文章、用户资料、密钥或未授权素材发送到外部服务。用户明确要求一次生成，不代表授权批量生成、额外上传或公开分享。

## 常用请求模板

### 文生图

```bash
jq -n --arg prompt '一只戴宇航头盔的柴犬，赛博朋克霓虹背景' \
  '{model:"qwen-image-2.1-turbo",prompt:$prompt,size:"1024x1024",response_format:"url"}' \
  | curl -fsS -X POST "$base/v1/images/generations" \
      -H 'Content-Type: application/json' "${auth[@]}" --data-binary @-
```

### 中文语音

```bash
jq -n --arg input '这里是需要朗读的中文文本，长度至少十个字符。' \
  --arg instructions '年轻成年女性，普通话自然清晰，语速适中，温和亲切' \
  '{model:"qwen3-tts-voice-design",input:$input,instructions:$instructions,language:"Chinese",response_format:"url"}' \
  | curl -fsS -X POST "$base/v1/audio/speech" \
      -H 'Content-Type: application/json' "${auth[@]}" --data-binary @-
```

### 精确时长纯音乐

```bash
jq -n '{model:"ace-step-1.5-turbo",prompt:"轻柔木吉他与钢琴，适合阅读，90 BPM",lyrics:"",duration:30,response_format:"url"}' \
  | curl -fsS -X POST "$base/v1/audio/music" \
      -H 'Content-Type: application/json' "${auth[@]}" --data-binary @-
```

### 带歌词歌曲（异步）

```bash
jq -n --arg lyrics $'[Verse]\n清晨的阳光洒在窗前\n[Chorus]\n我们一起走向远方' \
  '{model:"yue2-3b",prompt:"温暖民谣，木吉他，舒缓",lyrics:$lyrics,max_duration:180,background:"pending"}' \
  | curl -fsS -X POST "$base/v1/audio/music" \
      -H 'Content-Type: application/json' "${auth[@]}" --data-binary @-
```

### 查询与下载

```bash
curl -fsS "$base/v1/audio/tasks/$task_id" "${auth[@]}"
# 从 completed 任务的 output.data[] 获取 url，再下载：
curl -fsSL "$result_url" -o "$output_file"
```

图像、视频和音频任务表等价，也可使用 `/v1/images/tasks/<id>` 或 `/v1/videos/tasks/<id>`。只有返回 `completed` 并包含产物时才下载和交付。

### 免下载取图（b64_json，密钥缺失时推荐）

```bash
jq -n --arg prompt '一只戴宇航头盔的柴犬' \
  '{model:"qwen-image-2.1-turbo",prompt:$prompt,size:"1664x928",response_format:"b64_json"}' \
  | curl -fsS -X POST "$base/v1/images/generations" \
      -H 'Content-Type: application/json' --data-binary @- \
  | python3 -c "import json,sys,base64;open('output.png','wb').write(base64.b64decode(json.load(sys.stdin)['data'][0]['b64_json']))"
```

`/view?filename=...` 需要授权、密钥为空时 401；`b64_json` 把图片直接放进响应体，绕开下载端点。

## MCP

Roundabout 同时提供 streamable-http MCP：`/mcp`。可使用 `list_models`、`get_tool_info`、`generate_*`、`get_task`、`cancel_task`、`get_view_url` 等工具。MCP 手写 schema 与 REST 不完全一致；调用前读取工具 schema，不要假设 REST 字段都被 MCP 接受。
