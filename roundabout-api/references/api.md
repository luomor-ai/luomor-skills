# ComfyUI-Roundabout API 参考

来源：`Roundabout-API接口说明.md`，基于 v1.50.0（2026-12-15）实测文档整理。服务端升级后先以 `/openapi.json`、`/roundabout/admin/tool-info` 和实际 MCP schema 为准。

## 通用规则

- 鉴权支持 `Authorization: Bearer <key>`、`api-key` 或 `x-api-key`。是否必须鉴权由服务端配置决定。
- 公开路径：`/health`、`/healthz`、`/docs`、`/openapi.json`、`/redoc`、`/static*`。
- 2026-12-25 对默认部署（chat3.wepromo.cn:8115）的实测：生成端点（`/v1/images/generations`、`/v1/models`）无需密钥可用；`/view?filename=...` 下载端点与 `/roundabout/admin/*`（含 `tool-info`）在无密钥时返回 `{"error":"unauthorized"}`（401）。密钥缺失时用 `response_format=b64_json` 取图。
- `response_format`：`url`（默认）、`b64_json`、`file`、`path`。
- `seed` 不传或 `-1` 为随机；`0` 和正整数可固定（音乐模型按其引擎语义处理）。
- `workflow_overrides` 可注入节点字段，例如 `{"3.inputs.cfg":4.5}`。仅在有明确需求时使用。
- `filename_prefix` 控制落盘前缀，可含子目录。

### 异步任务

在请求中加入 `"background":"pending"` 或 `"async":true`：

```json
{"id":"<task_id>","object":"image_generation.task","status":"pending","created_at":1700000000}
```

- 查询：`GET /v1/{images|videos|audio}/tasks/{id}`。
- 取消：`DELETE /v1/{images|videos|audio}/tasks/{id}`，只取消明确需要取消的任务。
- 状态：`queued→pending`、`processing→in_progress`、`succeeded→completed`、`failed→failed`、`cancelled→cancelled`。
- 完成任务的 `output.data[]` 包含产物；图像/视频可能包含实际 `size`。失败任务包含 `error.message` 和 `error.code`。
- 任务记录保留约 6 小时，服务重启后清空；文件可能受 `OUTPUT_TTL` 限制而过期。

## 模型清单

| 模型 | 类型 | 用途与限制 |
|---|---|---|
| `qwen-image-2.1-turbo` | image | 默认 8 步快速文生图/图生图；steps/cfg/sampler/scheduler 在 turbo 档无效 |
| `qwen-image-2.1` | image | 25 步文生图，支持 1–6 张参考图 |
| `flux2-klein-image-edit-turbo` | image | 语义图片编辑，最多 4 张参考图，必须传图；不擅长生成文字 |
| `utility-birefnet-remove-background` | image | 去背景，不需要提示词，透明 PNG |
| `utility-seedvr2-upscale` | image | 放大，`multiplier` 1–8，默认 4 |
| `utility-sam3-segment` | image | 文本目标抠图，`prompt` 描述目标 |
| `minimax-h3` | video | 文生视频、首尾帧、参考图 |
| `minimax-h3-edit` | video | 参考视频编辑、动作/运镜迁移、音频复用 |
| `minimax-h3-lift` | video | base 骨架加 SelfLift 精修 |
| `minimax-h3-lift-edit` | video | 参考视频编辑加 SelfLift 精修 |
| `qwen3-tts-voice-design` | audio | 中文/多语言语音与音色设计 |
| `ace-step-1.5-turbo` | music | 快速音乐，`duration` 精确秒数，MP3 |
| `yue2-3b` | music | ABC 规划和完整歌曲，`max_duration` 上限，FLAC，耗时较长 |

`minimax-h3-turbo` 已移除，不要使用。

## 图片生成

`POST /v1/images/generations`

| 字段 | 说明 |
|---|---|
| `prompt` | 文生图必填；promptless 工具模型可省略 |
| `model` | 默认 `qwen-image-2.1-turbo` |
| `n` | 数量，受服务端 `MAX_N` 限制 |
| `size` | `1024x1024`、`auto` 或省略；回执 `size` 是实际输出尺寸 |
| `response_format` | `url` / `b64_json` / `file` / `path` |
| `negative_prompt` | 只有 `cfg>1` 时生效 |
| `seed`、`steps`、`cfg`、`sampler_name`、`scheduler`、`denoise` | 采样精调；turbo 档部分字段无效 |
| `image` | 单张图生图基图，可为 base64、dataURL、URL 或本地路径 |
| `reference_images` | 多图参考，数量上限随模型变化 |
| `mask` | 局部重绘遮罩 |
| `background` / `async` | 异步任务 |

成功响应示例：

```json
{
  "created":1700000000,
  "data":[{"url":"http://host/v1/images/files/xxxx.png","revised_prompt":null}],
  "seed":123456789,
  "task_id":"1700000000-a1b2c3",
  "size":"1376x768"
}
```

注意：当前部署实际返回的 `url` 形如 `http://host/view?filename=xxx.png&subfolder=&type=output`，该端点需要授权（401 见「通用规则」实测）。免授权取图用 `response_format=b64_json`，响应 `data[0].b64_json` 为 base64 图片内容，解码即得 PNG（实测单张约 400 KB–1.3 MB）。

## 图片编辑

`POST /v1/images/edits`，multipart 字段：`image`（可多张）、`mask`、`prompt`、`model`、`n`、`size`、`response_format`、`seed`、`steps`、`cfg`、`denoise`。

```bash
curl -fsS -X POST "$base/v1/images/edits" \
  --form-string 'model=flux2-klein-image-edit-turbo' \
  --form-string 'prompt=把背景换成星空，保留主体不变' \
  --form-string 'response_format=url' \
  -F 'image=@input/source.png'
```

编辑模型必须传图，否则返回 400 `requires an input image`。

## 去背景与工具模型

`POST /v1/images/remove-background`：multipart 传 `image`，可选 `response_format`、`filename_prefix`、`n`。默认模型固定为 `utility-birefnet-remove-background`，输出透明 PNG。

放大或文本抠图可走图片生成端点并选择对应 utility 模型。调用前用 `tool-info` 核对当前参数。

## 视频生成

`POST /v1/videos/generations`

| 字段 | 说明 |
|---|---|
| `prompt` | 必填 |
| `model` | 默认 `minimax-h3` |
| `size` | `<tier>p-<ratio>` 或 `WxH`；尺寸会对齐 32 的倍数 |
| `output_size` | SelfLift `-lift*` 模型的输出尺寸 |
| `duration` / `fps` / `num_frames` | 1–15 秒、帧率、总帧数 |
| `first_frame` / `last_frame` | 首帧和首尾帧输入 |
| `reference_images` / `reference_videos` / `reference_audios` | 最多 6 图 / 3 视频 / 3 音频 |
| `attention` | H3 支持 `sparse` / `dense` |
| `turbo_lora`、`vpack_ratio`、`highres_tiling`、`video_shift` | 高级精调，使用当前 tool-info 默认值 |

`scale` 已下线，不要传入；改用 `size` 或 `output_size`。参考视频或音频可能需要 `-edit` 变体，网关可自动换档。

异步示例：

```bash
jq -n '{model:"minimax-h3",prompt:"a cat walking in rain",size:"576p-16:9",steps:8,duration:5,background:"pending"}' \
  | curl -fsS -X POST "$base/v1/videos/generations" \
      -H 'Content-Type: application/json' --data-binary @-
```

## 语音生成

`POST /v1/audio/speech`

| 字段 | 说明 |
|---|---|
| `input` | 朗读文本，必填，至少 10 个字符；`prompt` 是别名 |
| `instructions` | 年龄、性别、音高、质感、口音、语速、情绪等音色设计描述 |
| `voice_instruction` | `instructions` 同义字段，同传时后者优先 |
| `model` | 默认 `qwen3-tts-voice-design` |
| `voice` | 预设音色；VoiceDesign 档忽略 |
| `language` | `Auto`、`Chinese`、`English`、`Japanese` 等 |
| `seed` | 固定或随机 |
| `temperature`、`top_p`、`top_k`、`repetition_penalty`、`max_new_tokens` | 采样精调，长文本可增大 token 上限 |
| `response_format` | 交付形态，不是编码 |
| `filename_prefix` | 落盘前缀 |

首次调用可能需要下载/加载权重，准备时间较长。TTS 输出 MP3。

## 音乐与歌曲

`POST /v1/audio/music`

| 字段 | 说明 |
|---|---|
| `prompt` | 曲风、氛围、乐器和曲速，必填；`tags` 为别名 |
| `lyrics` | 可带 `[Verse]` / `[Chorus]` / `[Bridge]` / `[Outro]`；留空为纯音乐 |
| `model` | 默认 `ace-step-1.5-turbo`；完整歌曲用 `yue2-3b` |
| `duration` | 仅 ACE-Step，精确目标秒数，1–900 |
| `max_duration` | 仅 YuE2，实际时长上限，1–900 |
| `mode` | 仅 YuE2：`full` / `melody` |
| `language` | 歌词语言，如 `zh` / `en` / `Auto` |
| `bpm` | 仅 ACE-Step，40–240 |
| `steps`、`cfg`、`cfg_scale`、`temperature`、`top_p`、`top_k`、`min_p` 等 | 按模型 tool-info 使用 |
| `seed` | `0` 为引擎随机，正整数固定 |
| `response_format` | 交付形态，不是 `mp3` / `flac` |
| `filename_prefix` | 落盘前缀 |
| `workflow_overrides` | 节点字段覆盖 |
| `background` / `async` | 异步任务 |

ACE-Step 输出 MP3；YuE2 输出 FLAC。YuE2 整曲可能超过 10 分钟，使用异步并保存任务 ID。

## 模型、文件与运维端点

| 端点 | 用途 |
|---|---|
| `GET /v1/models` / `GET /v1/models/{id}` | 模型列表/详情 |
| `GET /v1/{images|videos|audio}/files/{name}` | 下载产物，过期会 404 |
| `GET /health` | 健康检查 |
| `POST /admin/reload` | 重载模型配置和工作流模板，不重载 Python 代码 |
| `GET /roundabout/admin/tool-info` | 自描述参数、范围、枚举和默认值；支持 `?model=` 和 `?view=compact` |
| `GET /roundabout/admin/queue` | 查看队列和任务 |
| `GET /roundabout/admin/queue/workflow/{task_id}` | 找回任务工作流 |
| `GET /roundabout/admin/weights` | 权重体检和缺失提示 |
| `GET /roundabout/admin/state` | 查看配置状态 |
| `GET /roundabout/admin/workflows` | 查看工作流 |

除非用户明确请求，不执行热加载、部署、权重下载或队列取消等管理操作。

## MCP 工具

MCP 端点：`/mcp`，协议为 streamable-http。

- 生成：`generate_image`、`edit_image`、`remove_background`、`process_image`、`generate_speech`、`generate_music`、`generate_video`。
- 查询控制：`get_tool_info`、`list_models`、`get_task`、`cancel_task`、`queue_status`、`get_workflow`、`health`、`check_weights`、`manage_workflows`。
- 运维：`reload`、`get_view_url`、`get_skills`。
- 看板：`view_board`。

典型流程：`list_models` / `get_tool_info` → `generate_*` → `get_task` → `get_view_url`。

MCP 工具参数是手写 schema，与 REST 不自动对齐；未声明字段可能被静默丢弃。目标不存在时可能返回 `{ok:false,error,code,status:404}`，而不是抛异常。

## 错误与排错

统一错误结构：

```json
{"error":{"message":"...","code":"...","param":"..."}}
```

- 400：参数错误、模型不匹配、缺图、朗读文本过短、把编码写入 `response_format`。
- 404：任务不存在、文件过期、归档不存在。
- 422：配置校验失败。
- 500：服务内部错误。

常见问题：

- TTS 文本不足 10 字：补足 `input`，不要把音色描述误当朗读文本。
- ACE-Step 用 `duration`，YuE2 用 `max_duration`，不要混用。
- 图片负向提示词需要 `cfg>1`。
- 修改 Python 代码后必须重启 ComfyUI；`/admin/reload` 只重载配置和工作流。
- 缺权重时先检查 `/roundabout/admin/weights`，不要擅自下载大文件。
- 本机/LAN curl 经代理出现 502 时使用 `--noproxy '*'`。
