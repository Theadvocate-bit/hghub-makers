# hghub-makers

把 [vps1986/hghub-clone](https://github.com/vps1986/hghub-clone)（HGhub 复刻：竖屏短剧网页 + 播放解析代理）改造到 **EdgeOne Makers** 上部署。

上游靠**两个常驻 Python 进程 + openssl 命令行**跑在一台服务器上；本仓库改成
**静态前端 + 单个 catch-all 云函数**，全部无状态、无第三方依赖、无需 openssl。

> 产品形态、上游接口、解密协议均来自 [vps1986/hghub-clone](https://github.com/vps1986/hghub-clone)，版权归上游作者。
> 本仓库只做 serverless 适配与工程化整理。

当前版本：**1.3.9**

---

## 1.3.9 修了什么

| 问题 | 位置 | 说明 | 修复 |
|---|---|---|---|
| **上游重定向绕过白名单（SSRF）** | `handler.js` `fetchUpstream` | `redirect: 'follow'` 只校验起始 URL，白名单内的 CDN/上游若 302 到内网或 `169.254.169.254` 元数据地址，会被静默跟随，`hostAllowed` 形同虚设 | 改 `redirect: 'manual'`，逐跳解析 `Location` 并再过一遍白名单（媒体/封面各自用 `MEDIA_*` / `IMG_*`），非 http(s) 或非白名单跳转直接抛错回 502；上限 5 跳防循环 |
| **`ep=0` 校验是死分支** | `handler.js` `handlePlay` | `parseInt(payload.ep ?? 1, 10) \|\| 1` 把 `ep=0` 静默当成 `ep=1`，后面的 `ep<=0` 永远走不到 | 拆成 `rawEp = payload.ep ?? 1` + `parseInt` 后判 `!Number.isFinite(ep) || ep<=0`；`ep=null` 仍走 `??` 缺省为第 1 集 |
| **点击已加载的竖屏画面不会恢复播放** | `app.js` `toggleSlidePlay` | hls.js 走 MSE（`attachMedia`），`video.src` / `currentSrc` 始终为空，旧判断「无 src = 无源」把已就绪的画面误判成未加载，点了重新走一遍 `activateSlide` 重头起播 | 改判 `dataset.ready === '1'`（`attachSlide` 成功后打标）\|\| `currentSrc` \|\| `src` |
| **画质下拉与实际播放不一致** | `app.js` `playEpisode` | 选「高清 HEVC」但这集只有主线时，代码回退播 `main`，下拉框仍停在 `hevc`，用户以为切换没生效 | 抽出 `pickStreamOf` / `pickStreamKey`，回退后把 `#streamSel.value` 同步成实际在播的那一路 |
| **feed「点击重试」可能成死按钮** | `app.js` `loadFeedPage` | 底部重试条把当前 `gen` 存进闭包，若期间 feed 换代（切页/点更新横幅），`loadFeedPage` 开头 `gen !== feed.gen` 直接 return，点了没反应 | 重试条统一走 `data-retry-feed`（`resetFeed` 换新 gen），不再捕获旧 gen |
| **`#feed` 缺失时启动整体崩** | `app.js` `bindGlobal` | `$('#feed')` 未判空就 `addEventListener`，元素不存在时 `init()` 抛错，整个应用起不来 | 两处 feed 监听加 `if (feedBox)` 守卫 |
| **本地预览把未知路径兜成首页** | `server/dev.mjs` `sendStatic` | 所有「无扩展名」路径都回 `index.html`（200 + HTML），`/nope`、`/helth` 这类打错的函数路由在本地看着像 200 正常，和 selftest「未知路径 → 404 JSON」契约矛盾，也正是线上「接口挂了却看到 200」的假象 | 只对首页 `/` 和带 query 的深链 `/?v=&ep=` 回首页，其余未知路径返回 404 |

离线自测由 28 项扩到 **36 项**，新增：`ep` 非法值 / 缺省分组、重定向拦截白名单内主机与循环上限（桩 `fetch`，不联网）、画质回退 key 一致性。

---

## 1.3.8 修了什么

| 问题 | 说明 | 修复 |
|---|---|---|
| **封面空白、视频只有时长播不了** | CDN（`tp*.adjykj.com`）对「非 `huangguoai.com` 的 Origin」返回 **403** 密钥/分片；浏览器从 EdgeOne 域名直连时，清单能拉到（所以有时长），解密密钥和分片被拒。封面密文必须走 `/proxy/img`，代理白名单已覆盖，但默认线路仍是「直连」 | 1）默认播放线路改为**本站代理**；旧 localStorage 的 `direct` 一次性迁到 `proxy` 2）云函数拉上游时统一带官网 `Origin` / `Referer`，避免服务端代取也被拒 3）设置文案标明直连仅官网可用 |

---

## 1.3.7 修了什么

| 问题 | 说明 | 修复 |
|---|---|---|
| **Cloudflare 优选 IP 对 EdgeOne 无意义** | 上游 `hghub-clone` 为 Cloudflare 场景提供了「优选 IP」（`cf.090227.xyz` 电信/联通/移动节点）。本仓库部署在**腾讯 EdgeOne**，这些 IP 既不用于建连，网页端也只是展示/复制，属于误导性功能 | 完整移除：后端 `/api/prefip`、`parsePrefipText` / 缓存 / in-flight 合并；前端「我的」页运营商选择、复制/刷新按钮与相关文案；对应离线/联调测试用例 |

「我的 → 设置」仅保留播放线路切换，并注明本站跑在 EdgeOne、线路 2 走本站云函数中转。

---

## 1.3.6 修了什么

| 问题 | 说明 | 修复 |
|---|---|---|
| **封面 / 密钥 / 分片代理全部 403** | 上游 CDN 再次切换：封面 \`pic.adjykj.com\`、密钥/分片 \`tp*.adjykj.com\`，旧白名单无 \`.adjykj.com\`，\`hostAllowed\` 一律拒绝 | 媒体与图床后缀均增加 \`.adjykj.com\`，并补 \`pic.adjykj.com\` 主机；保留此前全部旧域名兼容 |

优化：

- 优选 IP 解析收紧：每段必须 0–255，拒绝 \`999.x\` / \`256.x\` 这类伪 IP（旧版只做 \`\\d{1,3}\`）。

---

## 1.3.5 修了什么

| 问题 | 说明 | 修复 |
|---|---|---|
| **封面 / 播放代理全部 403** | 上游 CDN 域名已切换：封面 \`pic.qnlycc.cn\`、清单 \`yd-lphu-hls.tjyyjk.cn\`、密钥/分片 \`tp*.qnlycc.cn\`，旧白名单只有 \`.drleao.cn\` / \`.hzjvlo.cn\` 等，\`hostAllowed\` 一律拒绝 | 媒体后缀增加 \`.tjyyjk.cn\`、\`.qnlycc.cn\`；图床增加 \`pic.qnlycc.cn\` 与 \`.qnlycc.cn\` 后缀，保留旧域名兼容 |

---

## 1.3.4 修了什么

| 问题 | 说明 | 修复 |
|---|---|---|
| **详情封面三级兜底失效** | `#dCoverImg` 同时挂了目标级和文档捕获级两个 error 监听，同一事件把 `coverErr` 跑两遍：第一层刚把 src 换成直连地址，第二层立刻换成占位图，中间那级永远试不到 | 删掉目标级监听，只留捕获级（img 带 `data-raw`，捕获级已覆盖） |
| **详情弹窗竞态** | 快速连点两张卡片，先发出的旧请求后返回，把新剧详情整个覆盖（旧标题 + 新 videoId 错位） | `openDetail` 的 then/catch 里校验 `state.videoId === id`，过期响应整体丢弃 |
| **原生 HLS 换源残留监听** | Safari 路径的 `error` 监听只在触发时摘掉；切集后旧监听还在，新源一出错会把**上一集**的地址重新塞回来 | `setPlayerSource` 开头统一摘掉旧监听（`nativeHlsErr`），`destroyPlayer` 一并清理 |
| **评论面板竞态** | 快速切换两部剧的评论，旧响应渲染进新剧的面板 | 渲染前校验 `#commentSheet.dataset.vid` |
| **优选 IP 解析过严** | 正则要求 IP 和 `#` 之间必须有空白，`IP#备注` 格式一行都解析不出，永远「暂无优选 IP」 | 逐行取 `#` 前半段、整段校验 IPv4（`parsePrefipText`），三种行格式都兼容，离线单测锁死 |
| **榜单排名号未转义** | `v.rank` 来自上游，直接拼 HTML | 过 `esc()` |

优化：

- hls.js fatal 的**媒体错误**（解码失败）不再触发「永久切换线路」——先按官方建议 `recoverMediaError()` 自救，只有**网络错误**才值得换线；旧版一次解码失败就把用户写死到代理线路。
- `/api/prefip` 加 in-flight 合并：缓存过期瞬间并发来 N 个请求只拉一次上游（旧版 N×3 次）。

---

## 这次修了什么

### 影响播放的硬伤

| 问题 | 说明 | 修复 |
|---|---|---|
| **代理线路其实不生效** | `/proxy/m3u8` 只转发清单，清单里的 `#EXT-X-KEY` 和分片仍是 `tp*.drleao.cn` 的绝对地址，浏览器拿到后照样直连被墙的 CDN，于是「切到代理线路」只是清单走了一次代理 | 新增 `rewriteManifest()`，把清单内所有 URI（key / 分片 / 嵌套清单 / `EXT-X-MAP`）改写成 `/proxy/{key,ts,m3u8}?url=…`，整条链路留在函数里 |
| 分片不支持 Range | 代理整段下载，播放器无法局部读取/拖动 | 透传 `Range`，回 `206 + Content-Range + Accept-Ranges` |
| 上游超时 → HTML 500 | 前端 `r.json()` 直接抛 `Unexpected token`，用户只看到「加载失败」 | `onRequest` 全包 try/catch，统一返回 JSON + CORS，超时给 504 |
| 分片/清单无缓存头 | 每次起播都重新走一遍函数 | 清单 `no-cache`，分片 `max-age=86400`，封面 `max-age=604800, immutable` |
| 解密失败也当图片返回 | 把密文当 `image/jpeg` 塞回去，浏览器显示破图 | 校验文件头，非图片返回 `415`，让前端走三级兜底 |

### 交互硬伤

| 问题 | 说明 | 修复 |
|---|---|---|
| 榜单点不动 | 榜单条目字段是 `video_id`，前端只读 `id`，`openDetail(NaN)` | 统一用 `vidOf()` 读取（兼容 `id` / `video_id`） |
| **四个榜单全空** | 前端发 `/api/ranks/like\|view\|weekly\|monthly`，上游根本没有这些 slug，一律返回 `{"data":[],"msg":"榜单不存在"}` | 改成上游实际存在的三类：`hot`(热播) / `recommend`(推荐) / `potential`(飙升)；未知 slug 兜底回 `hot`，`RANK_TYPES` 白名单 + 离线测试锁死 |
| **分享链接指向别人站点** | 写死 `https://sp1.45678.eu.org/` | 改为当前站点 `location.origin + pathname` |
| 分享的集数永远是第 1 集 | 分享按钮固定 `ep=1` | 按当前播放集 / 本地进度取 |
| 深链 `ep=1` 不自动播 | 文案说「直接开播」，实际只停在详情 | `ep >= 1` 都直接起播 |
| 一次点击触发 3 次 | 内联 `onclick` + 直接监听 + 文档级委托三处绑定，并发请求互相刷掉（分类点完 0 张卡） | 只保留一个文档级委托，删掉全部内联 `onclick` |
| 详情右侧栏点收藏会顺带播放 | 点事件冒泡到 `#dCover` | 判断 `closest('.detail-rail')`；并修正 rail 自带 `data-fav` 导致的二次切换 |
| 看第 150 集打开详情只显示 1–30 | 选集分段固定从 1 开始 | 分段自动跳到当前集所在区间 |
| 进度写入风暴 | `timeupdate` 里 `%5===0` 会在一秒内连写 4 次 | 4 秒节流 + 暂停/隐藏/卸载时强制落盘 |
| 起播失败永久黑屏 | 取播放地址失败只 catch 掉，没有任何提示 | 卡片上盖「点击重试」覆盖层，分页失败 3 秒自动重试 2 次 |
| 分页竞态 | 旧请求回来把新列表刷空、把 loading 提前置 false | 每次分页一个状态快照 + `gen` 令牌，过期响应直接丢弃 |
| 图片空 `src` | `#dCoverImg src=""` 会再请求一次当前页面 | 无封面时不写 `src` |
| `poster` 与封面重复拉取 | 同一张封面被 `<img>` 和 `video poster` 各拉一次 | 去掉 poster，封面图在视频下层 |
| IntersectionObserver 泄漏 | 每次刷新 feed 都重新 observe，旧节点永不解绑 | 重载时 `disconnect()` 并重建 |
| 已移除的帖子页仍留代码 | 底部导航早没入口，代码还在跑 | 删除 posts 相关视图与请求 |

### 其他完善

- 视觉：底部信息与右侧操作栏改为同一行 flex 底对齐，删掉靠 `getBoundingClientRect` 反复量算的 `alignShare()`。
- 无障碍：图标按钮补 `aria-label` / `aria-pressed`，弹窗 `role="dialog" aria-modal`，`Esc` 逐层关闭，卡片可键盘回车打开，`prefers-reduced-motion` 生效。
- 移动端：浏览器**后退键**先关弹窗而不是退出站点；URL 同步 `?v=&ep=`，可直接分享/刷新恢复。
- 缓存：浏览器 HTTP 缓存接管封面（省掉原来 Cache API + 二次 fetch 的一整套）。
- 配置：版本号、APK 地址、hls.js 兜底 CDN 都收在 `app.js` 顶部常量；hls.js 缺失时按需异步加载，不再靠内联 `<script>`。

---

## 目录结构

```
hghub-makers/
├── index.html                  # 页面结构（无内联脚本/样式）
├── styles.css                  # 样式
├── app.js                      # 前端逻辑（单文件 IIFE，按功能分区）
├── hls.min.js                  # 本地 hls.js
├── favicon.svg
├── cloud-functions/
│   ├── _lib/handler.js         # 全部实现（`_` 前缀 → 不生成路由，供入口 import）
│   ├── api/[[default]].js      # 入口 → /api/*
│   ├── proxy/[[default]].js    # 入口 → /proxy/*
│   └── health.js               # 入口 → /health
├── server/dev.mjs              # 本地预览：静态优先 + 函数路由
├── scripts/
│   ├── selftest.mjs            # 离线单测（不联网）
│   └── livetest.mjs            # 联网联调（真实上游 + CDN）
├── edgeone.json                # outputDirectory / maxDuration / 缓存头
└── package.json
```

> **静态文件必须放在仓库根目录。** Makers 的静态根就是仓库根（`outputDirectory`
> 默认 `.`），没有「`public/` 即静态根」这层约定。早期版本把前端放在 `public/`，
> 结果函数接口全部 200、而 `/app.js`、`/styles.css`、`/` 一律 404 —— 因为
> `cloud-functions/` 是按目录约定识别的，与静态根无关。
> 现在 `edgeone.json` 里显式写了 `"outputDirectory": "."`，避免控制台里残留的
> 输出目录设置再把路径带偏；`server/dev.mjs` 也改成以仓库根为静态根，本地与线上一致。

前端拆成 HTML / CSS / JS 三个文件，`index.html` 从 1585 行降到 300 行左右：
样式和脚本可以分别走 HTTP 缓存，改文案不用重新下载 100KB 内联脚本。

---

## 承接的路由

**Makers 是「文件即路由」**：URL 由 `cloud-functions/` 的目录结构生成，目录前缀不出现在路径里，
`[[default]].js` 是通配。所以每个路由前缀都得有对应入口文件，缺一个整段路径就落到静态兜底
（返回 `index.html`，200 + HTML，看起来「接口挂了」其实函数压根没跑）：

| 入口文件 | 匹配 |
|---|---|
| `cloud-functions/api/[[default]].js` | `/api/*` |
| `cloud-functions/proxy/[[default]].js` | `/proxy/*` |
| `cloud-functions/health.js` | `/health` |
| `cloud-functions/_lib/handler.js` | —（`_` 前缀不生成路由，供上面三个 import） |

> v1.3.1 只写了 `api/[[default]].js`，于是 `/proxy/*` 全部掉进静态兜底：`/proxy/m3u8` 返回
> 14231 字节的 `index.html`、`/proxy/img` 返回 `3c21444f`（`<!DO`）而不是 `ffd8ff`。
> 本地 `server/dev.mjs` 直接调 `onRequest`，反而一切正常 —— 这类「本地绿、线上错」现在由
> `npm test` 里的入口检查兜住（缺入口 / 入口没导出 `onRequest` 直接失败）。

| 路由 | 方法 | 作用 |
|---|---|---|
| `/api/play` | POST / GET | 服务端调上游 playback，返回 HLS 清单地址（上游要求 body 为 `{}`） |
| `/proxy/m3u8` | GET | 拉清单 → **重写内部 URI** → 带 CORS 返回 |
| `/proxy/key` | GET | 拉 AES 密钥并转发 |
| `/proxy/ts` | GET | 拉分片并转发（支持 Range） |
| `/proxy/img` | GET | 拉加密封面 → AES-128-CBC 解密 → 返回真图片（LRU + 浏览器长缓存） |
| `/api/up/*`、`/api/*` | GET/POST | 同源反代到上游 `huangguoai.com`，查询串原样透传 |
| `/health` | GET | 健康检查（版本、运行时长、图片缓存占用） |
| `/`、`/app.js`、`/styles.css`、`/hls.min.js` | GET | 静态托管（不进函数） |

转发类接口只放行白名单域名（`.hzjvlo.cn` / `.drleao.cn` / `.aluxvl.cn` / `huangguoai.com`），
并显式拒绝 `localhost`、`127.*`、`10.*`、`192.168.*`、`172.16–31.*`、`169.254.*` 等内网地址。

---

## 部署

1. 登录 [EdgeOne Makers 控制台](https://console.tencentcloud.com/edgeone/makers)。
2. 新建项目 → 从 Git 仓库导入 → 选本仓库。
3. 构建配置：**构建命令留空，输出目录填 `.`**（`edgeone.json` 里也已经声明了，
   控制台留空即可；如果控制台被手动改成 `public` / `dist`，会覆盖不生效导致静态 404）。
4. `cloud-functions/` 会自动识别为函数目录，不需要额外配置。
5. 部署完成后访问分配的域名，先按这张清单自查一遍（**重点看 content-type 和返回体**，
   静态兜底会把任何未命中路由的请求变成 `200 + index.html`，光看状态码会被骗）：

```bash
D=https://你的域名
curl -sI $D/          | head -1                              # 200，text/html
curl -sI $D/app.js    | grep -i content-type                 # text/javascript
curl -s  $D/health                                            # {"status":"ok","version":"1.3.9",...}
curl -sI $D/api/videos?page=1 | grep -i content-type          # application/json
curl -s  "$D/proxy/m3u8?url=<清单地址>" | head -c 7            # 必须是 #EXTM3U
curl -sI "$D/proxy/img?url=<封面地址>" | grep -i content-type  # image/jpeg
```

最后两条如果拿到 `<!DOCTYPE` / `text/html`，说明 `/proxy/*` 没进函数 —— 检查
`cloud-functions/proxy/[[default]].js` 是否存在、是否导出了 `onRequest`。

> 若某次构建报错提示 `_lib/handler.js` 无法解析（不同运行时对相对 import 的支持不同），
> 降级方案：把 `_lib/handler.js` 的内容整段复制进 `proxy/[[default]].js` 与
> `health.js`（`api/[[default]].js` 同样处理），即回到「每个入口各自自包含」。
> 功能等价，只是要同步改三份。

CLI：

```bash
npm i -g edgeone
edgeone login
edgeone pages deploy
```

---

## 本地开发

```bash
npm run preview      # http://localhost:8787（PORT=8788 可改端口）
npm test             # 离线单测：清单重写 / 白名单 / 解密 / 路由契约 / 入口检查 / 榜单标签 / ep 校验 / 重定向白名单 / 画质回退，36 项
npm run test:live    # 联网联调：真实上游 + CDN，13 项
```

`npm test` 不联网、秒级返回，适合每次改完就跑。
`npm run test:live` 会真实拉一次清单、密钥、分片和封面（约 2–3MB），用于确认上游接口没变。

---

## 关键技术点

**为什么要重写 m3u8**：代理存在的意义就是「浏览器连不上 CDN 时也能播」。只转发清单
不重写 URI，浏览器解析清单后仍会去连 `tp2.drleao.cn`——代理等于白做。重写后所有请求
都回到同源 `/proxy/*`，由函数代取，签名参数原样保留。

**为什么封面要在服务端解密**：上游图床下发的「封面」不是图片，而是一串 AES 密文
（没有 JPEG/PNG 文件头），浏览器当 `<img src>` 永远显示不出来。上游协议公开
（`crypto-image-protocol.js`）：AES-128-CBC、无填充、key/iv 写死。原项目用 `openssl enc`
子进程，serverless 不允许起子进程，这里换 `node:crypto` 的
`createDecipheriv('aes-128-cbc', …)` + `setAutoPadding(false)`，解出 `ffd8ff` 真 JPEG。

**两个服务为什么能合并**：8080 播放代理和 8081 Web 反代都是纯转发 + 解密，无状态、
互不依赖（8081 原本只是把 `/proxy/*` 再转发给 8080）。合并成一个 catch-all 后少一跳内网转发。

**前端为什么只用一套事件绑定**：内联 `onclick` + `addEventListener` + 文档级委托三套并存时，
同一次点击会跑 2–3 次，`loadCats()` 并发的结果互相覆盖，表现就是「点了没反应」。
现在只有一个委托入口，`data-*` 决定行为。

---

## 已知限制

- 上游 `playback` 返回的 `cdn.authKey`（`x-cdn-auth`）目前不需要也能取到清单/分片；如某天
  CDN 开始强制校验，需要在 `handleMedia` 里补这个请求头。
- 分类 25/26/27 在上游当前是空的（只有 24 有内容），前端会显示「该分类暂无内容」。
- 榜单接口只返回前 20 名且不支持翻页；且**只有三类**（`hot` 热播榜 / `recommend` 推荐榜 /
  `potential` 飙升榜，和官网 `/ranks/*` 的 pill tabs 一致）。没有点赞榜、播放榜、周榜、月榜 ——
  这些 slug 上游直接回「榜单不存在」，所以页面上也不该出现；条目里的 `metrics.like` /
  `metrics.play` 只是单条附带数据，不能当榜单维度用。
- 本地账号仅存在 `localStorage`，不参与任何服务端校验，用途是记录收藏/历史归属。
- 静态根是仓库根，所以 `package.json`、`README.md`、`scripts/`、`server/` 这些开发期文件
  在线上也能被直接下载（不含任何凭证）。介意的话可以加一步 `buildCommand` 把白名单文件
  拷到 `dist/` 再令 `outputDirectory: "dist"`，但那时要重新确认 `cloud-functions/` 是否
  仍在仓库根被识别 —— 现阶段优先保证「能跑通」，故保持根目录直出。

---

## 许可与致谢

- 前端形态、解析逻辑、产品设计全部来自 [vps1986/hghub-clone](https://github.com/vps1986/hghub-clone)。
- 本仓库仅做 EdgeOne Makers 的 serverless 适配与工程整理。
- 数据与播放源来自上游 `huangguoai.com`，仅供学习研究，请勿用于商业用途。
