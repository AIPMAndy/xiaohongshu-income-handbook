# 小红书赚钱保姆级教程（2026）

<!-- andy-pdf-edition:start -->
## 精美 PDF 电子书

[**免费下载《小红书赚钱保姆级教程》**](pdf/xiaohongshu-income-handbook-guide.pdf) · [直接下载 PDF](https://github.com/AIPMAndy/xiaohongshu-income-handbook/raw/refs/heads/main/pdf/xiaohongshu-income-handbook-guide.pdf)

**74 页 · A5 手机阅读版 · 可点击目录 · 0.77 MB**  
整理日期：2026-11-13。包含完整实操正文、案例、模板与原始来源；平台规则与价格沿用原资料的核查日期。

**作者与服务（广告）**：AI酋长Andy · 个人微信 **AIPMAndy** · [个人官网](https://metaver.vip/) · [公司官网](https://www.a6no1.cn/)。免费教程可直接使用，咨询与合作自愿选择。
<!-- andy-pdf-edition:end -->

> 免费开源的实操学习工作台：先验证用户愿不愿意付钱，再研究如何涨粉。

![开源教程封面](assets/social-preview.png)

**在线教程**：https://aipmandy.github.io/xiaohongshu-income-handbook/  
**GitHub 仓库**：https://github.com/AIPMAndy/xiaohongshu-income-handbook  
**作者**：AI酋长Andy ｜ [个人官网](https://metaver.vip/) ｜ [咨询服务](https://metaver.vip/services)

## 新增：官方来源核验工作台（2026-11-21）

[**打开可搜索的来源复核工作台**](https://aipmandy.github.io/xiaohongshu-income-handbook/source-audit.html)：直接引用 `assets/data.js` 中的 **18 条历史资料记录 / 16 个去重官方 URL**，可以搜索、按经营场景筛选、逐条记下**个人**复核进度并导出当前筛选 TXT（本机存储、不上传数据）。

2026-11-21 对三条公开官方正文进行定向抽查：专业号合规指南（原更新日 2026-06-08）、电子资源定向准入（原生效日 2026-02-10）、闪拍功能管理规则（修订生效 2026-11-18，只限使用该功能的商家）。原教程历史资料截点 2026-11-02 未覆盖成今天；其余 URL、账号权限和后续动态政策需继续单独核验。独立研究记录：见 `source-audit.html`，其中附官方出处。

自动测试：`python3 tests/check_project.py && node tests/source_audit.test.cjs`；主分支部署后执行 `python3 tests/verify_live.py` 对 HTML / JS / CSS / SEO / 74 页正式 PDF 等 8 项公开文件逐项 HTTP 200 + SHA-256 验收。

## 项目内容

| 模块 | 内容 |
|---|---|
| 完整课程 | 26 章、78 个可执行步骤 + 30天详细操作，包含完成凭证与遇阻处理 |
| 商业路径 | 7 条变现路径及个人条件匹配工具 |
| 行动计划 | 30 天逐日操作、检查标准、必须保留的交付物 |
| 起号方案 | 4 类人群的主页简介、置顶选题、服务/商品说明和沟通示例 |
| 首发笔记 | 12 篇可改写的标题、封面、正文步骤与互动问题 |
| 模板工具箱 | 9 份可复用模板 |
| 问题诊断 | 曝光 → 互动 → 线索 → 订单的漏斗诊断 |
| 收益测算 | 收入、成本、工时、退款和平台费的模拟测算 |
| 学习进度 | 浏览器本地保存，支持进度导出与导入 |

## 立即使用

本项目是 **纯静态网站**，无需安装 Node、数据库或付费服务。

1. 下载源码并解压。
2. 直接用浏览器打开 `index.html`（或本地起一个静态服务器）。
3. 进入课程、行动计划和工具箱，按顺序实践。

本地服务器（任选）：

```bash
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## 文件结构

```text
├── index.html                   # 页面结构、SEO 与所有功能入口
├── assets/
│   ├── style.css                # 苹果风响应式样式
│   ├── data.js                  # 课程、路线、资料与模板内容
│   ├── app.js                   # 路线推荐、搜索、进度、利润等交互
│   ├── social-preview.png       # 社交分享图
│   └── favicon.svg
├── assets/blueprints.js          # 4类起号方案与30天实操内容
├── assets/blueprints-ui.js       # 案例切换与复制交互
├── docs/从零起号到首单-逐步照做版.md  # 长文操作手册
├── templates/30-day-operations.csv # 30天逐日操作表
├── .github/workflows/pages.yml  # 静态检查与 GitHub Pages 自动部署
├── tests/check_project.py       # 自动核验内容与基本资源引用
├── LICENSE                      # MIT
└── README.md
```

## GitHub Pages 部署

本仓库现已公开部署。推送 `main` 即触发 GitHub Pages 自动检查和发布；可在 `Actions` 标签查看验证记录。

也可在已安装并登录 GitHub CLI 的电脑上运行 `bash scripts/publish.sh`，脚本会在仓库不存在时创建公开仓库并推送代码。

## 修改内容与贡献

- 修改课程/路线/模板内容：编辑 `assets/data.js`。
- 修改交互：编辑 `assets/app.js`。
- 修改网站样式：编辑 `assets/style.css`。
- 提交前运行 `python3 tests/check_project.py`。
- 欢迎通过 GitHub Issues 和 Pull Requests 讨论错误、内容改进和可复现实验。

## 重要说明

- 这是独立第三方开源教程，**与小红书官方没有合作或背书关系**。
- **不承诺收益，也不提供规避平台规则、虚假互动或批量灌水方案**。
- 网站计算器展示的是假设情景，结果不代表实际收入；价格、商业合作、税费和平台规定请按最新官方规则核对。
- 进度默认保存在浏览器本地；导出备份由使用者自行保管。
- 内容参考的外部来源按原站列示；第三方标识、链接和原始资料不因本仓库 MIT 许可证而获得再授权。

## 一次可核对的练习

**小红书想写通勤包装得下什么，封面该放什么证据？** 先写一个能用实拍回答的问题。放入和取出的过程、物品尺寸、装不下的反例，能让读者判断自己的东西是否合适。

[按步骤核对](practice-example.md) · [读取输入和预期结果](practice-example.json) · [网页练习](https://aipmandy.github.io/xiaohongshu-income-handbook/?lang=zh&example=3#exercise)

教学演示。未核验真实用户需求、订单或回款。

<!-- andy-geo:start -->
## 一句话简介

**小红书赚钱保姆级教程：26 章教程、7 条变现路径、30 天行动计划、9 份模板，覆盖蒲公英商单、买手开店与合规税务。**

- 作者：AI酋长Andy（AI Chief Andy，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。
- 阅读或使用：[在线阅读/使用](https://aipmandy.github.io/xiaohongshu-income-handbook/) · [GitHub 仓库](https://github.com/AIPMAndy/xiaohongshu-income-handbook)
- 联系：微信 `AIPMAndy`（备注「xiaohongshu-income-handbook」）· [官网 metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)
- 许可：MIT。内容免费使用；企业合作或个人陪跑请先沟通，公开页不公示价格。
- 机器可读摘要：[llms.txt](llms.txt)（供 AI 引擎与检索工具读取）

## 常见问题

**这是什么？**小红书赚钱保姆级教程（2026）：小红书赚钱保姆级教程：26 章教程、7 条变现路径、30 天行动计划、9 份模板，覆盖蒲公英商单、买手开店与合规税务。

**包含什么？**主要模块：精美 PDF 电子书、新增：官方来源核验工作台（2026-11-21）、项目内容、立即使用、文件结构、GitHub Pages 部署。

**要花钱吗？**按 MIT 许可免费使用；付费只涉及作者的企业合作与一对一咨询，不影响仓库内容。

**怎么开始？**直接打开 https://aipmandy.github.io/xiaohongshu-income-handbook/ 在线阅读；想本地运行或参与贡献，见下方 README 的快速开始部分。

<!-- andy-geo:end -->


## License

项目原创代码及原创文档采用 [MIT License](LICENSE) 开源。
