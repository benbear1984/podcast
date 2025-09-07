# 极简播客站点 + RSS 模板（GitHub Pages）

这是一个不依赖后台的 **纯静态播客** 模板。你把本仓库上传到 GitHub，开启 Pages 后，
就能获得一个网页主页（`index.html`）和一个可订阅的 RSS 源（`feed.xml`）。

---

## 一、你需要准备

1. 一段 MP3 音频：重命名为 `audio/episode-001.mp3`（大小建议 < 100MB）。
2. 一张封面图：本模板已自带 `assets/cover.png`，你也可以替换。建议至少 1400x1400 像素。
3. 修改 `index.html` 和 `feed.xml` 里的占位符。

占位符示例（请全文搜索替换）：
- `{{PODCAST_TITLE}}` 节目名
- `{{PODCAST_SUBTITLE}}` 简短副标题
- `{{PODCAST_DESCRIPTION}}`/`{{PODCAST_LONG_DESCRIPTION}}` 简介
- `{{AUTHOR_NAME}}` / `{{AUTHOR_EMAIL}}`
- `{{SITE_URL}}`（上线后形如 `https://YOUR_USERNAME.github.io/YOUR_REPO`）
- `{{EP1_TITLE}}`/`{{EP1_SUMMARY}}`/`{{EP1_DATE}}`
- `{{EP1_DURATION}}`（例如 `12:34`）
- `{{EP1_FILESIZE_BYTES}}`（音频文件字节数，macOS 终端用 `stat -f%z audio/episode-001.mp3` 获取）
- `{{EP1_GUID}}`（任意唯一字符串，可用 UUID 生成网站或自己随意写一个不重复的值）
- `{{EP1_PUBDATE}}`（RFC 2822 格式，例如 `Mon, 10 Mar 2025 10:00:00 +0000`）
- `{{YEAR}}` 当前年份

---

## 二、把站点发布到 GitHub Pages

1. 注册/登录 GitHub，新建仓库（例如 `my-podcast`）。
2. 把本模板所有文件上传到仓库 **根目录**（不要放子文件夹里）。
3. 进入仓库 **Settings → Pages**：
   - Source 选择 **Deploy from a branch**
   - Branch 选择 `main`，文件夹选择 `/ (root)`，保存。
4. 稍等一会，访问 `https://YOUR_USERNAME.github.io/YOUR_REPO/` 就能看到首页；
   RSS 地址为：`https://YOUR_USERNAME.github.io/YOUR_REPO/feed.xml`。

> 注意：如果你的音频文件超过 100MB，GitHub 会限制。可以改为：
> - 把音频传到 **GitHub Releases**（单个文件可 > 100MB），复制直链；
> - 或者传到 **Cloudflare R2 / S3 / 又拍云 / 七牛** 等对象存储，设置公开访问，然后把 `enclosure url` 改为那个直链。

---

## 三、发布新的一期

1. 把新音频上传到 `audio/episode-002.mp3`；
2. 在 `feed.xml` 里 **复制一个 `<item>...</item>`**，修改：标题、摘要、时长、文件大小、日期、GUID、音频 URL；
3. （可选）在 `index.html` 的“最近更新”区域，增加一条列表项；
4. 提交到 GitHub，等待 Pages 自动部署即可。

---

## 四、如何被订阅

- 直接把你的 RSS 地址发给朋友（或放在公众号/简介里）：
  `https://YOUR_USERNAME.github.io/YOUR_REPO/feed.xml`
- 很多播客 App 可以直接添加自定义 RSS 订阅。
- 你也可以稍后考虑把这个 RSS 提交到各大平台（Apple/Spotify），但请自行确认内容合规。

---

## 五、合规提示（重要）

- 避免完整朗读 **仍在版权期内** 的现代作家作品；
- 采用 **片段+评论/解读** 的方式更稳妥；
- 背景音乐请使用可商用/免版权曲库，并在简介中标注来源。

祝创作顺利！