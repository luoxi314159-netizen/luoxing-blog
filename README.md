# 网站

- **根目录** = 游戏发布站（《少女终末旅行》同人游戏，灰白废土风）
- **`blog/`** = 个人博客（子网页）

> 2026-12-04：项目准备重做，首页已精简为「标题 + 状态 + 群号 + 同人声明」。
> 原简介 / 特色 / 画面 / 进度 / 更新日志 / 下载六个区块已移除，样式与内容都在 git 历史里
> （`4947b53` 及之前），需要时可整段恢复。博客未受影响。

## 结构

```
（仓库根）
├─ index.html          游戏站首页
├─ assets/style.css    游戏站样式
├─ assets/favicon.svg  站点图标
├─ assets/shots/       游戏截图（放这里后替换占位 div）
├─ downloads/          游戏安装包
├─ robots.txt          含 Sitemap 指向
├─ sitemap.xml         站点地图（中文域名用 punycode）
├─ wrangler.jsonc      Cloudflare 静态托管配置
└─ blog/               博客
   ├─ index.html       文章列表
   ├─ post.html        文章详情（post.html#slug）
   ├─ downloads.html   博客下载页
   ├─ about.html       关于
   ├─ admin.html       站内编辑后台
   ├─ README.md        博客使用说明
   ├─ DEPLOY.md        部署说明
   └─ assets/  downloads/
```

## 菜单关系

- 游戏站顶部菜单 → **博客 ↗** → `blog/index.html`
- 博客各页菜单 → **首页** → `../index.html`

## 部署

整个仓库根即网站，**构建命令留空、输出目录 `/`**。

- 游戏站访问：`https://xn--vust4d76m5mbtx4dx6l.top/`
- 博客访问：`https://xn--vust4d76m5mbtx4dx6l.top/blog/`
- 博客后台：`https://xn--vust4d76m5mbtx4dx6l.top/blog/admin.html`
  - 后台里 **data.js 路径** 填 **`blog/assets/data.js`**
  - 后台入口已从菜单撤下，直接访问该地址并加书签
- 中文域名的 ASCII 形式为 `xn--vust4d76m5mbtx4dx6l.top`，分享/收录一律用这个
- HTTPS 已签发（TrustAsia DV，2027-03-04 到期），`http` 已强制跳转 `https`
- 全站带 `rel=canonical` 指向该域名，`*.workers.dev` 副本不会与它竞争收录
