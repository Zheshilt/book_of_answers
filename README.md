# 答案之书 · The Book of Answers

一个带仪式感的交互式「答案之书」网页：静下心来，默念或写下一个问题，翻开书页，得到一句属于此刻的答案。

> 答案不在书里，在你翻开它时已经浮现的心里。

## 功能

- 3D 皮革封面翻页、纸张翻动动画与随机书页编号
- 91 条中英双语答案，随机抽取且短期内不重复
- 左页「心中所问」+ 右页答案的双页排版
- Web Audio 实时合成的翻页沙沙声与轻柔钟声，可一键静音
- 「答案签」收藏夹，记录收藏的答案、问题与时间（保存在浏览器本地 localStorage）
- 快捷键：`Space` 翻开 / 再问一次，`Enter` 提交问题，`Esc` 合上书或关闭答案签
- 桌面与移动端自适应，纯前端单文件，无外部依赖

## 使用

直接用浏览器打开 `book-of-answers.html` 即可，无需安装或构建。

## 部署到 GitHub Pages

1. 在 GitHub 新建仓库（例如 `book-of-answers`）。
2. 把 `book-of-answers.html` 和 `README.md` 上传到仓库根目录并提交。
3. 进入仓库 **Settings → Pages → Build and deployment**：
   - Source 选择 `Deploy from a branch`
   - Branch 选择 `main`、目录选择 `/ (root)`，点击 Save
4. 等待约 1 分钟，访问 `https://<你的用户名>.github.io/book-of-answers/` 即可分享链接。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `book-of-answers.html` | 完整单文件源码（HTML + CSS + JavaScript，含全部答案库） |
| `README.md` | 项目说明 |

## 自定义

在 `book-of-answers.html` 中找到 `const ANSWERS = [...]`，按 `["中文答案", "English answer"]` 的格式增删条目即可；配色集中在文件开头的 `:root` 变量中。

## 许可

MIT License — 可自由使用、修改与分享。
