# 烙馍网 WordPress REST API 参考

- 站点：https://www.luomor.com ｜ Base：`/wp-json` ｜ 版本：WordPress 7.1.5（OpenAPI 2.0）
- Swagger UI：`https://www.luomor.com/?swagger_api=docs` ｜ 原始定义：`https://www.luomor.com/rest-api/schema`（128 个路径，全部在 `/wp/v2/` 命名空间）
- 认证：`securityDefinitions.basic`（HTTP Basic）。公开读取无需认证；写操作使用**用户名 + 应用密码**。可用 `GET /wp/v2/users/me` 验证凭据。

## 通用约定

- 集合端点支持 `page`（默认 1）、`per_page`（默认 10，最大 100）、`search`、`after`/`before`（ISO 8601）、`modified_after`/`modified_before`、`orderby`、`order`（asc/desc）、`include`/`exclude`、`status`、`_fields`（逗号分隔字段子集）、`context`（view/edit/embed）。
- 响应头：`X-WP-Total`（总条数）、`X-WP-TotalPages`（总页数）。
- 单条 GET 响应字段示例（posts）：`id`、`date`、`slug`、`status`、`link`、`title.rendered`、`content.rendered`（HTML）、`excerpt.rendered`、`author`（用户 ID）、`featured_media`（媒体 ID）、`categories`（ID 数组）、`tags`（ID 数组）、`meta`。
- 写请求用 JSON（`Content-Type: application/json`）或 formData；更新单条用 `POST /{resource}/{id}`（PUT/PATCH 也可用）。
- `status` 枚举：`publish`、`draft`、`pending`、`private`、`future`、`trash`。删除默认进回收站，`force=true` 永久删除。
- 错误响应：`{"code":"rest_...","message":"...","data":{"status":...}}`。

## 核心资源

### posts（文章）
- `GET /posts` 筛选：`categories`、`tags`、`author`、`search`、`sticky`、`ignore_sticky`、`slug`、`format`。
- `POST /posts` 字段：`title`、`content`（HTML）、`excerpt`、`slug`、`status`、`author`、`categories`、`tags`、`featured_media`、`date`、`sticky`、`comment_status`、`password`、`meta`。
- `GET/POST /posts/{id}`、`DELETE /posts/{id}?force=true`。修订版：`/posts/{id}/revisions`、`/posts/{id}/autosaves`。

### pages（页面）
- `GET/POST /pages` 字段同文章，外加 `parent`、`menu_order`；不支持 `categories`/`tags`。
- `GET/POST /pages/{id}`、`DELETE /pages/{id}`。

### media（媒体库）
- `GET /media` 筛选：`media_type`（image/video/audio）、`mime_type`、`parent`、`search`。
- `POST /media` 上传：**本站（2026-12-25 实测）只接受 multipart 表单**：`curl -u "$U:$P" -X POST "$base/media" -F "file=@./cover.png;type=image/png;filename=cover.png"`。用 `--data-binary` 裸流（即使带对 `Content-Type`）会报 `rest_upload_sideload_error`（HTTP 500）。JSON `{"url":"https://..."}` 侧载远程图片为另一途径。字段：`alt_text`、`caption`、`description`、`title`、`post`（关联文章 ID）。返回 `id`、`source_url`、`media_details`；大图会被 WP 缩放，`source_url` 可能带 `-scaled` 后缀，`media_details.sizes` 有各尺寸 URL。
- `GET/POST /media/{id}`、`DELETE /media/{id}`。

### comments（评论）
- `GET /comments` 筛选：`post`、`parent`、`status`、`type`。
- `POST /comments` 字段：`post`（必填）、`content`（必填）、`author_name`、`author_email`、`author_url`、`parent`、`status`。
- `POST/DELETE /comments/{id}`。

### categories / tags（分类 / 标签）
- `GET /categories|/tags` 筛选：`slug`、`parent`、`hide_empty`、`post`。
- `POST` 字段：`name`（必填）、`slug`、`description`、`parent`（仅 categories）。
- `GET/POST /{resource}/{id}`、`DELETE`。

### users
- `GET /users` 筛选：`roles`、`capabilities`、`who`（authors）、`has_published_posts`、`slug`。
- `GET /users/me`（需认证）、`POST /users/me` 更新当前用户。
- `POST /users` 创建用户（需管理员）：`username`、`email`、`password`（必填）、`roles` 等。
- `GET/POST /users/{id}`。

### search
- `GET /search?search=关键词&type=post|page&subtype=...&per_page=100`，返回 `id`、`title`、`url`、`type`、`subtype`。

### types
- `GET /types` 列出全部已注册内容类型（实测 17 个）：`post`、`page`、`attachment`（rest_base=media）、`mcv_course`、`mcv_lesson`、`mcv_video`、`mcv_order`、`nav_menu_item`（menu-items）、`wp_block`（blocks）、`wp_template`（templates）、`wp_template_part`（template-parts）、`wp_global_styles`、`wp_navigation`、`wp_font_family`、`wp_font_face`、`feedzy_categories`、`feedzy_imports`。

## 课程系统（MCV）

字段结构与文章一致（`title`、`content`、`excerpt`、`slug`、`status`、`featured_media` 等），区别在分类法：

| 资源 | 分类法参数 |
|---|---|
| `mcv_course` | `course-category`、`course-tag` |
| `mcv_lesson` | 无分类法（`title`、`content`、`excerpt`、`status`、`slug`、`template`） |
| `mcv_video` | `mcv_video_tag` |
| `mcv_order` | 无分类法（`title`、`author`、`status`） |

端点：`GET/POST /wp/v2/mcv_course`、`/mcv_course/{id}`、`/mcv_lesson`、`/mcv_video`、`/mcv_order`，及各自 `/autosaves`、`/revisions` 子集；分类法端点：`GET/POST /wp/v2/course-category`、`/wp/v2/course-tag`、`/wp/v2/mcv_video_tag`。

## 其它端点（节选）

- `GET /settings`（需认证，站点设置）、`GET /statuses`、`GET /taxonomies`、`GET /taxonomies/{taxonomy}`
- `GET /menu-locations`、`GET/POST /menus`、`/menu-items`
- `GET /themes`、`/templates`、`/template-parts`、`/blocks`、`/navigation`、`/global-styles`
- `GET /plugins`（需管理员）、`GET /sidebars`、`/widget-types`、`/widgets`
- `GET /font-families`、`/icon-collections`、`/icons`、`/view-config`

## 常见错误

| 状态 | 典型 code | 含义 / 处理 |
|---|---|---|
| 400 | `rest_invalid_param` | 参数类型/值不对，看 `message` |
| 401 | `rest_not_logged_in` | 未认证或应用密码错误 |
| 403 | `rest_forbidden` | 权限不足（角色不够或站点限制） |
| 404 | `rest_post_invalid_id` | 资源 ID 不存在 |
| 409 | `rest_duplicate` | slug/名称重复 |
| 429 | `rest_exceeded_rate_limit` | 频率超限，降速重试 |

## 示例

```bash
base="https://www.luomor.com/wp-json/wp/v2"

# 列出最近 10 篇已发布文章（仅取必要字段）
curl -sG "$base/posts" --data-urlencode "per_page=10" --data-urlencode "orderby=date" --data-urlencode "order=desc" --data-urlencode "_fields=id,date,title,slug,link,categories,tags"

# 按分类查
curl -sG "$base/posts" --data-urlencode "categories=574" --data-urlencode "per_page=20"

# 新建草稿（需认证）
curl -s -u "$LUOMOR_USERNAME:$LUOMOR_APP_PASSWORD" -X POST "$base/posts" \
  -H "Content-Type: application/json" \
  -d '{"title":"示例标题","content":"<p>正文</p>","status":"draft","categories":[574]}'

# 上传封面（multipart 表单，不要用 --data-binary 裸流）并关联到文章
mid=$(curl -s -u "$LUOMOR_USERNAME:$LUOMOR_APP_PASSWORD" -X POST "$base/media" \
  -F "file=@./cover.png;type=image/png;filename=cover.png" | python3 -c "import json,sys;print(json.load(sys.stdin)['id'])")
curl -s -u "$LUOMOR_USERNAME:$LUOMOR_APP_PASSWORD" -X POST "$base/posts/62661" \
  -H "Content-Type: application/json" -d "{\"featured_media\":$mid}"
```
