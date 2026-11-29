<div align="center">

<img src="fpk/ICON_256.PNG" alt="Logo" width="80" height="80">

# wyydl · 网易云歌单定时同步

[![Stars](https://img.shields.io/github/stars/XiamengYaro/wyydl?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZlcnNpb249IjEiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiI+PHBhdGggZD0iTTggLjI1YS43NS43NSAwIDAgMSAuNjczLjQxOGwxLjg4MiAzLjgxNSA0LjIxLjYxMmEuNzUuNzUgMCAwIDEgLjQxNiAxLjI3OWwtMy4wNDYgMi45Ny43MTkgNC4xOTJhLjc1MS43NTEgMCAwIDEtMS4wODguNzkxTDggMTIuMzQ3bC0zLjc2NiAxLjk4YS43NS43NSAwIDAgMS0xLjA4OC0uNzlsLjcyLTQuMTk0TC44MTggNi4zNzRhLjc1Ljc1IDAgMCAxIC40MTYtMS4yOGw0LjIxLS42MTFMNy4zMjcuNjY4QS43NS43NSAwIDAgMSA4IC4yNVoiIGZpbGw9IiNlYWM1NGYiLz48L3N2Zz4=&logoSize=auto&label=stars&labelColor=444444&color=eac54f)](https://github.com/XiamengYaro/wyydl/)
![GitHub Release](https://img.shields.io/github/v/release/XiamengYaro/wyydl?label=release&logo=github&style=for-the-badge)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/XiamengYaro/wyydl/release.yml?style=for-the-badge)

[![Issues](https://img.shields.io/github/issues/XiamengYaro/wyydl?style=for-the-badge&label=issues&labelColor=444444&color=1F883D&logo=github)](https://github.com/XiamengYaro/wyydl/issues)
[![Pull requests](https://img.shields.io/github/issues-pr/XiamengYaro/wyydl?style=for-the-badge&label=pull%20requests&labelColor=444444&color=1F883D&logo=github)](https://github.com/XiamengYaro/wyydl/pulls)
![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/XiamengYaro/wyydl/total?style=for-the-badge)
![Stack](https://img.shields.io/badge/stack-Python%20%2B%20FastAPI%20%2B%20Docker-4F46E5?style=for-the-badge&labelColor=444444) <br />

[最新版本下载](https://github.com/XiamengYaro/wyydl/releases/latest) |
[核心能力](#核心能力与技术特性) |
[支持平台](#支持平台与环境) |
[部署与配置](#部署配置与环境变量)

[提交问题](https://github.com/XiamengYaro/wyydl/issues/new) |
[更新日志](CHANGELOG.md) |
[开源许可](LICENSE)

</div>

`wyydl` 定时把指定的网易云音乐歌单同步到 NAS 音乐目录：以**当前账号可用的最高音质**下载，自动写入完整歌曲信息（标签 / 封面 / 歌词 / 流派 / 厂牌），生成 Jellyfin / Emby 友好的 NFO 元数据，支持四种下载文件布局，并为每个歌单生成 `.m3u8` 播放列表。除普通歌单外还支持**云盘 / 每日推荐 / 私人 FM** 特殊来源，自带 **Web 控制面板**与**飞书 / Webhook 通知**。

> **AI 辅助开发声明**：本项目为纯 AI Vibe Coding 生成——全部代码、文档与打包配置均由 AI（编码代理）编写。

> **使用说明与免责声明**：本项目仅供个人学习与备份使用。请尊重版权，勿用于商业用途，勿分享下载的内容。使用本项目产生的一切后果由使用者自行承担。

## 核心能力与技术特性

- **音质协商与下载**
  - **三重协商**：按「歌曲上限 × 账号权限 × 配置链」自动在超清母带（`jymaster`）/ Hi-Res（`hires`）/ 无损（`lossless`）/ 极高（`exhigh`）/ 标准（`standard`）之间降档，检测并跳过试听片段，下载后校验大小与 MD5。
  - **增量同步**：SQLite 记录每首歌的状态，只下载新增与可升级曲目；歌单移除歌曲默认保留本地文件，开启 `mirror` 后移入 `_trash` 并按 `trash_retention_days` 自动清理。
  - **四种下载布局**：按专辑分类（默认）/ 按歌手分类 / 歌曲平铺 / 按歌单分文件夹，每个歌单生成 `.m3u8`。
- **歌曲信息写入与元数据**
  - **全量标签**：标题、歌手、专辑、专辑歌手、音轨号、碟号、年份、流派、厂牌、网易云歌曲 ID、内嵌封面（1500px）与内嵌歌词；FLAC / MP3 / M4A 分别按标准写法，采用增量更新，已有封面与歌词不会被抹掉。
  - **歌词与 NFO**：写入同名 `.lrc`，可内嵌，并可优先使用逐字歌词（自动转 LRC）；生成单曲 `<歌名>.nfo`、专辑 `album.nfo`、歌手 `artist.nfo`，Jellyfin / Emby / Kodi 可读。
- **本地音乐管理与健壮性**
  - **本地音乐管理**：列出音乐库全部文件，支持按已匹配 ID 重新刮削、搜索网易云手动匹配、手动编辑标题 / 歌手 / 专辑 / 音轨，缺失判定基于实际信息；可检查跨格式重复文件并隔离到 `_trash`。
  - **工程健壮性**：UTF-8 字节安全的超长文件名截断、按歌单快速重试失败歌曲、新旧取流接口兼容回退、单轮下载上限、失败 24h 退避、磁盘空间预检、GitHub 新版本检测，以及 CI 自动发布 fpk 与 GHCR 多架构镜像。
- **Web 控制面板与通知**
  - **Web 面板**：扫码登录、账号歌单一键导入、结构化设置、实时下载进度（含每首的百分比 / 速度）、运行日志与通知测试。
  - **飞书 / Webhook 通知**：7 种事件逐项开关（开始 / 完成 / 变更 / 失败 / 部分未成功 / 登录失效 / 异常）。
- **fnOS 应用包**
  - 一键安装、桌面入口、安装向导自定义端口与音乐目录，升级时自动重建镜像。

## 工作原理

```
                 ┌────────────────────────┐
   手机 App       │  wyydl-sync (Python)   │       ┌──────────────────────┐
   扫码 ────────► │  · Web 面板 :8286      │──────►│ SQLite 状态库         │
                 │  · 定时调度(cron)      │       │ 曲目/文件/音质/校验值 │
   网易云歌单 ──► │  · 音质协商 → 下载      │       └──────────────────────┘
                 │  · 打标签/歌词/NFO      │       ┌──────────────────────┐
                 │  · 本地刮削/匹配        │──────►│ 音乐目录(四种布局)  │
                 └───────────┬────────────┘       │ + m3u8 + cover.jpg   │
                             │ 全部网易云请求       └──────────────────────┘
                             ▼
                 ┌────────────────────────┐
                 │ ncm-api (api-enhanced) │────► music.163.com
                 │ 自建 API 服务,带登录态 │
                 └────────────────────────┘
```

所有网易云请求经自建 [api-enhanced](https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced) 服务转发（带登录 Cookie，限速 1–3s 随机间隔），NAS 只与自家容器和网易 CDN 通信。

## 支持平台与环境

| 环境 | 架构 | 支持情况 | 说明 |
|---|---|---|---|
| fnOS NAS（fpk 应用包） | x86_64、arm64 | ✓ 完整支持 | 需先安装 Docker 应用，镜像按架构自适应 |
| 任意 Linux / NAS（Docker Compose） | x86_64、arm64 | ✓ 完整支持 | 可拉取 GHCR 预构建镜像，或本地构建 |
| 无 Docker 的环境 | / | ✗ 不支持 | 服务以两个容器（`ncm-api` + `wyydl-sync`）运行 |

**✓ 完整支持**：安装与升级流程经过验证，会持续修复兼容性问题。

**✗ 不支持**：当前未提供无 Docker 的运行方式。

**注**：
- 首次启动 fpk 会构建镜像，需要能访问 pypi，约 1–3 分钟。
- Docker Hub 在国内不可达时，需配置镜像加速，见下方 FAQ。

## 部署、配置与环境变量

### 方式一：fnOS 应用包（推荐）

1. 从 [Releases](https://github.com/XiamengYaro/wyydl/releases) 下载最新的 `wyydl.fpk`；
2. 在 fnOS 应用中心安装 **Docker** 应用；
3. 应用中心 → 手动安装（或 `appcenter-cli install-fpk wyydl.fpk`），在安装向导中设置 **Web 面板端口**（默认 8286）与**音乐保存目录**（默认共享目录 `wyydl/music`，或自定义绝对路径）；
4. 安装后桌面出现应用卡片，点击直达 Web 面板。

fnOS 打包细节见 [fpk/README.md](fpk/README.md)。

### 方式二：Docker Compose（任意 NAS / Linux）

```bash
git clone https://github.com/XiamengYaro/wyydl.git
cd wyydl
# 按需修改 docker-compose.yml 里的挂载路径
docker compose up -d --build
```

`docker-compose.yml` 的 `wyydl-sync` 支持二选一：拉取 GHCR 预构建镜像（`image: ghcr.io/xiamengyaro/wyydl-sync:latest`）或本地构建（`build: ./sync`）。需要的挂载：

| 容器路径 | 用途 |
|---|---|
| `/music` | 音乐输出目录 |
| `/config` | `config.yaml` 与 `secret.yaml`（登录凭证） |
| `/db` | SQLite 状态库 |
| `/logs` | 运行日志 |

### 首次使用

1. **扫码登录**：面板右上角「扫码登录」→ 手机网易云 App 扫码并确认，凭证（`MUSIC_U`）自动保存到 `config/secret.yaml`；二维码 5 分钟过期，可重新生成；
2. **添加歌单**：「账号歌单」一键列出账号内全部歌单点选添加，或直接输入歌单 ID（网页版歌单 URL 中的数字），添加后立即同步一轮；「添加特殊源」可一键同步云盘 / 每日推荐 / 私人 FM；
3. **调整设置**：音质链、布局、歌词、单轮上限与通知等在「设置」页修改，保存即生效（含 cron 热更新）。

之后按 `schedule`（默认每天 04:00）自动增量同步。

### 命令行（可选）

```bash
docker exec -it wyydl-sync python -m wyydl.qrlogin                       # 终端扫码登录（ASCII 二维码）
docker exec wyydl-sync python -m wyydl.main --once                       # 手动执行一轮同步
docker exec wyydl-sync python -m wyydl.main --once --playlist 24381616   # 只同步指定歌单
```

### 配置参考（`config.yaml`）

```yaml
schedule: "0 4 * * *"          # 运行计划（cron，5 段）
layout: album                  # 下载文件布局：album=按专辑 | artist=按歌手 | flat=歌曲平铺 | playlist=按歌单
                               # （旧值 archive 自动兼容为 album）
naming: ""                     # 文件名模板，可用 {track} {pos} {title} {artist} {album}；留空用布局默认
mirror: false                  # 歌单移除歌曲时：false=保留本地文件，true=移入 _trash

quality:
  chain: [jymaster, hires, lossless, exhigh, standard]   # 音质降档链（从高到低）
  upgrade_existing: true       # 歌曲出现更高音质时自动重新下载

lyrics:
  lrc: true                    # 生成同名 .lrc 文件
  embed: true                  # 歌词内嵌到音频标签
  yrc: false                   # 优先逐字歌词（自动转 LRC），失败回退普通歌词

nfo: true                      # 生成 NFO 元数据（单曲 nfo + album.nfo/artist.nfo 跟随布局）
trash_retention_days: 30       # _trash 回收文件保留天数（<=0 不自动清理）

notify:
  type: feishu                 # feishu | webhook（通用 JSON {"text": ...}）
  url: "https://open.feishu.cn/open-apis/bot/v2/hook/xxx"
  secret: ""                   # 飞书机器人开启「签名校验」时填写
  events:                      # 推送事件，面板「推送事件」可逐项勾选
    on_start: false            #   同步开始
    on_complete: false         #   每轮完成（检测完成，无变化也推）
    on_changes: true           #   有新增/升级/移除变更
    on_failed: true            #   有歌曲下载失败
    on_partial: true           #   部分未成功（歌曲已入库但 NFO/封面/歌词/标签某项失败）
    on_login_expired: true     #   登录失效需重新扫码
    on_error: true             #   轮次异常

web:
  enabled: true                # Web 面板开关
  port: 8286                   # 面板端口
  token: ""                    # 访问令牌；设置后面板首次访问需输入（局域网不可信时建议启用）

limits:
  download_concurrency: 3      # 下载并发数（1-8）
  api_delay: [1.0, 3.0]        # 网易云 API 请求随机间隔（秒）
  max_per_run: 0               # 单轮最多下载/重试曲目数；0=不限（超出下轮继续）
  min_free_space: 2            # 音乐目录所在磁盘剩余低于此 GB 时跳过下载
  proxy: ""                    # 可选：CDN 下载代理，如 http://127.0.0.1:7890

playlists:                     # 同步的目标（面板管理）
  - { id: 24381616 }           # 普通歌单：id 必填，name 可选自定义显示名
  # - { source: cloud }        # 特殊源：cloud=云盘 / daily=每日推荐 / fm=私人FM
```

所有配置均可在 Web 面板「设置」中修改，「高级」折叠区可编辑完整 YAML（含 `api_base` 等）。

### 数据与文件位置

| 内容 | Docker Compose | fnOS fpk |
|---|---|---|
| 音乐输出 | `/music` 挂载目录 | 共享目录 `wyydl/music` 或安装时自定义目录 |
| 配置 / 凭证 | `/config`（`config.yaml`、`secret.yaml`） | `/vol/@appdata/wyydl/config` |
| 状态库 | `/db/state.sqlite3` | `/vol/@appdata/wyydl/db` |
| 日志 | `/logs/wyydl.log` | `/vol/@appdata/wyydl/logs` |

升级或重装不动数据；卸载前自动 `docker compose down`，数据保留，需手动删除。

## Web 面板

| 区域 | 功能 |
|---|---|
| 导航 | 桌面左侧栏、移动端底部导航；总览 / 歌单 / 音乐库 / 设置四个任务视图 |
| 总览 | 健康状态、下次运行、曲目 KPI、当前任务、最近运行、失败中心、服务状态和按需展开的运行日志 |
| 歌单 | 曲目 / 已入库 / 等待 / 失败统计；单歌单同步、移除；曲目详情服务端分页与状态筛选 |
| 音乐库 | 搜索、仅显示缺失；每行支持匹配、重新刮削和编辑；可检查跨格式重复并隔离到 `_trash` |
| 设置 | 同步、音质、歌词 / NFO、通知、性能、高级 YAML 六个分组；未保存状态与粘性保存栏 |
| 全局操作 | 登录状态、立即同步、扫码登录；仅轮询当前需要的数据，后台标签页暂停刷新 |

## 刮削规则与产出

**数据源**：全部来自自建 `ncm-api`（登录态），使用 `/song/detail`（批量）、`/album`（按专辑缓存，每专辑仅请求一次）与 `/lyric`。

| 信息 | FLAC | MP3 | M4A |
|---|---|---|---|
| 标题 / 歌手 / 专辑 / 专辑歌手 | TITLE / ARTIST / ALBUM / ALBUMARTIST | TIT2 / TPE1 / TPE2 / TALB | ©nam / ©ART / aART / ©alb |
| 音轨号 / 碟号 | TRACKNUMBER / DISCNUMBER | TRCK / TPOS | trkn |
| 年份 | DATE | TDRC | ©day |
| 流派 | GENRE | TCON | ©gen |
| 厂牌 | PUBLISHER | TPUB | — |
| 网易云歌曲 ID | NETEASE_ID | TXXX:NETEASE_SONG_ID | freeform |
| 歌词 | LYRICS 帧 | USLT | ©lyr |
| 封面（1500px） | Picture | APIC | covr |

- 三种格式均为**增量更新**，只覆盖本次提供的字段，已有封面 / 歌词保留；标签写入失败不影响歌曲入库，计入「部分未成功」。
- **封面**：专辑封面使用 `?param=1500y1500`，按专辑 ID 缓存，并做 JPEG / PNG 嗅探校验；请求失败计为部分未成功。
- **歌词**：写入同名 `.lrc`（UTF-8）并按开关内嵌；接口失败计为部分未成功，歌曲本身无歌词不告警。
- **NFO**：单曲 nfo 含标题 / 歌手 / 专辑 / 音轨 / 年份 / 流派 / 时长 / `uniqueid netease`，`album.nfo` 另含厂牌 / 发行日期 / 简介 / 曲目列表。
- **失败分级**：整首未入库（无音源 / 试听 / 校验失败）为「下载失败」，已入库但次要项目失败为「部分未成功」，两者分别统计并按通知事件推送。

```
音乐目录/
├── 周杰伦/叶惠美/
│   ├── 01. 以父之名.flac
│   ├── 01. 以父之名.lrc
│   ├── 01. 以父之名.nfo
│   └── album.nfo                # 专辑元数据（流派/厂牌/简介/曲目），封面内嵌在音频里
├── 周杰伦/artist.nfo            # 歌手元数据
├── 我的喜欢的音乐.m3u8           # 每个歌单一个播放列表（相对路径）
└── _trash/                      # mirror 开启时被移除歌曲的暂存
```

四种布局的落位规则见面板「设置 → 下载文件布局」，手动匹配 / 重新刮削 / 编辑后的文件会跟随同一布局自动整理。

## 通知与定时

| 事件 | 触发 | 默认 |
|---|---|---|
| `on_start` | 每轮同步开始 | 关 |
| `on_complete` | 每轮完成（检测完成，无变化也推） | 关 |
| `on_changes` | 有新增 / 升级 / 移除变更 | 开 |
| `on_failed` | 有歌曲下载失败（整首未入库） | 开 |
| `on_partial` | 部分未成功（已入库但 NFO / 封面 / 歌词 / 标签某项失败） | 开 |
| `on_login_expired` | 登录失效需重新扫码 | 开 |
| `on_error` | 轮次内部异常 | 开 |

飞书机器人示例：群设置 → 机器人 → 自定义机器人 → 获取 webhook 地址（可选开启签名校验，密钥填 `secret`），面板「测试飞书通知」会先保存当前配置再发送。

内置 APScheduler 按 cron 调度，面板保存计划即时生效。每轮流程为：登录预检 → 拉取歌单（完整 trackIds）→ 详情与音质权限 → 与状态库 diff → 音质协商 → 批量取流并发下载 → 打标签 / NFO → 重建 m3u8 → 清理 → 按事件通知。已入库且音质无升级的曲目跳过，下载中断的曲目下轮自动重试。

## 常见问题

**启动报 `Pulling ncm-api ... registry-1.docker.io` 解析 / 超时**
Docker Hub 国内不可达，`ncm-api` 镜像拉取失败。配置镜像加速，或在可访问 Docker Hub 的机器上 `docker save` 后传到 NAS 再 `docker load`：

```bash
sudo tee /etc/docker/daemon.json <<'EOF'
{ "registry-mirrors": ["https://docker.1ms.run", "https://docker.m.daocloud.io"] }
EOF
sudo systemctl restart docker
```

**登录后歌单 / 取流报 301**
Cookie 失效，重新扫码，并避免频繁调用登录接口。

**想同步的歌搜不到 / 下载失败**
灰色或下架歌曲无可用音源；确认账号会员状态与该曲音质权限，失败明细在面板「音乐库 / 最近运行」与通知中可见。

**端口被占用**
修改设置中的面板端口（fpk 需同步修改 compose 端口映射）或停用占用程序。

**网络到 GitHub / Docker Hub 不稳定**
fpk 可从 Releases 下载，镜像可配加速，Git 推送可配置代理（`git config --global http.proxy ...`）。

**GHCR 报 `manifest unknown` / `denied`**
GitHub Container Registry 的包首次推送后默认是 Private，需要作者在 `https://github.com/users/<owner>/packages/container/package/<package>/settings` 的 Danger Zone 中改成 Public。Release 工作流在发布前会做匿名拉取校验，包仍为私有时会直接失败并打印设置地址；Releases 同时提供本地构建版 fpk 作为回退。

## 构建与测试

```bash
# 冒烟测试（不依赖网络，mock 全部外部接口，72 项）
cd sync && python -m tests.smoke
```

```
├── docker-compose.yml          # 通用 Docker 部署
├── fpk/                        # fnOS 应用包（manifest / 向导 / 生命周期脚本 / build.sh）
├── sync/
│   ├── Dockerfile              # 同步容器镜像（x86_64 / arm64 自适应）
│   ├── tests/smoke.py          # 冒烟测试
│   └── wyydl/
│       ├── main.py             # 入口：守护（Web + 调度）/ --once
│       ├── syncer.py           # 同步引擎（增量 / 音质协商 / 并发下载 / 刮削 / 整理）
│       ├── api.py              # ncm-api 客户端（限速 / 重试 / 扫码 / 搜索）
│       ├── quality.py          # 音质协商
│       ├── downloader.py       # 流式下载 + MD5 校验
│       ├── tagger.py           # mutagen 标签 / 封面 / 歌词
│       ├── nfo.py              # NFO 元数据生成
│       ├── state.py            # SQLite 状态库
│       ├── notify.py           # 飞书 / Webhook 通知（事件开关）
│       ├── qrlogin.py          # CLI 扫码登录
│       ├── config.py           # 配置与凭证
│       └── web.py + static/    # Web 面板（FastAPI + 单页）
```

## 版本规范

遵循**语义化版本（SemVer）** `主.次.修`：主版本 = 不兼容破坏性变更，次版本 = 向后兼容的新功能，修订 = 向后兼容的缺陷修复，预发布用 `-alpha` / `-beta` / `-rc.N` 且低于正式版。当前版本见 [CHANGELOG.md](CHANGELOG.md)。发版时同步 `fpk/manifest` 与 `sync/wyydl/__init__.py` 的版本号，推送 `v*` 标签即可自动构建发布（CI 校验标签语义化版本与版本一致性）。

## 许可证

本项目基于 [MIT License](LICENSE) 开源（© 2026 Xiameng），并使用以下开源组件：

- [NeteaseCloudMusicApiEnhanced/api-enhanced](https://github.com/NeteaseCloudMusicApiEnhanced/api-enhanced) — 网易云 API 服务
- [mutagen](https://github.com/quodlibet/mutagen) — 音频标签库
- [FastAPI](https://github.com/tiangolo/fastapi) / [APScheduler](https://github.com/agronholm/apscheduler) / [httpx](https://github.com/encode/httpx)

## 统计数据

[![Star History Chart](https://api.star-history.com/svg?repos=XiamengYaro/wyydl&type=Date)](https://www.star-history.com/#XiamengYaro/wyydl&Date)

## 贡献者

[![](https://contrib.rocks/image?repo=XiamengYaro/wyydl)](https://github.com/XiamengYaro/wyydl/graphs/contributors)
