# 37 域名迁移与旧地址跳转

> 2026-12-02。门户访问地址从 `http://<服务器IP>/` 换成 `https://<门户域名>/`，站点根目录没搬。
> 同机个人站 `shenfall.cn`（pm2 / 3000）全程未动。真实 IP、门户域名、端口、面板入口见 `local/server.md`。
> 本文按惯例用 `<服务器IP>` / `<门户域名>` 占位——仓库公开，门户地址不在这里公开，避免被外部顺着摸到下载页。

## 0. 一句话

门户内容**一处没丢**（408 M / 61 个文件，资料 52 个），新域名 HTTPS 已上线并带备案号；旧 IP 已**完全断开**——当日做过一版 301，13:00 按站主要求撤掉，入口只剩新域名。

## 1. 迁移前后

| 项 | 之前 | 现在 |
|---|---|---|
| 门户地址 | `http://<服务器IP>/` | `https://<门户域名>/` |
| 站点根目录 | `/www/wwwroot/deep` | 同左，未搬迁 |
| 索引 | `manifest.json` | 同左，2026-12-01 22:22 重建 |
| 资料量 | 51 个 | 52 个（地科 10 / 高数上 38 / 通知 3 / 答案 1） |
| 旧地址行为 | 掉进宝塔默认站，200 + 404 画面 | 同左（做过 301，13:00 已撤） |

## 2. 旧 IP 那个 404 是怎么来的

删站之后没有任何 server 块认领这个 IP，请求落到宝塔的默认站点：

```
0.default.conf → server_name _ → root /www/wwwroot/default
```

`/www/wwwroot/default/index.html` 是一个 **138 字节、正文写着 nginx 404 文字**的静态文件。所以响应是 **状态码 200 + 404 画面**——很容易误判成「站点还在、页面坏了」或者「目录被清了」。

判断方法：`-I` 看状态码，200 就说明命中了某个静态文件，不是 nginx 的 error_page。

## 3. 这次改了什么

| 文件 | 改动 |
|---|---|
| `/www/wwwroot/deep/index.html` | `<style>` 末尾加 `.foot-icp` 规则；motto「十年饮冰」之后、`.wrap` 内插入 `<footer class="foot-icp">` 备案号 |
| `/www/wwwroot/deep/404.html` | 同上，插在 `</body>` 前 |
| `/www/wwwroot/deep/brand/beian-ga.png` | **12-07 新增**：公安联网备案徽标，36×40 原件，页面上按 13px 高等比缩放 |
| `/www/server/panel/vhost/nginx/47.93.112.252.conf` | 12:21 新建（`listen 80` + `return 301`），**13:00 按站主要求删除**；备份在 `/root/47.93.112.252.conf.bak.20261202` |

备份三份，都别删：

- `*.bak.20261202` —— 加备案号之前的原件（**真正的回滚点**）
- `*.bak.20261202-2` —— 修页脚 CSS 之前
- `/root/backup-deep-20261202/` —— 前两者的副本，放在网站目录外

**没有动**：`<门户域名>.conf`、`shenfall.cn.conf`、`0.default.conf`、pm2 的 `shenfall` 进程、3000 端口、`manifest.json`、`files/` 下任何文件。

## 4. 两个坑，下次别踩

### 4.1 全局 `a{display:flex;min-height:62px}` 会毁掉页脚

门户把每个下载行写成 `<a>`，配套一条**全局**锚点样式：

```css
a{display:flex;align-items:center;gap:12px;min-height:62px;padding:11px 14px;text-decoration:none;color:inherit}
```

页脚链接一旦被它命中：`text-align:center` 完全失效（flex 容器），整行变成 62 px 高、文字贴左。第一版就栽在这里，外网看是「页脚像一条左对齐的列表行」。

解法是把链接还原成行内元素：

```css
.foot-icp a{display:inline;min-height:0;padding:0;gap:0;align-items:baseline;background:transparent;color:inherit;text-decoration:none;border-bottom:1px solid transparent}
```

**规矩**：往这个站点加任何独立 `<a>`，先把 `display / min-height / padding / gap` 重置掉。

### 4.2 别用 `127.0.0.1` 验 Host

机上存在 `server_name 127.0.0.1` 的 server 块，监听 `127.0.0.1:80`。所以

```bash
curl -I -H 'Host: <服务器IP>' http://127.0.0.1/    # ← 会被那个块接走，看到 200，以为 301 没生效
```

**要验公网地址**：`curl -sI http://<服务器IP>/`。

## 5. 旧 IP：先接过一次，然后撤掉

中间有过一版 301。当时的理由：内容已经全搬走，IP 上不留一个文件，只留 294 字节的 `return 301`，把发出去的二维码、群链接、同学收藏夹接住。它不在宝塔「网站」列表里，正因为**它不是一个站点**——没有根目录、没有证书、没有 443、没有独立日志，只有一个 location。

后来站主决定收紧：**不公开地址，也不想留多余入口**。IP 能被猜、能被扫，留一条跳转就等于多一个门，于是 13:00 撤掉。

现状：

- `http://<服务器IP>/` 落回宝塔默认站（`server_name _` → `/www/wwwroot/default`），返回 **200 + 那个 138 字节的 404 文字页**
- `http://<服务器IP>/任意路径` 是 **404**
- 任何路径都不再跳到新域名

要恢复跳转：

```bash
cp -a /root/47.93.112.252.conf.bak.20261202 /www/server/panel/vhost/nginx/47.93.112.252.conf
nginx -t && nginx -s reload
```

## 6. 回滚

```bash
# 撤页脚，回到最早的原件
cd /www/wwwroot/deep
cp -a index.html.bak.20261202 index.html
cp -a 404.html.bak.20261202 404.html
```

旧 IP 那条 301 已在当日删除，要恢复见 §5 末尾三行。页脚与 nginx 互不影响，可以只回滚其一。

12-07 加公安备案后，回滚点变成更新的那一份：

```bash
cd /www/wwwroot/deep
cp -a index.html.bak.20261207 index.html
cp -a 404.html.bak.20261207 404.html
rm -f brand/beian-ga.png
```

## 7. 验收记录

2026-12-02 12:31 实测：

| 项 | 结果 |
|---|---|
| `https://<门户域名>/` | 200，15857 B |
| `https://<门户域名>/404.html` | 200，944 B |
| `http://<服务器IP>/` | 12:31 为 301；13:00 撤后为 200 / 138 B（默认站的 404 文字页） |
| 带路径 | 撤 301 前 `/manifest.json` 跳到域名同路径 200；撤后为 404 |
| 备案号 | index 与 404 各 1 处，`target="_blank" rel="noopener"` |
| 混合内容 | 全站 0 处 `http://`，0 处硬编码 IP |
| 页脚渲染 | 纸白 / 深夜双主题截图核对：居中、12 px、对比度正常 |
| 手机 4G | **待站主实机确认** |

### 7.1 公安联网备案（2026-12-07 追加）

| 项 | 结果 |
|---|---|
| 备案号 | **川公网安备51052202010139号** |
| 徽标 | `/brand/beian-ga.png`，1403 B，200 OK，`content-length: 1403` |
| 页脚 | 徽标 + 公安备案号 ‖ 发丝分隔 ‖ 蜀ICP备号，纸白 / 深夜同一行居中 |
| 覆盖面 | `index.html` 与 `404.html` 各 1 处 |
| 链接 | `https://beian.mps.gov.cn/#/query/webSearch?code=51052202010139`，`target="_blank" rel="noopener noreferrer"` |

**尺寸约定**：徽标**高 13px**（等比，宽约 11.7px），与个人站 `shenfall.cn` 保持一致。

**不跟 80% 透明度的原因**：同一尺寸实测，纸白底上 80% 会把金环红心褪成灰点，徽标失去识别度；深夜底反而正常。所以门户用 100%，个人站若默认主题也是纸白，建议同样提到 100%。这不是合规问题，是可读性问题。

**踩的坑**：这个站有一条全局 `a{display:flex;min-height:62px;padding:11px 14px}`，徽标链接必须走 `.foot-icp a` 的重置，否则又会被拉成 62px 高的左对齐块（同 §4.1）。

**响应式**：`≤470px` 隐藏发丝分隔、间距收成 10px，避免换行后留一根孤立的竖线。

**纯静态改动**，不涉及 nginx，不需要 reload。

### 7.2 图标与分享卡片（2026-12-07 追加）

**症状**：浏览器标签页显示默认灰色地球。原因不是图片缺失，而是 `<head>` 里**一个 `icon` 声明都没有**。

**原图不能直接当 favicon**：`df0f2678-DEEP-010-icon-shen.png` 是 512×512，但书法「深」只占画布 **54%**，四周是暗底和星点。直接缩到 16px 会糊成灰团（已验证）。处理办法：裁到字形包围盒、四周留 14% 呼吸、16/32/48 三档加锐化与 +6% 对比。

| 文件（`/brand/`） | 尺寸 | 用途 |
|---|---|---|
| `favicon.ico` | 16/32/48/64 | 标签页、书签，12097 B |
| `icon-32.png` | 32×32 | 现代浏览器优先用，比 ico 清晰 |
| `icon-192.png` | 192×192 | Android 主屏 / PWA |
| `apple-touch-icon.png` | 180×180 | iOS 添加到主屏 |
| `share.jpg` | 300×300 | 微信/QQ 链接卡片缩略图 |

**微信卡片是三要素，不是一张图**：微信自己排版（顶部域名自动 + 标题 + 描述 + 右侧方形缩略图），我们能控制的是 `<title>`、`<meta name="description">`、`og:image`。所以除图标外单独做了 `share.jpg`。

`<head>` 插入位置：`</title>` 之后。验收：`grep -c 'rel="icon"'` = 3；五个资源均 200 且 content-type 正确（`image/x-icon` / `image/png` / `image/jpeg`）。

**两个缓存坑**：Chrome 的 favicon 缓存很顽固，已打开的标签页不会变，要新开标签或关掉站点全部标签；微信对链接卡片缩略图也有抓取缓存，改完立刻预览可能还是旧的，用 `?v=2` 之类的 query 试。

## 8. 待办

1. **404 页换掉宝塔默认稿**：现在是「Power by 堡塔」外链页，备案号已加、合规没问题，但气质不合。替换时保留文件名 `404.html`，先备份。
2. 验收满意后删掉站点根目录下的 `*.bak.20261202*`（内容是公开页面，不算泄露，但没必要挂着）。
3. 手机 4G 实测：首页打开 + 一次下载。
4. 若哪天又被搜索引擎收录（`site:<门户域名>` 有结果），去站长平台提交删除。

## 9. 给两边智能体的同步提示词

复制下面整段，把 `<服务器IP>` 换成真实地址（见 `local/server.md`）：

```text
【同步】2026-12-02 门户域名迁移已完成，服务器与本机已对齐，后续按这个状态走：

1. 门户新地址 https://<门户域名>/ ，nginx 根目录仍是 /www/wwwroot/deep，没有搬家。
   旧地址 http://<服务器IP>/ 已彻底断开：不跳转、无站点，落回宝塔默认站（200 + 404 文字页）。
   当日 12:21 曾建 vhost/nginx/47.93.112.252.conf 做 301，13:00 按站主要求删除；
   备份在 /root/47.93.112.252.conf.bak.20261202，需要时 cp 回去 + nginx -t + nginx -s reload。
   门户地址不对外公开（站主不想被外部摸到下载页），文档与 README 一律用 <门户域名> 占位。
2. 资料 52 个（地科 10 / 高数上 38 / 通知 3 / 答案 1），408M，manifest 于 12-01 22:22 重建。
   改 files/ 之后仍然必须跑 /root/rebuild.sh，否则显示旧名、点击 404。
3. index.html 与 404.html 已加页脚备案号 蜀ICP备2026076864号（链到 beian.miit.gov.cn）。
   注意该站有一条全局 a{display:flex;min-height:62px;padding:11px 14px}，
   新增任何独立 <a> 都要重置 display/min-height/padding/gap，否则 text-align:center 失效。
4. 同机 shenfall.cn 个人站由 pm2 的 shenfall 进程监听 3000 端口并反代，未改动。
   不要占 3000、不要装 pm2、不要用宝塔「Node 项目」、不要改它的站点配置。
5. 验证基准：curl -I https://<门户域名>/ → 200；
   curl -I http://<服务器IP>/ → 200（默认站的 404 文字页），不再有 Location。
   别用 127.0.0.1 验 Host（机上有 server_name 127.0.0.1 的站点会抢）。
6. 待办：404.html 仍是宝塔默认页（带「Power by 堡塔」外链）待替换；
   站点根目录 *.bak.20261202* 验收后清理；手机 4G 未实测。
7. 变更细节、坑与回滚见 docs/37-domain-migration.md。
```
