# album-server

局域网家庭相册后端。Spring Boot 3.3 + Java 21 + SQLite，Docker 一键部署。
面向家庭 / 小团队，无公网依赖，所有照片保存在自己的机器上。

## 功能

- 用户注册 / 登录 / 登出，随机 token 会话（30 天），BCrypt 密码哈希
- 朋友圈动态：文字 + 图片 / 视频，游标分页，只能删除自己的动态
- 朋友圈相册：所有有效动态媒体按拍摄时间聚合的只读时间轴
- 普通相册：新建 / 重命名 / 删除、多文件上传、移除媒体、设置封面
- 图片支持 JPEG/PNG/GIF/WebP/BMP/HEIC/HEIF/AVIF；原文件不转码保留
- Google Motion Photo v2/v3（`GCamera:MotionPhoto`）与小米 MicroVideo v1
  （`GCamera:MicroVideo`）动态照片解析，自动提取内嵌 MP4
- 图片 EXIF 拍摄时间、ffprobe 视频时长、ffmpeg 首帧缩略图
- 软删除动态；独立媒体孤儿文件自动清理
- `/files/**` 静态文件服务，HikariCP pool=1 + SQLite WAL
- App 强制更新：版本检查、APK 下载、Range、SHA-256、历史版本与软回滚
- Dart 热更新补丁：按基线 APK 强绑定、patch_version 自增、上传/下线/删除
- `/admin` 可视化发布后台：上传、进度、回滚、删除

## 快速开始

要求：Docker 24+、Docker Compose v2。

```bash
cd album-server

# Linux 宿主机：bind mount 的 data 目录必须让容器内 uid=1000 可写
sudo mkdir -p data/media/thumbs backups
sudo chown -R 1000:1000 data

# 可选：复制环境变量示例
cp .env.example .env

docker compose up -d --build
curl http://127.0.0.1:8000/health
# {"ok":true,"db":"ok"}

docker compose ps
```

首次构建需要下载 Maven 依赖和 ffmpeg，视网络情况约 2~5 分钟。
容器 `start_period` 为 30s，JVM 冷启动通常 5~10s，看到 `healthy` 即可使用。

手机和服务器连同一个 Wi-Fi，在 App 中填写 `http://<服务器局域网IP>:8000`。
Linux 上可用 `hostname -I` 或 `ip addr` 查看 IP；记得放行防火墙 8000 端口：

```bash
sudo ufw allow 8000/tcp
```

## 部署到另一台 Docker 主机（推荐）

本地不需要安装 Docker，直接在服务器上构建镜像即可。
从开发机把源码同步到服务器（**排除本机测试产生的 data、backups、target**）：

```bash
# 在开发机执行
rsync -avz --delete \
  --exclude 'target' \
  --exclude 'data' \
  --exclude 'backups' \
  --exclude '.git' \
  ./album-server/ <user>@<server>:/home/<user>/album-server/
```

登录服务器完成首次部署：

```bash
ssh <user>@<server>
cd ~/album-server

mkdir -p data/media/thumbs backups
sudo chown -R 1000:1000 data
cp .env.example .env
# 按需修改 TZ、MAX_UPLOAD_SIZE、JAVA_OPTS

docker compose up -d --build
docker compose ps
curl -s http://127.0.0.1:8000/health
```

如果当前用户没有 Docker 权限：

```bash
sudo usermod -aG docker "$USER"
# 重新登录 SSH 后生效，再执行 docker compose
```

服务器防火墙 / 云安全组放行 8000。手机与服务器同 Wi-Fi 时，App 服务器地址填：

```text
http://<服务器局域网IP>:8000
```

更新版本只需再次 rsync（排除 data），然后执行：

```bash
cd ~/album-server && docker compose up -d --build
```

> 如果服务器在公网，强烈建议不要直接暴露 HTTP 8000：用 Tailscale / WireGuard
> 组建虚拟局域网，或在 Caddy / Nginx 后面加 HTTPS 再填 `https://` 地址。
>
> 国内服务器首次构建如果拉取 Docker Hub 较慢，给 Docker 配置镜像加速。
> Alpine 官方 CDN 不通时，Dockerfile 已默认把 apk 源替换为阿里云；
> 如仍失败，在 `.env` 中改 `APK_MIRROR=mirrors.cloud.tencent.com` 或
> `APK_MIRROR=mirrors.tuna.tsinghua.edu.cn` 后重新构建。
>
> Shell 里的 `HTTP_PROXY` / `HTTPS_PROXY` 不会自动进入 Docker 构建；
> 若服务器必须走代理，请配置 Docker daemon/buildkit 的代理，或构建时传
> `--build-arg HTTP_PROXY=... --build-arg HTTPS_PROXY=...`。

## 互联网访问（nginx + 可选 context-path）

同一套服务同时支持局域网直连和互联网 nginx 入口。默认推荐**方案 A**：
局域网保持根路径，nginx 负责剥离 `/album` 前缀。

### 方案 A（推荐，`CONTEXT_PATH` 留空）

nginx：

```nginx
server {
    listen 80;
    server_name mikey.fucku.top;

    # 与后端请求上限（默认 10GB）对齐；大视频不要再卡在 600m
    client_max_body_size 12g;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    # 不把整个请求体缓存在 nginx 磁盘上，直接流式转发给后端
    proxy_request_buffering off;
    proxy_http_version 1.1;
    proxy_set_header Connection "";

    location /album/ {
        # 末尾的 / 关键：/album/api/x -> /api/x
        proxy_pass http://192.168.1.100:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Prefix /album;
    }
}
```

访问：

```text
局域网   http://192.168.1.100:8000/api/...
互联网   http://mikey.fucku.top/album/api/...
管理后台 http://mikey.fucku.top/album/admin
```

`CONTEXT_PATH` 留空，后端完全不需要感知 `/album`。App 的两个地址分别填
`http://192.168.1.100:8000` 和 `http://mikey.fucku.top/album`。

### 方案 B（后端自己带 context-path）

`.env`：

```dotenv
CONTEXT_PATH=/album
```

nginx 的 `proxy_pass` **不要**带末尾 `/`：

```nginx
location /album/ {
    proxy_pass http://192.168.1.100:8000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Prefix /album;
}
```

此时所有入口都带 `/album`：

```text
http://192.168.1.100:8000/album/api/...
http://192.168.1.100:8000/album/health
http://192.168.1.100:8000/album/files/xxx
http://192.168.1.100:8000/album/admin/index.html
```

`docker-compose.yml` 的 healthcheck 会跟随 `CONTEXT_PATH`。两种方案的
`proxy_pass` 不能混用：

- 方案 A：`proxy_pass http://host:8000/;`（带尾斜杠 + 后端 context 为空）
- 方案 B：`proxy_pass http://host:8000;`（不带尾斜杠 + 后端 context 为 `/album`）

### nginx 必改项

- `client_max_body_size`：nginx 默认 1MB，大视频会被 413 拦截；调成不低于后端
  单请求上限（默认 10GB，示例用 `12g`）。
- `proxy_request_buffering off`：长视频请求体不先在 nginx 落盘，直接流式转给后端
  （否则 nginx 所在磁盘要有整个视频大小的空间）。
- `proxy_read_timeout` / `proxy_send_timeout` 至少 1800s（示例 3600s）：大视频处理、
  慢速上传都可能超过 60s。
- 如果以后改用 HTTPS，App 地址填 `https://...`；当前没有处理自签证书。
- Web 前端跨域访问时，把域名加入 `ALLOWED_ORIGINS`，例如
  `ALLOWED_ORIGINS=http://mikey.fucku.top`；原生 App 的 HTTP 请求不涉及 CORS。
- `X-Forwarded-Prefix` 当前代码没有依赖，但保留，便于以后生成绝对 URL。

## 数据目录

```
album-server/
├── data/
│   ├── app.db            # SQLite（WAL 模式，会生成 app.db-wal / app.db-shm）
│   ├── media/
│   │   ├── <uuid>.jpg    # 原图 / 原视频
│   │   └── thumbs/
│   │       └── <uuid>_t.jpg
│   ├── releases/
│   │   ├── metadata.json
│   │   └── app-vX.Y.Z.apk
│   └── patches/
│       └── patch-v{baseVersionCode}-{patchVersion}.zip
└── backups/
```

`docker-compose.yml` 把宿主机 `./data` 挂载到容器 `/data`。
**不要在容器运行中直接复制 SQLite 文件**，先停服或用在线备份方式。

### 启动时报 `/data/media` AccessDeniedException

容器内进程固定以 **UID 1000** 运行；bind mount 的宿主机 `data/` 如果由 root
或其他 UID 创建，容器就无法创建 `/data/media`。在**宿主机**执行：

```bash
cd ~/album-server
docker compose down
sudo mkdir -p data/media/thumbs
sudo chown -R 1000:1000 data
sudo chmod 755 data
docker compose up -d
```

确认挂载和用户：

```bash
stat -c '%u:%g %a %n' data
docker compose exec album id
# uid=1000(app) gid=1000(app)
```

如果 `chown` 后仍然失败：

- 检查目录所在文件系统是否只读、NFS root-squash、SMB 挂载不支持 Linux 权限；
- CentOS / RHEL / Fedora 开启 SELinux 时，把卷改成 `./data:/data:Z` 或执行
  `sudo chcon -Rt container_file_t data`；
- rootless Docker 的 UID 映射不同，需要把宿主机实际映射到的 UID 给 `data`。
- `docker inspect album-server --format '{{json .Mounts}}'` 确认 `RW` 为 `true`。

## 环境变量

| 变量 | 默认值 | 说明 |
|---|---|---|
| `TZ` | `Asia/Shanghai` | 容器时区；影响日期分组与拍摄时间 |
| `APK_MIRROR` | `mirrors.aliyun.com` | 构建时 Alpine apk 镜像源；海外服务器可置空 |
| `DATA_DIR` | `/data` | 数据库与媒体根目录（容器内） |
| `CONTEXT_PATH` | 空 | 可选 context path；方案 A 留空，方案 B 设 `/album` |
| `MAX_UPLOAD_SIZE` | `8589934592` | 单文件上限，字节（默认 8GB；同时决定 multipart 的 max-file-size 与业务层上限） |
| `MAX_REQUEST_SIZE` | `10737418240` | 单请求上限，字节（默认 10GB；multipart max-request-size） |
| `MAX_SWALLOW_SIZE` | `10737418240` | 超限后 Tomcat 最多还能读完多少请求体（默认 10GB，让客户端能收到 413 JSON） |
| `TOKEN_DAYS` | `30` | 登录 token 有效期 |
| `ALLOWED_ORIGINS` | `*` | CORS 白名单，逗号分隔 |
| `UPLOAD_SECRET` | `change-me-in-production` | `/admin` 与发布/回滚/删除接口密钥，生产必改 |
| `JAVA_OPTS` | `-Xms256m -Xmx512m -XX:+UseZGC` | JVM 参数 |

Spring Boot multipart 上限（`spring.servlet.multipart.max-file-size` /
`max-request-size`）与业务层 `album.max-upload-size` 是同一组变量控制：
单文件 `MAX_UPLOAD_SIZE`（默认 8GB）、单请求 `MAX_REQUEST_SIZE`（默认 10GB），
两者同时生效。上传的临时分片目录固定为 `<DATA_DIR>/tmp`（在数据盘上，不能是
容器根文件系统的 `/tmp`：根分区通常只有几 GB 空闲，长视频会把它写满）。

> 27 分钟左右的 1080p 视频约 1.6GB。只要 nginx `client_max_body_size`、后端
> multipart 上限、App 上传超时（朋友圈发布 2 小时发送 / 30 分钟处理）都对得上，
> 大视频可以正常上传。App 走公网域名时，上传耗时按上行带宽算（1.6GB @ 10Mbps
> 约 22 分钟），属于正常现象，不是卡死。

## JVM 内存调整

小内存机器（例如 1GB RAM 的盒子）建议：

```yaml
# docker-compose.yml
environment:
  JAVA_OPTS: "-Xms128m -Xmx384m -XX:+UseZGC"
deploy:
  resources:
    limits:
      memory: 768M
```

`-Xmx` 必须小于容器 memory limit，并给操作系统、ffmpeg 留至少 200MB。
大相册 / 高并发上传时可以升到 `-Xmx1g`，同时把容器内存调到 1.5G。
出现 `OOMKilled`（`docker inspect` 可见）时优先降低 `-Xmx` 或调大内存限制。

## 备份与恢复

### 停服冷备（最稳）

```bash
./scripts/backup.sh
# 备份完成：./backups/*_YYYYmmdd_HHMMSS.*
```

脚本流程：停止容器 → 复制 `data/app.db` → 启动容器 → 打包 `data/media` 和
`data/releases`（如果有）→ 删除 7 天前备份。

### 在线热备（可选）

镜像已安装 sqlite CLI：

```bash
docker compose exec album sqlite3 /data/app.db ".backup '/data/backup.db'"
docker cp album-server:/data/backup.db ./backups/app_$(date +%Y%m%d_%H%M%S).db
docker compose exec album rm /data/backup.db
```

恢复：停服 → 覆盖 `data/app.db` → 解压媒体和 releases → 启动。
注意 releases 里的 APK 与签名 keystore 必须一起长期保留，否则历史版本无法用于升级/回滚。

### 一键部署

```bash
./scripts/deploy.sh
```

## 开发（不使用 Docker）

要求 Java 21、Maven 3.9+、ffmpeg/ffprobe 已安装并在 PATH 中。

```bash
export DATA_DIR=$PWD/data
mvn spring-boot:run
```

测试：

```bash
mvn test
```

打包：

```bash
mvn clean package -DskipTests
java -jar target/album-server.jar
```

> 本地没有 ffmpeg 时，图片上传仍可用；视频上传会返回「ffprobe 处理失败」。
> Docker 镜像已通过 `apk add ffmpeg` 同时安装 ffmpeg 与 ffprobe。

## App 更新发布与 /admin

### 上传密钥

`UPLOAD_SECRET` 用于保护管理接口：

```bash
openssl rand -base64 32
# 把输出写入 .env
UPLOAD_SECRET=生成的随机串
```

然后：

```bash
docker compose up -d
```

浏览器打开：

```text
http://<服务器IP>:8000/admin
```

![发布管理后台](docs/admin.png)

首次输入 `UPLOAD_SECRET`，验证通过后保存在浏览器 `localStorage`，关闭页面再打开可免密进入。
管理接口使用 Header `X-Upload-Secret`，不依赖用户登录 token。

### 发布版本

Web 后台可以：

- 查看当前生效版本、文件大小、发布时间、更新日志
- 拖拽/选择 APK 上传，实时显示上传百分比与速度
- 查看全部历史版本，当前版本高亮
- 回滚（把当前生效版本指针切到旧版本）
- 删除历史版本（当前版本禁止删除）

也可以命令行发布：

```bash
curl -X POST http://<服务器IP>:8000/api/app/release \
  -H "X-Upload-Secret: $UPLOAD_SECRET" \
  -F "file=@app-v1.1.0.apk" \
  -F "versionCode=2" \
  -F "versionName=1.1.0" \
  -F "notes=修复问题，优化相册加载"
```

约束：

- `versionCode` 必须大于所有历史版本
- 上传后新版本自动成为当前版本
- 同名 `app-v{versionName}.apk` 已存在时拒绝
- 旧版单对象 `metadata.json` 会在第一次读取时自动迁移为新格式
- 回滚是**软回滚**：只改变下发给 App 的当前版本，不会让已经安装高版本的用户降级
- 删除 APK 后历史记录同步移除；删除文件失败会留下不影响功能的孤儿文件

### 备份

`scripts/backup.sh` 现在会额外生成：

```text
backups/releases_YYYYmmdd_HHMMSS.tar.gz
```

里面是 `metadata.json` + 所有历史 APK。恢复时解压回 `data/releases` 即可。
注意：App 更新依赖**签名一致的 APK**，旧版本 APK 不能丢失。

## 热更新（Dart 补丁）

Flutter 的 Dart 代码可以不走应用商店热更新：App 启动或手动检查时按
`base_version_code` 拉取补丁 zip，下载校验后替换 Dart 代码。原生代码、插件、
权限、图标、启动图这些改动**必须重新发 APK**，补丁只能修 Dart 层逻辑。

### 规则

- 补丁**强绑定基线 APK**：`base_version_code` 就是当前 APK 的 `versionCode`，
  App 只会拿到与自己 `versionCode` 完全相等的补丁；换了 APK 基线，旧补丁不再下发。
- 同一个基线内 `patch_version` 自增（同基线最大值 + 1），服务端分配，客户端不能指定。
- 文件存 `<DATA_DIR>/patches/patch-v{baseVersionCode}-{patchVersion}.zip`，
  元数据存 SQLite 的 `patches` 表，`sha256` 由服务端计算。
- 下线（`is_active=0`）只是不再下发，记录和文件都保留；删除才会同时删库和删文件。
- `/api/patch/latest` 对 App 永远返回 200：参数缺失或非法时返回
  `{"has_update":false}`，不让客户端弹错误。

### 接口

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/api/patch/latest?base_version_code=&current_patch_version=` | 无 | 有无更新 |
| GET | `/api/patch/download/{filename}` | 无 | 下载 zip，支持单段 Range |
| POST | `/api/admin/patch/upload` | `X-Upload-Secret` | multipart：`file`, `base_version_code`, `release_notes` |
| GET | `/api/admin/patch/list?base_version_code=` | `X-Upload-Secret` | 列表，基线可选 |
| POST | `/api/admin/patch/{id}/deactivate` | `X-Upload-Secret` | 下线 |
| DELETE | `/api/admin/patch/{id}` | `X-Upload-Secret` | 删除记录 + 文件 |

命令行上传：

```bash
curl -X POST http://<服务器IP>:8000/api/admin/patch/upload \
  -H "X-Upload-Secret: $UPLOAD_SECRET" \
  -F "file=@patch.zip" \
  -F "base_version_code=76" \
  -F "release_notes=修复相册列表偶发闪退"
# {"ok":true,"patch_version":3,"filename":"patch-v76-3.zip"}
```

App 侧检查与下载：

```bash
curl "http://<服务器IP>:8000/api/patch/latest?base_version_code=76&current_patch_version=0"
# {"has_update":true,"patch_version":3,
#  "download_url":"/api/patch/download/patch-v76-3.zip",
#  "file_size":139,"sha256":"...","release_notes":"..."}

curl -o patch.zip "http://<服务器IP>:8000/api/patch/download/patch-v76-3.zip"
```

`/admin` 页面新增「Dart 热更新补丁」卡片：显示当前 APK 基线、补丁列表
（补丁版本 / 大小 / 创建时间 / 状态），可上传、下线、删除；上传弹窗里的基线
版本是只读的，取自当前生效 APK 的 `versionCode`。

### 边界（不能靠补丁做的事）

- 新增 / 升级原生依赖、Flutter 引擎、Gradle 配置
- 改 AndroidManifest：权限、图标、启动图、包名、签名
- 新增或修改 MethodChannel / 原生插件实现
- 需要重新申请系统权限、改通知渠道、改桌面快捷方式
- 数据库 schema 之外的原生存储迁移（建议仍然走 APK 升级）

出现上述需求时，正常发布新 APK：`versionCode` 增大后基线改变，
针对旧基线的补丁自然失效，服务端不会把旧补丁下发给新版本。

## 动态照片与格式支持

上传原始文件按字节原样落盘，不压缩、不重新编码、不剥离 EXIF/XMP。

支持格式：

| 类型 | 扩展名 |
| --- | --- |
| 图片 | jpg/jpeg、png、gif、webp、bmp、heic/heif、avif |
| 视频 | mp4、mov、m4v、webm、mkv、avi |

动态照片：

- Google Motion Photo v2/v3：识别 `GCamera:MotionPhoto`，优先使用
  `MotionPhotoVideoLength`；缺少长度时从 JPEG EOI 后扫描 `ftyp`
- 小米/厂商 MicroVideo v1：识别 `GCamera:MicroVideo` 与
  `MicroVideoOffset`，从文件末尾反向定位
- 提取的视频单独保存为 `<uid>_live.mp4`，数据库写入 `live_video_path`；
  原图保持不变
- HEIC 动态照片第一版降级为静态图（HEIC 的内嵌 box 需要单独解析）
- 删除时先删引用记录，只有原图/动态 MP4 都不再被引用时才删除物理文件

缩略图统一由 ffmpeg 生成；HEIC/HEIF 使用 `heif-convert` 临时转成 JPEG
后取缩略图，临时文件会删除。原图仍以 HEIC 保存。Dockerfile 会校验
`heif-convert` 是否存在。

## 拍摄时间提取策略

上传时按以下 8 层顺序提取 `taken_at`，命中即停止；任何异常都不会抛给上传请求：

1. EXIF `DateTimeOriginal`（可用 `OffsetTimeOriginal` 修正时区）
2. EXIF `DateTimeDigitized`
3. EXIF IFD0 `DateTime`
4. XMP：`exif:DateTimeOriginal` / `xmp:CreateDate` / `photoshop:DateCreated` / `xmp:ModifyDate` / `tiff:DateTime`
5. ffprobe `creation_time`（HEIC / 视频）
6. 文件名时间戳：
   - `IMG_/VID_/PXL_/Screenshot_/MVIMG_` + 日期时间
   - `mmexport<13位毫秒>`
   - `IMG-YYYYMMDD-WA...`（只有日期，时间补 00:00:00）
7. 兜底上传时间（UTC ISO8601）

时区规则：

- EXIF/XMP 无时区时按 `Asia/Shanghai` 解释
- EXIF 有 `OffsetTimeOriginal` 时优先使用
- ffprobe 的 `creation_time` 按 UTC 处理
- 结果统一为 UTC ISO8601（如 `2024-10-30T06:22:00Z`）
- 过滤 `0000:00:00 00:00:00`、未来日期和非法年月日

日志：

```text
拍摄时间提取: IMG_20241030_142200.jpg → 2024-10-30T06:22:00Z (来源: filename)
```

### 历史数据重算

管理后台新增“重算拍摄时间”卡片，也可调用：

```http
POST /api/admin/repair/taken-at?dry_run=true&limit=1000&offset=0
X-Upload-Secret: <secret>
```

- `dry_run=true` 只预览
- 只有新旧时间相差超过 1 天才写入
- 分批读取，原文件不存在则跳过并记录日志
- 支持 `offset` 翻页；后台会自动分批执行

## API 概览

所有 `/api/**`（除注册、登录）都需要：

```
Authorization: Bearer <token>
```

错误统一为 `{"detail":"错误信息"}` + 对应 HTTP 状态码。

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/health` | 健康检查，无鉴权 |
| POST | `/api/auth/register` | 注册并签发 token |
| POST | `/api/auth/login` | 登录 |
| POST | `/api/auth/logout` | 删除当前会话 |
| GET | `/api/auth/me` | 当前用户 |
| GET | `/api/posts?cursor=&limit=20` | 朋友圈，posted_at DESC |
| POST | `/api/posts` | multipart：`content`, `files[]` |
| GET | `/api/posts/{id}` | 动态详情 |
| PUT | `/api/posts/{id}` | 仅作者可改，`{content}`，媒体不变，返回 `edited_at` |
| DELETE | `/api/posts/{id}` | 仅作者可删，软删除 |
| GET | `/api/gallery/feed?cursor=&limit=60` | 朋友圈相册，只读 |
| GET | `/api/albums` | 相册列表 |
| POST | `/api/albums` | 新建 `{title}` |
| PATCH | `/api/albums/{id}` | `{title?, cover_media_id?}` |
| DELETE | `/api/albums/{id}` | 删除相册并清理孤儿媒体 |
| GET | `/api/albums/{id}` | `{album, items}` |
| POST | `/api/albums/{id}/media` | multipart：`files[]` |
| DELETE | `/api/albums/{id}/media/{mid}` | 解除关联 / 清理独立媒体 |
| GET | `/api/app/latest` | 当前生效 App 版本，公开 |
| GET | `/api/app/download/{filename}` | APK 下载，公开，支持 Range |
| POST | `/api/app/release` | 上传新版本，需 `X-Upload-Secret` |
| GET | `/api/app/history` | 全部版本，需 `X-Upload-Secret` |
| POST | `/api/app/rollback/{versionCode}` | 软回滚当前版本指针 |
| DELETE | `/api/app/{versionCode}` | 删除历史版本，不能删当前版本 |
| GET | `/api/patch/latest?base_version_code=&current_patch_version=` | 最新补丁，公开，永远 200 |
| GET | `/api/patch/download/{filename}` | 补丁下载，公开，支持 Range |
| POST | `/api/admin/patch/upload` | 上传补丁，需 `X-Upload-Secret` |
| GET | `/api/admin/patch/list?base_version_code=` | 补丁列表，需 `X-Upload-Secret` |
| POST | `/api/admin/patch/{id}/deactivate` | 下线补丁 |
| DELETE | `/api/admin/patch/{id}` | 删除补丁记录与文件 |

游标格式为 `<ISO时间>_<id>`，例如 `2026-10-24T22:01:10_42`，用
`(时间, id)` 元组比较翻页，不使用 OFFSET。

## 数据库迁移（Flyway 式 V 编号）

`src/main/resources/db/migration/` 下的 `V*.sql` 会在启动时按文件名字典序执行。
`MigrationRunner` 用 `_migrations` 表记录已执行文件。

- 命名：`V001__init.sql`、`V002__indexes.sql`（**两个下划线**）
- 只在末尾追加新文件；**一旦发布，不要修改已有迁移**
- 只用 `CREATE TABLE IF NOT EXISTS` / `CREATE INDEX IF NOT EXISTS` / `ALTER TABLE ADD COLUMN`
- 禁止 `DROP TABLE`
- 每个迁移文件 + `_migrations` 插入在同一个事务内

新增字段示例：

```sql
-- V003__album_description.sql
ALTER TABLE albums ADD COLUMN description TEXT;
```

## 目录结构

```
src/main/java/com/example/album/
├── config/        # 配置、数据源、静态资源、拦截器注册、迁移
├── controller/    # HTTP 层（含 /api/app 更新接口）
├── service/       # 业务逻辑（含 AppUpdateService 发布包清单）
├── repository/    # JdbcTemplate SQL
├── model/         # 数据库模型 + AppRelease / ReleaseManifest
├── dto/           # API 响应 / 请求 record
├── security/      # token 拦截器 + @Auth 参数解析
├── exception/     # 统一异常处理
└── util/          # 时间、游标工具
```

## 设计要点 / 已知限制

- SQLite 单写：连接池固定为 1，配合 WAL；吞吐适合家庭规模，不适合公开高并发。
- 默认仅 HTTP；公网请通过 nginx 加 HTTPS/访问控制，参考“互联网访问”章节。
- 没有管理员角色，所有登录用户都可以管理普通相册；朋友圈动态严格校验作者。
- 删除动态是软删除，媒体文件会保留（用于恢复审计）；朋友圈相册通过 JOIN 隐藏。
- 图片支持 JPG/PNG/WebP/GIF/BMP/HEIC/HEIF/AVIF；HEIC 原始文件保留，
  缩略图由 heif-convert + ffmpeg 生成。
- 动态照片第一版仅支持 JPEG 容器；HEIC 动态照片暂降级为静态图。
- iOS Live Photo（HEIC + MOV 双文件）与 vivo 独立 JPG+MP4 方案不支持。
- 视频处理依赖 ffmpeg/ffprobe，超时 60 秒并强制结束子进程。

## License

仅供家庭 / 内部使用。
