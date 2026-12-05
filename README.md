# 深时 / DEEP

> 一个人用的学委工具：**手机管人，电脑管资料，网页发资料**。
> 不注册、不登录，同学点开就能下。由 ShenFall 自用并持续整理，2026 秋。

![深时图标](app/public/icon-512.png)

[![构建安卓 APK](https://github.com/ShenFall/DEEPlessen/actions/workflows/android.yml/badge.svg)](https://github.com/ShenFall/DEEPlessen/actions/workflows/android.yml)

---

## 现状

| | 形态 | 能做什么 | 状态 |
|---|---|---|---|
| 📱 **手机** | 安卓 APK | 待办、点名（含 Excel 名单导入）、看板；纸白/深夜双主题、离线可用 | 可用，持续打磨 |
| 💻 **电脑** | 浏览器 | 资料整理：分课程、发布快照、导出学生门户、备份 | **资料库 UI 已停用**，改走脚本 |
| 🔗 **同学** | 静态网页 | 搜索（中文/跳字/拼音首字母）、按类型筛选、直接下载 | 已上线（地址不入库） |

三端数据各管各的，没有账号体系：手机自己导名单，电脑管资料，门户只是一堆静态文件加一份索引。

## 同学入口

门户是自托管的静态站，**地址不写在这个仓库里**——公开仓库挂地址等于给资料站做外部导流，顺着 README 就能摸到下载页。

- 阿里云轻量 2C2G + 宝塔 + Nginx，站点根目录 `/www/wwwroot/deep`
- 全站 HTTPS；纯静态页面 + `manifest.json` 索引，**没有后端、没有数据库、没有登录**
- 旧 IP 入口已彻底断开（当日做过 301，后按要求撤销），入口只有新域名
- `robots.txt` 全站 `Disallow: /`，不主动进搜索引擎；真实地址见本地 `local/server.md`

## 它解决什么

收作业与发资料是两件不同的事，硬塞进一个界面就会互相拖累。

- **收作业的难点不在"收齐"**，在于第一个人交的时候就要立刻能用、还不能因为少一个人就重排格子 → 拆成**手机端**：点名 + 待办，课堂上一只手能完成
- **发资料的难点不在"上传"**，在于同学不用注册、点开就能拿到 → 拆成**门户**：静态网页 + 一份索引，传完就能用

所以现在是**两个构建，一份代码**，不是一个大而全的看板。

## 下载

| 想要什么 | 去哪拿 | 国内速度 |
|---|---|---|
| **安卓 App（推荐）** | **https://deep-apk-dv6.pages.dev/** —— 一个按钮直接下载 | 快 |
| 安卓 App（备用） | [Releases · shenshi-latest](https://github.com/ShenFall/DEEPlessen/releases/latest) | 可能超时 |
| 构建日志 | [Actions · 构建安卓 APK](https://github.com/ShenFall/DEEPlessen/actions/workflows/android.yml) | — |

CI 会自动重建并覆盖 `shenshi-latest`；本机打包需要 JDK 17 + Android SDK。

> Debug 包可直接安装，升级时先卸载旧版。

## 资料怎么上线

电脑端那套资料库 UI 已经停用——它会往资料目录写文件，和资源管理器里的手动整理打架。现在只有一条链路：

1. 把文件放进服务器的 `files/<课程>/`
2. 跑 `/root/rebuild.sh` 重建索引

页面完全按 `manifest.json` 渲染，**不跑第 2 步就会出现「显示旧名字、点击 404」**。改完浏览器 Ctrl+F5。

`/root/rebuild.sh` 是服务器上的一个 Python 脚本，扫描 `files/` 生成索引；它放在 `/root/` 而不是网站目录里，避免被公网下载。

> 为什么不再切分 PPT：自托管没有 Cloudflare 的 25 MiB 单文件限制，100 MB 级课件可以整份传。

### 资料库 UI（已停用，代码保留）

- **状态一眼可辨**：分组头显示「已发布 3/8」，每个文件左侧一个点（金=已发布、灰=未发布）
- **发布记录可清理**：只列未下架的，已下架折叠成一行，可逐条删除
- **模糊搜索**：子串 → 跳字 → 扩展名 → 拼音首字母（`kpsp` 能搜到「科普视频」）
- **备份**：导出/导入 JSON，覆盖式恢复

### 还没做的

- 课程命名与批量移动（现在文件都在「未分类」）
- 上传时自动推断课程
- 电脑看板在本机无名单时的空态提示

## 两种构建

一份代码，两个产物，平台由 `--mode` 注入到 `index.html` 的 `data-platform`。

| 命令 | 产物 | 用途 |
|---|---|---|
| `npm run dev:mobile` | 端口 5178 | 手机版：底部三 tab，任意宽度单列 |
| `npm run dev:desk` | 端口 5179 | 桌面版：只有资料库（UI 已停用，仅维护用） |
| `npm run build:mobile` | `dist/` | 打进 APK（Capacitor） |
| `npm run build:desk` | `dist-desk/` | 桌面版静态产物 |

## 快速开始

```bash
git clone https://github.com/ShenFall/DEEPlessen.git
cd DEEPlessen/app
npm install          # .npmrc 已配国内镜像
npm run dev:mobile   # 手机版 → http://127.0.0.1:5178
```

桌面版 `npm run dev:desk` 会请求一个库根目录的读写授权（形如 `I:\DataSystem`），只在维护资料库 UI 时才需要。

## 设计基线

- 品牌：深空蓝 `#0F1620`、归位金 `#D38A43`；纸白 `#F7F4EE` 为白天底色
- 线稿底纹取自个人插画，按大三角裁切、`multiply` 压底；深夜模式反相为白线
- 深时方框内是书法「深」字（来自头像），不是字体渲染
- 工作台（点名/导入）守细线、≤8px 圆角、克制动效
- 门户里有一条**全局** `a{display:flex;min-height:62px;padding:11px 14px}`（给下载行用的），新增独立 `<a>` 时必须重置，否则 `text-align:center` 会失效

## 文档

| 文档 | 内容 |
|---|---|
| [docs/13-status.md](docs/13-status.md) | 当前进度：做到哪、下一步 |
| [docs/35-handover.md](docs/35-handover.md) | 换账号/新会话接手说明（先读这页） |
| [docs/37-domain-migration.md](docs/37-domain-migration.md) | 门户换域名、旧 IP 入口的处理、踩过的坑 |
| [docs/34-server-ops.md](docs/34-server-ops.md) | 自托管门户运维：日常三步、排障对照表 |
| [docs/33-server-setup.md](docs/33-server-setup.md) | 服务器与域名上线手册 |
| [docs/36-personal-site.md](docs/36-personal-site.md) | 个人站 `shenfall.cn`：备案红线与部署 |
| [docs/22-spec-v3.md](docs/22-spec-v3.md) | 主规格书 v3 |
| [docs/29-platform-split.md](docs/29-platform-split.md) | 双端拆分：为什么用构建开关而不是分支 |
| [docs/30-apk-mirror.md](docs/30-apk-mirror.md) | APK 国内分发 |
| [docs/25-publish-guide.md](docs/25-publish-guide.md) | 历史：Cloudflare 时期的三步发布 |
| [docs/32-ppt-split.md](docs/32-ppt-split.md) | 历史：PPT 分册（已废弃，脚本已移除） |
| [docs/decisions/](docs/decisions/) | 架构决策 ADR |

## 怎么讨论

- 每个决定落到 `docs/decisions/NNNN-*.md`，编号递增；改主意不删旧文件，新开一条注明 Supersedes
- 改界面规格时连「为什么」一起改，不只改结果
- 没想清楚的问题堆到 `docs/08-roadmap.md` 的「待决问题」

本仓库可直接推 GitHub；`.workbuddy/`、构建产物、分发的 APK 均已忽略。
