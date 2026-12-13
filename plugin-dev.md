# 电影插件开发文档（movie-plugin/2）

> **读者**：AI 编程工具 / 开发者。你只需要产出**一个 `.js` 文件**，用户导入即可用。
> **不要内置任何站点**：插件由用户主动导入，本项目不带任何默认插件。
> 本文所有接口、字段、限制与 `common/api/movie/runtime/*` 的实现逐条对齐，照抄即可跑通。

---

## 0. 三十秒版本

```js
// 一个文件，一次调用，两种协议二选一
TJMoviePlugin({
  meta: { schema: 'movie-plugin/2', id: 'my-site', name: '我的站点', protocol: 'cms', base: 'https://api.example.com' }
})
```

上面这个 5 行文件就是一个**完整可用**的 CMS 插件：六个方法全部由框架预设提供。
只有当站点不是标准苹果 CMS 时，才需要走 `custom` 协议自己写方法。

---

## 1. 三条铁律

| # | 规则 | 违反后果 |
| --- | --- | --- |
| 1 | 只能调用**一次** `TJMoviePlugin({...})`，它是宿主注入的注册函数 | 报「TJMoviePlugin 只能调用一次」/「没有调用 TJMoviePlugin」 |
| 2 | **禁止** `require` / `module` / `exports` / `import` / `export` / `eval` / `new Function` | 静态校验直接拒绝，插件无法导入 |
| 3 | 解析规则（选择器、正则、接口路径、签名算法）**全部写在插件里**，框架对站点零知识 | 不违反也能跑，但违背分层约定 |

除此之外都是普通 JS：`async/await`、`class`、正则、`JSON`、`Math`、`Date`、`Promise`、`TextDecoder`、`setTimeout` 都能用。
文件上限 **512 KB**（按 UTF-8 字节算，不是字符数；大段中文 / emoji 按字符数会绕过上限）。

---

## 2. 选协议：只要回答一个问题

> **站点的接口是不是苹果 CMS V10（`api.php/provide/vod`）那一套 JSON？**

- **是** → `protocol: 'cms'`。只写 `meta`，六方法全免。接口路径/参数名/响应结构和标准不一样的，用 `meta.config` 覆盖（见 §3.2），**也不要写方法**。
- **否**（自建 API、需要签名、只能解析网页）→ `protocol: 'custom'`。自己实现方法，至少实现 `search` 或 `categoryList` 之一。

判断方法：浏览器打开 `https://站点域名/api.php/provide/vod/?ac=list`，返回 `{"code":1,"class":[...]}` 这类 JSON 就是 CMS。

---

## 3. 协议 A：`cms`

### 3.1 最小插件（真的够了）

```js
TJMoviePlugin({
  meta: {
    schema: 'movie-plugin/2',
    id: 'jszy',                        // 唯一 id，字母数字开头，2-64 位，可含 - _ .
    name: '厂长资源',                   // 显示名
    protocol: 'cms',
    base: 'https://jszyapi.com',       // 接口根地址，必须是 http(s) 完整地址
    version: '1.0.0',
    description: '标准苹果CMS采集接口'
  }
})
```

`base` 可以写到 `api.php` 结尾（`https://x.com/api.php/provide/vod/`），框架检测到就不会重复拼接。

### 3.2 非标准 CMS：用 `meta.config` 覆盖，别写方法

```js
TJMoviePlugin({
  meta: {
    schema: 'movie-plugin/2',
    id: 'other-cms',
    name: '某采集站',
    protocol: 'cms',
    base: 'https://www.example.com',
    request: {
      headers: { 'User-Agent': 'Mozilla/5.0 (iPhone; CPU iPhone OS 16_0 like Mac OS X)' },
      timeout: 15000,      // 单请求超时，默认 20000
      minInterval: 300     // 相邻请求最小间隔毫秒，默认 0；防封用
    },
    config: {
      apiPath: '/api.php/provide/vod/atom.xml',   // 接口路径，默认 /api.php/provide/vod/
      params: { type: 'type_id', keyword: 'wd' },  // 分类参数名 / 搜索参数名
      response: {
        list: 'data.list',        // 列表在响应里的路径，支持 a.b[0].c
        categories: 'data.class', // 分类数组路径
        code: 'code',             // 业务码字段
        okCode: 200,              // 业务码为多少算成功，默认 1
        pagecount: 'data.pagecount' // 总页数字段（判断 hasMore）
      }
    }
  }
})
```

| 键 | 默认值 | 说明 |
| --- | --- | --- |
| `apiPath` | `/api.php/provide/vod/` | `base` 已含 `api.php` 时忽略 |
| `params.type` | `t` | 分类筛选参数名 |
| `params.keyword` | `wd` | 搜索参数名 |
| `response.list` | `list` | 列表路径 |
| `response.categories` | `class` | 分类数组路径 |
| `response.code` | `code` | 业务码字段 |
| `response.okCode` | `1` | 成功业务码 |
| `response.pagecount` | `pagecount` | 总页数字段 |

### 3.3 预设替你做的事（了解即可）

| 步骤 | 请求 | 说明 |
| --- | --- | --- |
| 分类清单 | `?ac=list` | 返回一级分类，`type_pid` 非 0 的挂成 `children` |
| 分类内容 | `?ac=detail&t=分类id&pg=页码` | **不传 `t` 即全站最新**（首页「最新」用的就是这个） |
| 搜索 | `?ac=detail&wd=关键词&pg=页码` | |
| 详情 | `?ac=detail&ids=影片id` | 结果缓存 5 分钟 |
| 分集 | 复用详情 | 解析 `vod_play_from` / `vod_play_url`，**所有集一次给全，都带地址** |
| 播放地址 | 复用详情 | 点集零额外请求 |

播放列表解析规则（框架已实现，无需你处理）：
`vod_play_from` 用 `$$$` 分线路；`vod_play_url` 用 `$$$` 对齐线路、`#` 分集、每集用**最后一个** `$` 分「标题$地址」；非视频扩展名（`.m3u8/.mp4` 等之外）的地址会被过滤掉。

### 3.4 CMS 插件自检清单

- [ ] `base` 打开 `?ac=list` 有 `code:1`
- [ ] `id` 全小写无空格
- [ ] 没有多写方法（写了也不会用，只会让你以为生效了）
- [ ] 导入后「试运行」六步全绿

---

## 4. 协议 B：`custom`

### 4.1 骨架

```js
TJMoviePlugin({
  meta: { schema: 'movie-plugin/2', id: 'demo', name: '演示站', protocol: 'custom', base: 'https://www.example.com' },

  // 六个方法，按需实现；不实现的入口在 UI 里自动隐藏，不报错
  async categories(ctx) {},
  async categoryList(ctx, { categoryId, page }) {},
  async search(ctx, { keyword, page }) {},
  async detail(ctx, { id }) {},
  async episodes(ctx, { id, line }) {},
  async playUrl(ctx, { id, index, episodeId, line }) {}
})
```

**最低要求**：`search` 与 `categoryList` 至少有一个（否则导入就被拒）。
**推荐**：六个全写，体验完整（能搜、能浏览、能看详情、能选集）。

### 4.2 六个方法的输入输出

所有方法都是 `async (ctx, args) => result`，抛异常即失败（异常信息会显示在试运行面板）。

#### `categories(ctx)` → `Category[]`

```js
async categories(ctx) {
  // 最简单：写死
  return ['电影', '电视剧', '动漫']
  // 带 id 的写法（id 会原样传给 categoryList）
  return [
    { id: '1', name: '电影' },
    { id: '2', name: '电视剧', children: [{ id: '21', name: '国产剧' }, { id: '22', name: '美剧' }] }
  ]
}
```

- 一级分类可选 `children`。**当父分类接口返回空时**（很常见），页面会在选中一级后再显示一行子分类，用户点子分类才真正取内容。所以父分类该给 `children` 就给。
- 也可以在 `meta.categories` 里静态声明（数组，元素同上），效果等价。

#### `categoryList(ctx, { categoryId, page })` → `{ list: Movie[], hasMore: boolean }`

```js
async categoryList(ctx, { categoryId, page = 1 }) {
  const html = await ctx.http.get(`/list/${categoryId || 'all'}/page/${page}`)
  const doc = ctx.dom.load(html)
  if (!doc) throw new Error('当前环境不支持 HTML 解析')
  const list = ctx.dom.all(doc, '.video-item').map(el => ({
    id: ctx.dom.attr(el, 'a', 'href').match(/\/detail\/(\d+)\.html/)?.[1] || '',
    title: ctx.dom.text(ctx.dom.one(el, 'a.title')),
    poster: ctx.dom.attr(el, 'img', 'data-original|src'),
    year: (ctx.dom.text(el).match(/(20\d\d)/) || [])[1] || '',
    remarks: ctx.dom.text(ctx.dom.one(el, '.note'))
  }))
  return { list, hasMore: list.length >= 20 }
}
```

- **也可以直接返回数组**（`hasMore` 视为 `false`）。
- `categoryId` 可能是空（首页「最新」）；`page` 从 1 开始。
- 每条 `Movie` 至少要有 `id` + `title`，否则列表点不开。

#### `search(ctx, { keyword, page })` → `{ list, hasMore }`

同 `categoryList`。关键词记得编码：`encodeURIComponent(keyword)`。

#### `detail(ctx, { id })` → `Movie`

```js
async detail(ctx, { id }) {
  const html = await ctx.http.get(`/detail/${id}.html`)
  const doc = ctx.dom.load(html)
  return {
    id,
    title: ctx.dom.text(ctx.dom.one(doc, 'h1')),
    poster: ctx.dom.attr(doc, '.cover img', 'src'),
    year: '2026',
    area: '中国大陆',
    typeName: '剧情片',
    genres: ['剧情', '悬疑'],
    cast: ['演员甲', '演员乙'],
    director: ['导演丙'],
    rating: '8.6',
    remarks: '更新至 12 集',
    description: ctx.dom.text(ctx.dom.one(doc, '.intro'))
  }
}
```

**详情会先被列表数据兜底**：用户点卡片时页面已用列表里的字段渲染，`detail()` 慢一点不会白屏，只是补全。

#### `episodes(ctx, { id, line })` → `{ total, list, lines }`

这是**多集体验的关键**，两种写法按站点能力选：

**(a) 一次能拿到全部集地址**（接口直给）→ 全部给 `url`，点集秒播：

```js
async episodes(ctx, { id }) {
  const data = await ctx.http.json(`/api/detail?id=${id}`)
  const list = data.episodes.map((e, i) => ({ index: i + 1, title: e.name, url: e.url }))
  return { total: list.length, list, lines: [{ id: '0', name: '默认线路', total: list.length }] }
}
```

**(b) 只能拿到总集数 / 每集必须单独取**（百集、上千集、需要逐集解密）→ **只给 `total` 和骨架，`url` 全部留空**：

```js
async episodes(ctx, { id, line = 0 }) {
  const doc = ctx.dom.load(await ctx.http.get(`/detail/${id}.html`))
  const nodes = ctx.dom.all(doc, '#playlist li a')
  // 只回总数 + 每集的 episodeId，地址留给 playUrl 一集一集取
  const list = nodes.map((el, i) => ({
    index: i + 1,
    title: ctx.dom.text(el),
    episodeId: ctx.dom.attr(el, 'href')      // 只给标识，不给地址
  }))
  return { total: list.length, list, lines: [{ id: '0', name: '默认线路', total: list.length }] }
}
```

框架收到 `total` 后会把 `1..total` 全部渲染成「待取」虚线格；用户点哪一集就只调一次 `playUrl({ index })`，取到即缓存并在后台预取下一集。**不要试图一次请求所有集地址**，会卡死且触发预算上限。

- `line` 是线路下标（0 起）。多线路时 `lines` 的 `id` 请用可回传的字符串，页面会把 `line` 下标传回来。
- 一集都没有、但有唯一播放地址时，可以 `return { total: 0, list: [] }`，并在 `detail()` 里返回 `playSources: [{ name:'默认', episodes:[{index:1,title:'正片',url:'...'}] }]` 或直接在 `playUrl()` 里给第一条。

#### `playUrl(ctx, { id, index, episodeId, line })` → `string`

返回**可直接播放的地址**（`.m3u8` / `.mp4` 直链优先）。这里就是放解密、拼签名、二次请求的地方。

```js
async playUrl(ctx, { id, index, episodeId }) {
  const key = `url:${id}:${index}`
  const cached = ctx.cache.get(key)
  if (cached) return cached

  const page = await ctx.http.get(episodeId)                  // 播放页
  const encrypted = ctx.dom.regex(page, /var\s+url\s*=\s*'([^']+)'/)
  const url = await decrypt(ctx, encrypted)                   // 自己的解密逻辑
  ctx.cache.set(key, url, 20 * 60 * 1000)                     // 20 分钟后失效
  return url
}
```

- 拿不到地址请 **`throw new Error('这一集没有可用地址')`**，页面会把这一集标成失败格（红色 + `!`），点一下就是重试。
- 返回空串等同失败。
- 返回的地址必须是 `http(s)` 开头；非视频直链（分享页）页面会照样交给播放器试一次，但通常会失败，**能拿直链就拿直链**。

#### `playHeaders(ctx, { url })` → `object`（可选）

播放器要用的 HTTP 请求头。**不实现也有默认值**，绝大多数插件不需要写：

| 协议 | 默认行为 |
| --- | --- |
| `cms` | 站点 Referer（`meta.config.playReferer` 可覆盖）+ `meta.request.headers` + cookie jar |
| `custom` | 同上（`loader` 给的兜底实现，Referer 取 `meta.base` 的 origin） |

什么时候必须自己写：播放地址在**另一个域名**、且要求精确 Referer 路径（`https://站/dramas/{id}/`），或者要额外签名头。

```js
async playHeaders(ctx, { url }) {
  return ctx.http.snapshot({
    Referer: 'https://v.example.com/dramas/' + id,   // 精确路径
    Origin: 'https://v.example.com',
    'X-Play-Token': await getToken(ctx)              // 站点自有的签名头
  }, url)                                            // 第二参数传播放地址：只带该 host 的 cookie
}
```

- 返回值里的 `Cookie` 不用自己拼：`snapshot()` 会把当前 jar 里的 cookie 带上（**jar 跨方法共享**，`playUrl` 那次种下的 cookie，到了取头时还在）。
- `snapshot()` 会自动丢掉 `Accept` / `Content-Type` / `Sec-Fetch-*`：这些是「接口/页面」用的头，带到 CDN 分片请求上容易被判异常（`Accept: application/json` 请求 m3u8 会拿到 406）。
- 播放链路：`resolvePlayUrl()` → `getPlayHeaders()` → 先设头再设地址，APP 走原生 `video` 的 `header`，桌面 m3u8 走 hls.js 桥接 loader、mp4 走主进程 `webRequest` 注入。

### 4.3 `Movie` 字段规范

| 字段 | 类型 | 必要性 | 说明 |
| --- | --- | --- | --- |
| `id` | string | **必填** | 详情 / 分集 / 播放都靠它回传 |
| `title` | string | **必填** | 缺省显示「未知影视」 |
| `poster` | string | 强烈建议 | 图片地址，`http://` 会自动升 `https://` |
| `year` | string | 建议 | 列表副标题第一段 |
| `area` / `typeName` | string | 建议 | 列表副标题第二段 |
| `remarks` | string | 建议 | 如「更新至 30 集」，会抽成角标 |
| `rating` | string | 可选 | 有评分时角标显示 `★ 8.6`，优先于集数 |
| `genres` | string[] | 可选 | 详情页标签，最多显示 4 个 |
| `cast` / `director` | string[] | 可选 | 详情页「主演」行 |
| `description` | string | 可选 | 详情简介，超 60 字折叠 |
| `playSources` | array | 可选 | 见下；列表页一般不给 |
| `raw` | any | 可选 | 原始数据，框架不解析，调试用 |

`playSources` 结构（一次给全地址时用）：

```js
playSources: [
  { name: '线路一', total: 12, episodes: [{ index: 1, title: '第1集', url: 'https://.../1.m3u8' }] }
]
```

### 4.4 分集字段规范

`list[]` 每项：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `index` | number | 集号，从 1 开始；缺省按数组顺序 |
| `title` | string | 集标题，缺省显示集号 |
| `url` | string | 有地址就填（点集秒播），没有就留空 |
| `episodeId` | string | 站点侧标识，`playUrl()` 里原样收回 |

`lines[]` 每项：`{ id, name, total }`，`id` 建议用字符串下标。

---

## 5. `ctx` 参考手册

插件**只能**看到 `ctx`。拿不到 `window` / `document` / `uni` / `fetch` / `electronAPI`（被沙箱遮蔽，`typeof` 取到 `undefined`）。

### 5.1 `ctx.http`

```js
await ctx.http.get(url, options)            // → 响应文本（string）
await ctx.http.post(url, data, options)     // → 响应文本
await ctx.http.json(url, options)           // → 解析后的对象（自动容错 JSONP/BOM）
await ctx.http.get(url, { raw: true })      // → { status, headers, text }
await ctx.http.get(url, { binary: true })   // → 原始字节的 base64（图片 / 字体）
await ctx.http.get(url, { binary: true, raw: true })  // → { status, headers, base64 }
ctx.http.snapshot(extra, url?)              // → 给播放器用的请求头（UA/Referer/Origin/Cookie）
                                            //   url = 播放地址；传了只带该 host 的 cookie，不传按 meta.base 取
```

- `url` 支持相对路径，自动拼 `meta.base`；`//cdn.x.com/a` 会自动补 `https:`。
- 自动维护**每插件独立 cookie jar**（登录态、防爬校验用得上）；jar 由 runtime 持有，**跨方法共享**，`search → detail → playUrl → playHeaders` 是同一个会话。jar **按 domain/path 分桶**：A 域种下的会话 cookie 不会被带到 B 域 CDN。**请求头 / Cookie 的完整规则（三层优先级、手动种 cookie、snapshot 导出给播放器）见 §5.1.1**。
- `options`：`{ headers, data, method, timeout, raw, binary }`。
- 合并顺序：`meta.request.headers` < 单次 `headers`。
- POST 的 `data` 是对象时由底层按 JSON 发；要发 `x-www-form-urlencoded` 请自己 `encodeURIComponent` 拼成字符串并带 `Content-Type`（本项目 http 层按 content-type 决定编码）。
- **`binary: true` 是取图片的唯一正确姿势**：不带它走的是文本通道，底层按 `utf8` 解码，JPEG/PNG 字节会被替换成 `U+FFFD`，拿回来再解密、再拼 base64 都是烂的。防盗链图同样走这条，`headers` 里带 `Referer` / `Cookie` 就行（`<image src>` 自己发请求，带不了这些头）。

### 5.1.1 请求头与 Cookie（完整规则）

请求头 / Cookie 有**两套语境**：给「取数据的请求」（`ctx.http.get/post/json`）设头，和给「播放器」 export 头（`playHeaders` → `ctx.http.snapshot`）。两者共用一份插件配置与同一个 cookie jar，但规则不同，别混。

**一、给取数据请求设头——三层来源，优先级从低到高**

| 来源 | 写法 | 作用范围 |
| --- | --- | --- |
| 插件全局头 | `meta.request.headers`（写在 meta 里） | 该插件**所有**请求 |
| 单次覆盖 | `ctx.http.get(url, { headers: {...} })` | 仅这一次 |
| Cookie 自动注入 | jar 按当前 URL 的 host/path 生成 | 仅当上面两层**都没**显式给 `Cookie` 头时 |

```js
TJMoviePlugin({
  meta: {
    // ... id / name / protocol / base
    request: {
      headers: {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/120 Safari/537.36',
        'Referer': 'https://www.example.com/',
        'X-Api-Key': '站点要求的固定头'        // 全局头，每次请求都带
      },
      timeout: 15000,                          // 单请求超时，默认 20000（受方法 20 秒预算约束）
      minInterval: 300                         // 相邻请求最小间隔，防封
    }
  },
  async search(ctx, { keyword }) {
    // 单次 headers 覆盖全局同名头；这里把 Referer 改成本次请求的来源页
    return ctx.http.json('/api/search?wd=' + encodeURIComponent(keyword), {
      headers: { Referer: 'https://www.example.com/search' }
    })
  }
})
```

- 同名头**单次覆盖全局**，匹配**大小写不敏感**（`cookie` 与 `Cookie` 视为同一个头）；底层还会按小写去重，别同时写 `Content-Type` / `content-type`。
- **显式传 `Cookie` 头 = 替换，不是合并**：一旦单次 `headers` 里给了 `Cookie`（任意大小写），jar 的自动 cookie 这次就**不再注入**。要手动带就一次写全：`{ headers: { Cookie: 'a=1; b=2' } }`。
- POST 的 `data` 是对象按 JSON 发；要 `x-www-form-urlencoded` 自己拼串并显式给 `Content-Type`（见 §7）。

**二、Cookie——自动 jar 为主，手动为辅**

- **自动收集**：响应的 `Set-Cookie` 自动进 jar（大小写不敏感；`Expires` 里的逗号不会误切；值本身为空或写成 `deleted` / `expired` 会删掉该项）。**注意：jar 不解析 `Expires` / `Max-Age` 过期时间，cookie 不会自动到期**，只在切换 / 重建插件实例时清空——需要短时效的 token 请在插件里自己管。jar 由 runtime 持有，`search → detail → playUrl → playHeaders` **跨方法共享**。
- **按域 / 路径分桶**：`Domain` 属性支持子域（`.example.com` 匹配 `cdn.example.com`），`Path` 做前缀匹配。**A 域种下的会话 cookie 不会被带到 B 域 CDN**，不会串号。
- **手动种的两种写法**：
  - 推荐让它自动来：`await ctx.http.get('/')` 打一次首页，jar 就有了，后续请求不用管。
  - 显式指定：`ctx.http.get(url, { headers: { Cookie: 'token=abc; uid=123' } })`——注意这会绕过本次的自动 jar 注入（见上），只带写出来的这些。
- 老插件零改动：不传 `url` 给 `snapshot()` 时按 `meta.base` 取 cookie。

**三、给播放器 export 头——`playHeaders` / `snapshot(extra, url)`**

播放器（APP 原生 video / 桌面 hls.js / webRequest）拿不到 jar，由 `ctx.http.snapshot(extra, url)` 统一导出一份**静态头**：

```js
async playHeaders(ctx, { url }) {
  const id = ctx.cache.get('currentId') || ''          // 自己的上下文：detail() 里可先存一份
  return ctx.http.snapshot({
    Referer: 'https://v.example.com/dramas/' + id,   // 自定义头，覆盖全局同名
    Origin: 'https://v.example.com'
  }, url)                                            // 传播放地址 → 只带匹配该 host/path 的 cookie
}
```

- 合并 `meta.request.headers` + `extra`，同名 `extra` 覆盖。
- **自动丢弃** `Accept / Content-Type / Content-Length / Sec-Fetch-*`：这些是接口 / 页面头，带到 CDN 分片上容易被判异常（`Accept: application/json` 请求 m3u8 会拿 406）。
- 自动附上 jar 里**匹配 `url` 的 host/path** 的 cookie；不传 `url` 按 `meta.base`（兼容旧插件）。`extra` 里若已显式给 `Cookie`，则直接用它、不再注入 jar 的。
- 不实现 `playHeaders` 也有默认实现（见 §4.2），绝大多数插件不用写。

> **排错口诀**：播放器 403/406 先看 Referer 对不对、cookie 带没带到（在 `playHeaders` 里 `ctx.log()` 打印 `snapshot()` 的返回值核对）；列表接口 401/302 多半是没先打首页种 cookie，补一次 `await ctx.http.get('/')`。

---

### 5.2 `ctx.dom` —— 通用 HTML 工具（不是站点规则）

| 调用 | 返回 |
| --- | --- |
| `ctx.dom.load(html)` | 文档对象；**极旧 WebView 返回 `null`**，此时请回退正则 |
| `ctx.dom.all(root, 'a.item')` | 元素数组；选择器非法返回 `[]` |
| `ctx.dom.one(root, 'h1')` | 元素或 `null` |
| `ctx.dom.text(el)` | 文本（压空白、去首尾） |
| `ctx.dom.attr(el, 'href\|data-src')` | `\|` 分隔多候选，返回首个非空 |
| `ctx.dom.attr(root, 'a.title', 'href')` | 等价：先选元素再取属性 |
| `ctx.dom.html(el)` | `innerHTML` |
| `ctx.dom.regex(text, /re/, 1)` | 正则捕获组；组号可传数组取首个非空 |

**不用它也行**：`ctx.http.get()` 回来就是字符串，直接跑正则完全合法。

### 5.3 `ctx.util`

| 调用 | 说明 |
| --- | --- |
| `ctx.util.pick(obj, 'data.list[0].name')` | 按路径取值，`\|` 多候选取首个非空 |
| `ctx.util.abs('/a/b.jpg')` | 相对转绝对（按 `base`） |
| `ctx.util.int('共 24 集', 0)` | 抽整数 → `24` |
| `ctx.util.text('<p>你好</p>')` | 去标签、解实体 |
| `ctx.util.split('甲,乙/丙')` | 分隔成数组（支持 `,` `，` `/` `、`） |
| `ctx.util.movie({...})` / `ctx.util.stub(index, title, url, episodeId)` | 按规范造对象 |
| `ctx.util.hash(str, 'md5'\|'sha1'\|'sha256')` | **只做十六进制摘要**，给不了 HMAC、给不了 Base64；签名接口自己实现（见 §7.1） |
| `ctx.util.dataUri(base64, mime?)` | base64 转 `data:image/...;base64,...`；`mime` 省略时按文件头自猜（站点常年给错扩展名）；空值返回 `''` |
| `ctx.util.imageMime(base64)` | 只猜 MIME 不拼前缀 |

### 5.4 `ctx.cache` / `ctx.log` / `ctx.plugin`

```js
ctx.cache.get(key)                 // 无则 undefined
ctx.cache.set(key, value, ttlMs)   // ttl 上限 30 分钟；0 = 不过期
ctx.cache.del(key); ctx.cache.clear()

ctx.log('...')                     // 打印到试运行面板，正式运行时不打扰用户

ctx.plugin  // { id, name, version, protocol, base }
```

`ctx.cache` **跨方法共享**，典型用法：`detail()` 存影片、`episodes()` 存目录、`playUrl()` 存单集地址，避免同一页反复打接口。

---

## 6. 沙箱限制（务必在设计阶段避开）

| 限制 | 值 | 触犯表现 |
| --- | --- | --- |
| 单次方法调用请求数 | **30 次** | `超出请求预算` |
| 单次方法调用时长 | **20 秒** | `xxx 超时（>20000ms）` |
| 文件大小 | 512 KB（UTF-8 字节） | 导入被拒 |
| 禁用的全局 | `DOMParser` / `Node` / `Element` / `HTMLElement` / `CustomEvent` / `MutationObserver` | `typeof` 为 `undefined` |
| 禁用的写法 | `require` `module.` `exports.` `import` `export` `eval` `new Function` | 静态校验拒绝导入 |

**所以**：HTML 解析必须走 `ctx.dom`（它内部才用真实 DOMParser）；一次 `playUrl()` 里不要串十几个请求；分集不要图省事一次取全。

---

## 7. 反爬怎么做（都在插件里）

| 手段 | 写法 |
| --- | --- |
| 伪装 UA / Referer | `meta.request.headers`，或单次 `{ headers }`（优先级与大小写规则见 §5.1.1） |
| 控制频率 | `meta.request.minInterval: 500` |
| 需要先拿 cookie | 先 `await ctx.http.get('/')` 一次，jar 自动带上，后续请求不用管（手动种 / 分域规则见 §5.1.1） |
| 需要签名 / 时间戳 | `ctx.util.hash` + 自己拼参数 |
| 响应是加密串 | 拿文本自己解（Base64 用 `atob` 或自写表；AES 可用沙箱已放行的 `Uint8Array/DataView` + 自写实现） |
| 需要 POST + JSON | `ctx.http.post(url, JSON.stringify(payload), { headers: { 'Content-Type': 'application/json' } })` |
| 图片防盗链 / 图片字节加密 | `ctx.http.get(pic, { binary: true, headers: { Referer } })` → 解密 → `ctx.util.dataUri(b64)` 塞进 `poster`（见 §7.2） |
| 只能走网页 | `ctx.dom.load(html)` 解析，或直接正则 |
| 需要真实浏览器渲染 | **不支持**。插件没有浏览器，遇到强制 JS 渲染的站点请放弃或用其接口 |

**不做**：验证码、登录、付费内容的绕过。

### 7.2 加密 / 防盗链图片

`<image src>` 由系统自己发请求，带不了 `Referer`、`Cookie`、签名头；图片字节被加密时更没法解。**唯一做法是插件自己取字节，转成 `data:` URI 交给 `poster`**。

```js
/** 取图 → data URI；失败返回 ''，卡片/播放器会回退占位图 */
async function pic(ctx, url) {
	if (!url) return ''
	try {
		const b64 = await ctx.http.get(url, {
			binary: true,                                          // 关键：原始字节，别走文本通道
			headers: { Referer: ctx.plugin.base + '/' }             // 防盗链站点的通行证
		})
		return ctx.util.dataUri(b64)                             // MIME 按文件头自动判
	} catch (e) {
		return ''
	}
}
```

要点：

- **`binary: true` 不能省**。不加它底层按 `utf8` 解码，JPEG 字节被换成 `U+FFFD`，之后怎么解都是烂的。
- 图片**字节**加密（AES / XOR / 改文件头）也在插件里解：沙箱放行了 `atob` / `btoa` / `Uint8Array` / `DataView` / `TextDecoder`，纯 JS 实现 AES-CBC/CTR 与手写 HMAC 是同一类活。解完的字节用 `btoa` 拼回 base64（大数据要分段，别 `String.fromCharCode.apply` 一把梭，会爆栈）。
- **别在 `categoryList()` / `search()` 里逐条拉图**。单次方法预算 **30 请求 / 20 秒**，30 条列表 + 30 张图必超；一张 300KB 的图 base64 后约 400KB，30 张就是 12MB 常驻内存。列表优先用站点直链原图，只对详情页大图 / 首屏 hero 这类少量图做转换（一次方法内控制在 3~5 张）。
- 转换结果可以放 `ctx.cache.set('pic:' + url, uri, 10 * 60 * 1000)` 复用，同一插件实例内不重复取。

### 7.1 签名 / 令牌类接口（HMAC 实战）

有些站点每个请求都要带签名头，裸调直接返回「安全校验失败」。这类站点的通用套路：

| 环节 | 做法 |
| --- | --- |
| 取令牌 | 单独一个接口（常常换个域名），返回 `token` + 一次性 `verify_info`，有效期一小时左右 |
| 算签名 | 把固定的参数按**规定顺序**拼成 query 串 → `HMAC-SHA1` → `Base64` → `encodeURIComponent` |
| 放请求头 | 签名头 + 令牌 + 每请求必变的 `timestamp` / `nonce` 一起发 |
| 复用令牌 | 存放在**插件顶层变量**里（不要放 `ctx.cache`，它按方法调用重建上下文），过期前复用 |

三个必须知道的坑：

1. **`ctx.util.hash` 不够用**。它只给十六进制摘要，没有 HMAC、没有 Base64。沙箱里也不能用 `crypto`。要么放弃这个站点，要么在插件的顶层函数里自己实现 SHA-1 / HMAC / Base64（纯 JS 各二三十行，只用 `Math` 与位运算，沙箱完全放行）。
2. **签名里的 action 通常只放路径，不能带 query**。把 `?user_type=` 拼进 action 会稳定失败，而把 query 只放在 URL 上就正常——这个错很容易看错方向，先怀疑它。
3. **请求体一般不参与签名**。所以 POST 的筛选参数可以随意加、随意改，不用重算签名；只有 query 串进签名。

自查顺序：① 令牌接口能单独调通 → ② 一个无参 GET 能通 → ③ 再试带 query 的 GET → ④ 最后 POST。

---

## 8. 开发与调试流程

1. **本地写文件**：`my-site.js`（UTF-8，纯 JS）。
2. **导入**：电影首页 → 右上角齿轮 → 「粘贴代码」/「本地文件」/「网络地址」三选一 → 点「导入并试运行」。
3. **看试运行面板**：6 步逐条给结果与耗时，失败会停在那一步并给原因：
   `categories → categoryList → search → detail → episodes → playUrl`
4. **失败定位**：用 `ctx.log()` 打中间值；面板里只显示最后一条失败的 `message`，所以**报错文案要能自解释**，例如
   `throw new Error('列表页选择器 .video-item 命中 0 个，疑似结构变更')`。
5. **改完再导入**：同 `id` 会**覆盖升级**，无需先删除；`enabled` 状态和测试记录会刷新。
6. **导出备份**：插件卡「导出」把源码复制到剪贴板。

### 试运行各步的判定标准（照此自测）

| 步骤 | 通过条件 |
| --- | --- |
| `categories` | 返回至少 1 个一级分类 |
| `categoryList` | 第一个分类（有子分类则取第一个子分类）第 1 页有内容 |
| `search` | 用上一步第一条影片标题前 6 个字搜索，有结果 |
| `detail` | 返回的 `title` 非空 |
| `episodes` | `total > 0` 或 `list` 非空 |
| `playUrl` | 首集拿到 `http(s)` 开头的地址；多集时**末集也要拿到**（首集免费、后面才加密的站点只验首集会假绿） |

---

## 9. 两份可复制模板

### 9.1 CMS（最省事）

```js
TJMoviePlugin({
  meta: {
    schema: 'movie-plugin/2',
    id: 'jszy',
    name: '厂长资源',
    protocol: 'cms',
    base: 'https://jszyapi.com',
    version: '1.0.0',
    description: '标准苹果CMS采集接口，零方法'
  }
})
```

### 9.2 custom：接口搜索 + 单独取播放地址（爬取，逐集取）

```js
TJMoviePlugin({
  meta: {
    schema: 'movie-plugin/2',
    id: 'demo-crawl',
    name: '演示爬取站',
    protocol: 'custom',
    base: 'https://www.example.com',
    request: {
      headers: {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120 Safari/537.36',
        'Referer': 'https://www.example.com/'
      },
      timeout: 15000,
      minInterval: 400
    }
  },

  async categories() {
    return [
      { id: 'movie', name: '电影' },
      { id: 'tv', name: '电视剧', children: [{ id: 'tv-cn', name: '国产剧' }, { id: 'tv-us', name: '美剧' }] }
    ]
  },

  async categoryList(ctx, { categoryId, page = 1 }) {
    const html = await ctx.http.get(`/vodshow/${categoryId || 'all'}--------${page}---.html`)
    const doc = ctx.dom.load(html)
    const rows = doc ? ctx.dom.all(doc, '.module-item') : []
    const list = rows.map(el => {
      const href = ctx.dom.attr(el, 'a', 'href')
      return {
        id: (href.match(/\/voddetail\/(\d+)\.html/) || [])[1] || href,
        title: ctx.dom.attr(el, 'a', 'title') || ctx.dom.text(el),
        poster: ctx.dom.attr(el, 'img', 'data-original|src'),
        remarks: ctx.dom.text(ctx.dom.one(el, '.module-item-note'))
      }
    })
    return { list, hasMore: list.length > 0 }
  },

  async search(ctx, { keyword, page = 1 }) {
    const html = await ctx.http.get(`/vodsearch/-------------.html?wd=${encodeURIComponent(keyword)}&page=${page}`)
    const doc = ctx.dom.load(html)
    const rows = doc ? ctx.dom.all(doc, '.module-search-item') : []
    const list = rows.map(el => {
      const href = ctx.dom.attr(el, 'a', 'href')
      return {
        id: (href.match(/\/voddetail\/(\d+)\.html/) || [])[1] || href,
        title: ctx.dom.attr(el, 'a', 'title') || ctx.dom.text(el),
        poster: ctx.dom.attr(el, 'img', 'data-original|src')
      }
    })
    return { list, hasMore: list.length > 0 }
  },

  async detail(ctx, { id }) {
    const html = await ctx.http.get(`/voddetail/${id}.html`)
    const doc = ctx.dom.load(html)
    if (!doc) throw new Error('无法解析详情页（DOM 不可用）')
    return {
      id,
      title: ctx.dom.text(ctx.dom.one(doc, 'h1')),
      poster: ctx.dom.attr(doc, '.module-item-pic img', 'data-original|src'),
      year: (ctx.dom.text(doc).match(/(20\d\d)/) || [])[1] || '',
      typeName: ctx.dom.text(ctx.dom.one(doc, '.module-info-tag-link')),
      description: ctx.dom.text(ctx.dom.one(doc, '.module-info-introduction')),
      genres: ctx.dom.all(doc, '.module-info-tag-link').map(el => ctx.dom.text(el)).slice(0, 4)
    }
  },

  // 只回总数与每集标识：地址逐集取
  async episodes(ctx, { id }) {
    const html = await ctx.http.get(`/voddetail/${id}.html`)
    const doc = ctx.dom.load(html)
    const nodes = doc ? ctx.dom.all(doc, '.module-play-list a') : []
    const list = nodes.map((el, i) => ({
      index: i + 1,
      title: ctx.dom.text(el) || String(i + 1),
      episodeId: ctx.dom.attr(el, 'href')
    }))
    if (!list.length) throw new Error('没有解析到播放列表（选择器可能变了）')
    return { total: list.length, list, lines: [{ id: '0', name: '默认线路', total: list.length }] }
  },

  async playUrl(ctx, { id, index, episodeId }) {
    const key = `url:${id}:${index}`
    const hit = ctx.cache.get(key)
    if (hit) return hit

    if (!episodeId) throw new Error('缺少播放页地址')
    const page = await ctx.http.get(episodeId, { headers: { Referer: ctx.plugin.base } })
    // 情况一：页面里直接有 m3u8
    const direct = ctx.dom.regex(page, /"(https?:\/\/[^"]+\.m3u8[^"]*)"/, 1)
    if (direct) {
      const url = direct.replace(/\\\//g, '/')
      ctx.cache.set(key, url, 15 * 60 * 1000)
      return url
    }
    // 情况二：播放页里有 player_aaaa 配置，需要再解一次
    const enc = ctx.dom.regex(page, /player_[a-z]*\s*=\s*(\{[\s\S]*?\})\s*<\/script>/)
    if (!enc) throw new Error('播放页里没有找到地址配置（可能被加密或需登录）')
    const conf = JSON.parse(enc)
    const url = ctx.util.abs(conf.url)
    if (!/^https?:/i.test(url)) throw new Error('解析出的地址不是 http(s)：' + url)
    ctx.cache.set(key, url, 15 * 60 * 1000)
    return url
  }
})
```

---

## 10. 常见错误对照表

| 面板报错 | 原因 | 改法 |
| --- | --- | --- |
| `插件没有调用 TJMoviePlugin({...})` | 忘了调用，或写成了 `module.exports = {...}` | 顶层直接调一次 `TJMoviePlugin({...})` |
| `TJMoviePlugin 只能调用一次` | 文件里调了两次 | 合并成一个对象 |
| `插件 id 不合法` | 带了大写以外的非法字符 / 太短 | 小写字母数字 + `-` `_` `.`，至少 2 位 |
| `base 必须是 http(s) 开头的完整地址` | 少了协议或写成相对路径 | `https://域名` |
| `custom 插件必须实现 search 或 categoryList 至少一个` | 只写了 detail/playUrl | 补一个搜索或分类入口 |
| `不支持的插件规范版本` | `schema` 写错 | 必须是 `movie-plugin/2` |
| `当前环境禁止执行动态脚本` | iOS 旧 WebView 禁 `new Function` | 换端测试，或改用 CMS 接口 |
| `xxx 超时（>20000ms）` | 方法里请求太多 / 站点太慢 | 减少请求，用 `ctx.cache` 复用 |
| `超出请求预算` | 单次调用超过 30 个请求 | 拆分到 `episodes` / `playUrl` |
| 分类页空但没报错 | 父分类接口返回 0 条 | `categories()` 给 `children` |
| 每集点开很慢 | `episodes()` 里请求了每一集 | 只回 `total` + `episodeId`，地址放 `playUrl()` |

---

## 11. 发布与分享

插件就是一个 `.js` 文件，三种分发方式都由用户侧完成：

- **网络地址**：把文件放到任意静态托管（GitHub Raw / Gitee Raw / 自己的服务器），给直链。导入时会带上 `Content-Type` 无关的纯文本，**地址必须是 `http(s)` 且返回原始 JS**（不要用会包 HTML 的预览页）。
- **本地文件**：桌面端弹系统文件框；APP 端请用粘贴。
- **粘贴代码**：全平台可用。

同 `id` 重复导入 = 升级覆盖，用户已有配置不受影响。
