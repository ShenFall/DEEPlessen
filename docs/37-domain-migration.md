# 37 域名迁移与旧地址跳转

> 2026-12-02。门户访问地址从 `http://<服务器IP>/` 换成 `https://deeptime.shenfall.cn/`，站点根目录没搬。
> 同机个人站 `shenfall.cn`（pm2 / 3000）全程未动。真实 IP、端口、面板入口见 `local/server.md`。

## 0. 一句话

门户内容**一处没丢**（408 M / 61 个文件，资料 52 个），新域名 HTTPS 已上线并带备案号；旧 IP 上不再有任何页面，只留一条 301 把老链接接住。

## 1. 迁移前后

| 项 | 之前 | 现在 |
|---|---|---|
| 门户地址 | `http://<服务器IP>/` | `https://deeptime.shenfall.cn/` |
| 站点根目录 | `/www/wwwroot/deep` | 同左，未搬迁 |
| 索引 | `manifest.json` | 同左，2026-12-01 22:22 重建 |
| 资料量 | 51 个 | 52 个（地科 10 / 高数上 38 / 通知 3 / 答案 1） |
| 旧地址行为 | 掉进宝塔默认站，200 + 404 画面 | 301 → 新域名，保留路径 |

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
| `/www/server/panel/vhost/nginx/47.93.112.252.conf` | 新建：`listen 80` + `server_name <服务器IP>` + `return 301 https://deeptime.shenfall.cn$request_uri` |

备份三份，都别删：

- `*.bak.20261202` —— 加备案号之前的原件（**真正的回滚点**）
- `*.bak.20261202-2` —— 修页脚 CSS 之前
- `/root/backup-deep-20261202/` —— 前两者的副本，放在网站目录外

**没有动**：`deeptime.shenfall.cn.conf`、`shenfall.cn.conf`、`0.default.conf`、pm2 的 `shenfall` 进程、3000 端口、`manifest.json`、`files/` 下任何文件。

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

## 5. 「弃用」到底弃的是什么

弃用的是**内容**：IP 上现在一个页面、一个资料文件都没有，根目录都没配。

保留的是**地址的接线**：一条 294 字节的 `return 301`，零成本，作用是把已经发出去的二维码、群链接、同学收藏夹接住。

它不出现在宝塔「网站」列表里，正因为**它不是一个站点**——没有根目录、没有证书、没有 443、没有独立日志，只有一个 location。

真要彻底断掉：

```bash
rm -f /www/server/panel/vhost/nginx/47.93.112.252.conf
nginx -t && nginx -s reload
```

代价是老链接直接 404。

## 6. 回滚

```bash
# 撤页脚，回到最早的原件
cd /www/wwwroot/deep
cp -a index.html.bak.20261202 index.html
cp -a 404.html.bak.20261202 404.html

# 撤 301（先删配置，再测，再 reload）
rm -f /www/server/panel/vhost/nginx/47.93.112.252.conf
nginx -t && nginx -s reload
```

两者互不影响，可以只回滚其一。

## 7. 验收记录

2026-12-02 12:31 实测：

| 项 | 结果 |
|---|---|
| `https://deeptime.shenfall.cn/` | 200，15857 B |
| `https://deeptime.shenfall.cn/404.html` | 200，944 B |
| `http://<服务器IP>/` | 301，`Location: https://deeptime.shenfall.cn/` |
| 带路径跳转 | `/manifest.json` → `https://deeptime.shenfall.cn/manifest.json`，200 |
| 备案号 | index 与 404 各 1 处，`target="_blank" rel="noopener"` |
| 混合内容 | 全站 0 处 `http://`，0 处硬编码 IP |
| 页脚渲染 | 纸白 / 深夜双主题截图核对：居中、12 px、对比度正常 |
| 手机 4G | **待站主实机确认** |

## 8. 待办

1. **404 页换掉宝塔默认稿**：现在是「Power by 堡塔」外链页，备案号已加、合规没问题，但气质不合。替换时保留文件名 `404.html`，先备份。
2. 验收满意后删掉站点根目录下的 `*.bak.20261202*`（内容是公开页面，不算泄露，但没必要挂着）。
3. 手机 4G 实测：首页打开 + 一次下载。
4. `docs/35-handover.md` 里仍有「IP 访问 / course 子域名」的旧描述，按需同步。

## 9. 给两边智能体的同步提示词

复制下面整段，把 `<服务器IP>` 换成真实地址（见 `local/server.md`）：

```text
【同步】2026-12-02 门户域名迁移已完成，服务器与本机已对齐，后续按这个状态走：

1. 门户新地址 https://deeptime.shenfall.cn/ ，nginx 根目录仍是 /www/wwwroot/deep，没有搬家。
   旧地址 http://<服务器IP>/ 改为 301 → 新域名（保留路径），配置在
   /www/server/panel/vhost/nginx/47.93.112.252.conf，只 listen 80，无证书、无强制 HTTPS。
2. 资料 52 个（地科 10 / 高数上 38 / 通知 3 / 答案 1），408M，manifest 于 12-01 22:22 重建。
   改 files/ 之后仍然必须跑 /root/rebuild.sh，否则显示旧名、点击 404。
3. index.html 与 404.html 已加页脚备案号 蜀ICP备2026076864号（链到 beian.miit.gov.cn）。
   注意该站有一条全局 a{display:flex;min-height:62px;padding:11px 14px}，
   新增任何独立 <a> 都要重置 display/min-height/padding/gap，否则 text-align:center 失效。
4. 同机 shenfall.cn 个人站由 pm2 的 shenfall 进程监听 3000 端口并反代，未改动。
   不要占 3000、不要装 pm2、不要用宝塔「Node 项目」、不要改它的站点配置。
5. 验证基准：curl -I https://deeptime.shenfall.cn/ → 200；
   curl -I http://<服务器IP>/ → 301 且带 Location。
   验 301 不要用 127.0.0.1（机上有 server_name 127.0.0.1 的站点会抢）。
6. 待办：404.html 仍是宝塔默认页（带「Power by 堡塔」外链）待替换；
   站点根目录 *.bak.20261202* 验收后清理；手机 4G 未实测。
7. 变更细节、坑与回滚见 docs/37-domain-migration.md。
```
