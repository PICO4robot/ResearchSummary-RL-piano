# 机器人弹钢琴：现状、可复现代码、数据许可与硬件现实

一份关于机器人弹钢琴的公开调研报告，中文正文，纯静态 HTML/CSS，无构建步骤。

在线版本：<https://pico4robot.github.io/ResearchSummary-RL-piano/>

## 这份报告是什么

- 汇总 M1 收录的 27 篇中引用的 22 篇学术/实验室工作、17 个公开仓库、16 个数据集与臂/手/踏板的价格量级。
- 每条都带复现状态（代码已发布 / 代码桩 / 仅论文 / 商业 / 已归档）或置信度。
- 保留负面结论：没有公开的真机钢琴演示数据集，主指标会抬高分数，真机几乎没有学习型系统踩踏板（PianoTalk 的 IoT 单踏板是唯一例外），
  多数机器人指尖比琴键宽，许可几乎全是非商用。
- 附一节 Diana 7 + Wuji Hand 2 的接口与钢琴适配判断，基于官方手册、图纸与实测数字。

## 结构

```text
index.html                 单页报告（全部章节）
styles.css                 手写样式，响应式，深色/浅色，打印样式
assets/                    三张第三方产品渲染（见 NOTICE）
NOTICE                     第三方图片出处与权利人
LICENSE                    CC BY-NC-SA 4.0（正文与页面）
.github/workflows/pages.yml  GitHub Pages 静态部署，无构建
```

## 本地预览

直接用浏览器打开 `index.html` 即可；或起一个静态服务器：

```bash
python3 -m http.server 8000
```

## 事实口径

- 所有来源 URL 于 2026-12-11 读取；“已核实”只表示与源页面一致，没有克隆或运行任何仓库。
- 价格是公开列表价/经销报价，不含运费、税与集成，单源，会变。
- 许可的“可商用”是许可文本直读，不是法律意见。
- 页面上仍标 `待核实` 的条目，是本次未能从一手来源确认的内容。

## 许可与署名

文字、HTML、CSS 以 [CC BY-NC-SA 4.0](LICENSE) 发布。
`assets/` 下的三张产品渲染版权归原权利人，按 [NOTICE](NOTICE) 署名转载，不适用 CC 许可：

- 图 1：Agile Robots（思灵机器人），<https://www.tacbot.cn/Diana7/>
- 图 2、图 3：HumansX（Wuji Hand 2 日本授权经销商），<https://humansx.co.jp/en/products/wuji-hand2/>

本报告与上述公司无隶属或背书关系。勘误请开 issue。
