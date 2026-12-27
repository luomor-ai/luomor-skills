---
name: luomor-wordpress-api
description: 通过烙馍网（www.luomor.com）的 WordPress REST API 读取与管理文章、页面、媒体库、评论、分类标签、课程（mcv_course/lesson/video）等内容。用户提到烙馍网、luomor、发布/编辑/删除文章、拉取文章列表、上传图片、课程管理，或给出 https://www.luomor.com/wp-json/ 接口时使用；也用于查询站点类型、模型与权重状态以外的站点结构。
---

# 烙馍网 WordPress REST API

通过 `https://www.luomor.com/wp-json/wp/v2/` 操作站点内容。准确参数以 [references/api.md](references/api.md) 为准；不要凭记忆猜测参数。接口定义源：`https://www.luomor.com/?swagger_api=docs`（OpenAPI 2.0，128 个路径，WordPress 7.1.5）。

## 执行原则

1. 先明确要做什么（读/写/删）、目标资源与 ID、是否需要认证。只询问能力或用法时不要发起写操作。
2. 默认读取环境变量 `LUOMOR_BASE_URL`；未配置时使用 `https://www.luomor.com`。Base path 固定为 `/wp-json`。
3. 公开读取（已发布文章/页面/分类/标签/媒体/搜索）无需凭据。写操作（创建、更新、删除、上传媒体、评论审核）必须认证：Basic Auth 使用用户名 + **应用密码**（Application Passwords，形如 `xxxx xxxx xxxx xxxx`）。凭据只从 `LUOMOR_USERNAME` / `LUOMOR_APP_PASSWORD` 环境变量读取，绝不写入技能、命令文本、日志或仓库。
4. 首次使用或连通性不确定时，先 `GET /wp-json/wp/v2/types` 确认可达并列出全部内容类型，再按需取 schema：`GET https://www.luomor.com/rest-api/schema`（471 KB OpenAPI JSON）。
5. 写操作前先 `GET` 目标资源确认现状；删除用 `force=true` 才绕过回收站，默认进入回收站。删除、发布、改状态等不可逆或对外可见操作，执行前先向用户确认目标与内容。
6. 创建/更新时用 JSON 请求体（`Content-Type: application/json`）；上传媒体用 `multipart/form-data`，或用 `url` 字段侧载远程图片。写后用返回的 `id` / `link` 回读验证。注意（2026-12-25 实测）：本站的 `POST /media` 只接受 **multipart 表单**（`curl -F "file=@path;type=image/png"`）；用 `--data-binary` 裸流上传会报 `rest_upload_sideload_error`（「不能上传此文件类型」，HTTP 500）。大图（如 2688px）上传后 WP 会自动缩放，`source_url` 可能带 `-scaled` 后缀，取图以返回的 `source_url` 为准。
7. 忠实报告失败、HTTP 状态与错误 `code`/`message`；不要把已提交的请求说成已发布完成。

## 能力选型

| 需求 | 端点 | 认证 |
|---|---|---|
| 文章列表 / 详情 / 搜索 | `GET /wp/v2/posts`、`/posts/{id}` | 否（已发布） |
| 新建 / 更新 / 删除文章 | `POST /wp/v2/posts`、`/posts/{id}` | 是 |
| 页面列表 / 详情 / 新建 / 更新 | `GET/POST /wp/v2/pages`、`/pages/{id}` | 读否 / 写是 |
| 媒体库列表 / 上传图片 / 更新 | `GET/POST /wp/v2/media`、`/media/{id}` | 读否 / 写是 |
| 评论列表 / 发表 / 审核 | `GET/POST /wp/v2/comments`、`/comments/{id}` | 否 / 是 |
| 分类、标签列表 / 新建 | `GET/POST /wp/v2/categories`、`/wp/v2/tags` | 读否 / 写是 |
| 全站搜索 | `GET /wp/v2/search` | 否 |
| 内容类型清单 | `GET /wp/v2/types` | 否 |
| 当前用户 | `GET /wp/v2/users/me` | 是 |
| 课程 / 课时 / 视频 / 订单 | `GET/POST /wp/v2/mcv_course`、`/mcv_lesson`、`/mcv_video`、`/mcv_order` | 读否 / 写是 |
| 课程分类 / 标签 | `GET/POST /wp/v2/course-category`、`/wp/v2/course-tag` | 读否 / 写是 |

完整参数、响应字段、状态枚举、分页与错误码见 [references/api.md](references/api.md)。

## 请求约定

```bash
base="${LUOMOR_BASE_URL:-https://www.luomor.com}"
api="$base/wp-json/wp/v2"

# 公开读取
curl -sG "$api/posts" --data-urlencode "per_page=10" --data-urlencode "_fields=id,date,title,slug,link"

# 写操作：Basic Auth + 应用密码（不要把密码写进命令文本/日志）
# curl -s -u "$LUOMOR_USERNAME:$LUOMOR_APP_PASSWORD" -X POST "$api/posts" \
#   -H "Content-Type: application/json" -d '{"title":"...","content":"...","status":"draft"}'

# 上传媒体（必须用 multipart 表单），返回中取 id 作为 featured_media
# curl -s -u "$LUOMOR_USERNAME:$LUOMOR_APP_PASSWORD" -X POST "$api/media" \
#   -F "file=@./cover.png;type=image/png;filename=cover.png"
```

## 常用模式

- **按分类/标签查文章**：`?categories=<id>&tags=<id>&orderby=date&order=desc&per_page=100`，`per_page` 最大 100；多页用 `page=N` 并看响应头 `X-WP-Total` / `X-WP-TotalPages`。
- **只取需要字段**：`_fields=id,title,slug,link` 减小体积；单篇详情可带 `?password=` 读取受保护内容。
- **发布文章**：先 `POST /posts`（`status=draft`）→ 上传封面 → `POST /posts/{id}` 更新 `featured_media`、`categories`、`tags` → 改 `status=publish`。默认先存草稿，确认后再发布。
- **课程**：`mcv_course` 字段同文章，外加 `course-category`、`course-tag` 数组；课时用 `mcv_lesson`，视频用 `mcv_video`（`mcv_video_tag`）。
- **错误处理**：401/403 先检查凭据与权限；400 读 `message` 修正参数；404 先确认 ID；429 降速。`code` 形如 `rest_invalid_param`、`rest_forbidden`、`rest_post_invalid_id`。
