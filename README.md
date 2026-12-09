# 海参.cn 静态站 · 部署与维护指南

> 站点：海参知识科普网（海参百科 / 海参养殖 / 选购指南 / 泡发与食用）
> 结构：纯静态 HTML，无数据库、无后端依赖，任何虚拟主机/云服务器/OSS 均可部署
>
> **每日更新（定时任务）**：每天新增一篇「海参养殖」文章，流程见文末「九、每日文章更新」。

---

## 一、目录结构

```
site/
├── content/          # 文章源文件（Markdown，含 front-matter）
│   ├── *.md          # 44 篇文章 + about/disclaimer 两个单页
├── build.py          # 静态站生成器（Python，无第三方依赖，相对路径适配子路径部署）
├── .github/
│   └── workflows/
│       └── deploy.yml # GitHub Actions：push 到 main 自动构建并部署 GitHub Pages
├── output/           # 生成结果（本地部署时直接用；GitHub Pages 由 CI 自动生成）
│   ├── index.html    # 首页
│   ├── baike.html    # 栏目页：海参百科
│   ├── xuangou.html  # 栏目页：选购指南
│   ├── paofa.html    # 栏目页：泡发与食用
│   ├── about.html / disclaimer.html
│   ├── articles/     # 44 篇文章页
│   ├── css/style.css # 全站样式（响应式，移动端适配）
│   ├── sitemap.xml   # 站点地图（SEO 用）
│   └── robots.txt
└── README.md
```

## 二、本地预览

```bash
cd site/output
python -m http.server 8080
# 浏览器打开 http://localhost:8080
```

## 三、新增/修改文章（两步）

1. 在 `content/` 下新建 `.md` 文件（文件名用拼音 slug），格式：

```markdown
---
title: 文章标题
category: baike        # baike=百科 / xuangou=选购 / paofa=泡发与食用
date: 2026-09-09
description: 一句话摘要（用于列表与 SEO description）
---

## 二级标题

正文支持：**粗体**、列表、> 引用、表格（| 语法）、### 三级标题。
```

2. 重新生成整站：

```bash
python build.py
```

输出会打印文章清单。把新的 `output/` 上传到服务器即可（增量上传改动文件也行，因为文件名稳定）。

## 四、部署方式（任选其一）

| 方式 | 步骤概要 |
| --- | --- |
| **GitHub Pages（当前采用）** | 见下方「GitHub Pages 部署」，push 即自动发布 |
| 云服务器 + 宝塔 | 新建站点 → 把 output/ 内容上传到网站根目录 → 开启 HTTPS |
| 虚拟主机 | FTP 上传 output/ 全部内容到 webroot |
| OSS/COS 静态托管 | 上传 output/ → 开静态网站功能 → 绑定域名 |
| Cloudflare Pages/Vercel | 推送 site/ 到 Git 仓库，构建命令留空，output 目录设为发布目录 |

## 四A、GitHub Pages 部署（⚠️ 重要：实际线上源是 gh-pages 分支）

> **实测纠正（2026-11-28）**：线上 `https://haishen.cn/` 由 GitHub Pages 以
> **legacy 模式从 `gh-pages` 分支**直接提供静态文件（仓库并没有 Actions workflow）。
> 之前误以为配的是 GitHub Actions 从 `main` 构建——那是错的。`main` 与 `gh-pages`
> 是两套独立演化的站点，`gh-pages` 上有百度统计、OG 标签、移动端菜单、价格行情/
> 买海参栏目和 141+ 篇文章，这些 `main` 都没有。**只推 `main` 不会更新线上站点。**

**结论：任何要上线的改动，最终必须落到 `gh-pages` 分支。**

- 线上部署源：`gh-pages` 分支（Settings → Pages → Deploy from a branch → gh-pages / root）
- 自定义域名：`haishen.cn`（根目录 `CNAME`）
- `main` 分支：内容源站（build.py / publish.py / content/ 生成器），**不直接上线**

日常更新流程（加文章）：

```bash
# 方案一（推荐，保留线上全部现有内容）：在 gh-pages 分支增量加文章页 + 导航 + sitemap
#   参考 /tmp/patch_ghpages.py 的做法：以线上文章页为模板重生成，保留百度统计/OG/移动端菜单
# 方案二：本地 publish.py 生成后，把文章页 + 导航 + sitemap 的改动同步到 gh-pages 分支再推送
```

注意事项：

- **不要用 `main` 覆盖 `gh-pages`**，会丢失线上大量独有内容；
- `git push` 到 GitHub 偶发 502，可改用 GitHub REST API 的 Git Data 方式
  （create blob → create tree → create commit → update ref），见 `/tmp/api_push_curl.sh`；
- 更新后务必用 GitHub API 读取 `gh-pages` 上的 `index.html` / `yangzhi.html` 验证导航与栏目页；
- `sitemap.xml`、`llms.txt`、`ai.txt` 需同步更新，方便搜索引擎与 AI 抓取。

## 五、上线前必做清单

- [ ] **替换域名**：`build.py` 顶部的 `SITE["url"]` 改为实际域名（影响 canonical 与 sitemap），改后重新 build
- [ ] **ICP 备案**：国内服务器/解析到国内必须备案（内容站不影响备案，无经营行为无需食品许可）
- [ ] **提交搜索引擎**：到百度搜索资源平台添加站点 + 提交 `sitemap.xml`
- [ ] **HTTPS**：申请免费证书开启，全站 https
- [ ] **统计**：页面底部 footer 前可自行插入统计代码（如百度统计）

## 六、SEO 快速启动建议（配合养站策略）

1. 保持每周 2-3 篇更新频率（新增 md → build → 上传）；
2. 新文章围绕长尾词写（可参考现有选题模式：「XX怎么选」「XX怎么做」「XX原因」）；
3. 同步做百度系内容：百度百科词条、百度知道回答，留自然品牌曝光；
4. 3 个月内不要频繁改站点标题与结构（新站考核期）；
5. 每月记录：收录量、关键词排名、UV——这些是未来出售/出租时的议价数据。

## 七、后续变现衔接

- 交易平台挂牌（阿里云域名/易名/有名网/聚名网）时，直接引用本站流量与收录数据作为增值证明；
- 站点 footer 已预留"关于/免责声明"页，符合内容站规范形象；
- 未来若加广告或电商导购，注意广告法对滋补品宣传的限制（本站内容已按"不宣传功效"口径写作，可放心作为基础）。

---

## 九、每日文章更新（海参养殖栏目）

站点已新增「海参养殖」栏目（`yangzhi.html`），并配置定时任务每天 07:05 更新一篇养殖主题文章。

**发布流程（关键：线上源是 gh-pages 分支，见第四节说明）**：

```bash
# 1. 在 content/ 新建文章 md，category 填 yangzhi，正文末尾加「## 常见问题」小节（3 个问答）
# 2. 运行发布脚本：生成文章页 + FAQPage Schema + 同步 main 分支的导航/首页/sitemap/llms.txt/ai.txt
python3 publish.py content/你的文章-slug.md

# 3. ⚠️ 必须把改动同步到 gh-pages 分支才会上线（推 main 不会上线）：
#    以线上文章页为模板重生成文章页，全站导航加该项（若还没有），更新 yangzhi.html 栏目页 + sitemap，
#    然后推送到 gh-pages 分支（可用 /tmp/api_push_curl.sh 的 Git Data 方式绕过 git push 502）
```

**已上线状态（2026-12-04）**：`gh-pages` 分支已完成全站导航加「海参养殖」、
新建 `yangzhi.html` 栏目页（12 篇文章），已移植 `yangzhi-zhouqi.html`、`beican-nanyang.html`、
`haishen-yumiao.html`、`yangzhi-shuizhi.html`、`yangzhi-binghai-fangzhi.html`、
`yangzhi-siliao-touwei.html`、`yangzhi-midu.html`、`yangzhi-dihai-fangzhi.html` 八篇养殖文章，并同步 sitemap / 首页卡片，线上已生效。

**每日文章记录**：
- 2026-11-27 `yangzhi-zhouqi` 海参养殖周期时间线
- 2026-11-28 `beican-nanyang` 北参南养是怎么回事
- 2026-11-29 `haishen-yumiao` 海参育苗：从受精卵到参苗
- 2026-11-30 `yangzhi-shuizhi` 海参养殖水质指标：水温、盐度、溶氧与pH一表看懂
- 2026-12-01 `yangzhi-binghai-fangzhi` 海参养殖常见病害防治：化皮、肿嘴、吐肠识别与防治
- 2026-12-02 `yangzhi-siliao-touwei` 海参养殖饲料与投喂：饵料配方、投喂量与停喂水温一表看懂
- 2026-12-03 `yangzhi-midu` 海参养殖密度多少合适？池塘、底播、吊笼放养标准一表看懂
- 2026-12-04 `yangzhi-dihai-fangzhi` 海参养殖敌害生物有哪些？海星、蟹类、鱼虾与浒苔防除一表看懂
- 2026-12-05 `yangzhi-miaozhong-toufang` 海参苗种怎么选？选苗标准、投苗时机与"四不放"一表看懂
- 2026-12-06 `yangzhi-yuedong-guanli` 海参养殖冬季怎么管？封冰前、封冰期、化冰期三阶段要点一表看懂
- 2026-12-07 `yangzhi-xiamian-guanli` 海参养殖夏眠期怎么管？水温、遮阴、换水三要点一表看懂
- 2026-12-08 `yangzhi-chunqiu-guanli` 海参养殖春秋季怎么管？促摄食、稳水温、控换水三要点一表看懂
- 2026-12-09 `yangzhi-qingtang` 海参池塘清塘怎么做？晒池消毒步骤与敌敌畏禁用红线一表看懂
- 2026-12-10 `yangzhi-dizhi-gailiang` 海参养殖底质改良怎么做？7天改底周期、材料分类与三个误区一表看懂

**写作口径**：食品科普，不宣传功效；关键数据标注来源与日期；事实/分析/建议分开表述；参考 `content/yangzhi-zhouqi.md` 的格式。

**注意**：根目录 HTML 带 GEO 增强（FAQPage / Organization Schema），**不要直接用 build.py 覆盖根目录**，用 publish.py 增量发布。
