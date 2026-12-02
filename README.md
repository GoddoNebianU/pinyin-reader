# 拼音阅读器（pinyin-reader）

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![No Build](https://img.shields.io/badge/build-zero-2ea44f)](index.html)

一个单文件、零构建的中文拼音阅读小工具。在文本框中粘贴中文文本，点击按钮即可在汉字上方标注拼音（使用 HTML `<ruby>` 注音），方便阅读或学习中文。

## 特性

- **单文件**：只有一个 `index.html`，无需安装依赖、无需构建，双击即可在浏览器中打开。
- **即开即用**：纯前端实现，所有逻辑都在浏览器端完成，文本不会上传到任何服务器。
- **拼音注音**：使用 `<ruby>` / `<rt>` 标签在汉字上方显示带声调的拼音。
- **轻量字典**：通过 CDN 引入 [pinyinjs](https://github.com/sxei/pinyinjs) 的汉字拼音字典，按 Unicode 码点快速查询。

## 使用方法

1. 用浏览器打开 `index.html`（或直接访问部署后的页面）。
2. 在文本框中输入或粘贴中文文本。
3. 点击「显示拼音」按钮，下方即显示带拼音标注的结果。
4. 修改文本后再次点击按钮即可重新生成。

## 工作原理

页面从 CDN 加载 `pinyin_dict_withtone.js`，其中 `pinyin_dict_withtone` 是一个以逗号分隔的拼音表。脚本逐字符遍历输入文本：

- 对常用汉字（`U+4E00`–`U+9FA5`），用码点减去 `0x4E00` 作为索引查表，取第一个读音；
- 用 `<ruby>` 元素包裹该汉字，并将拼音放入 `<rt>` 子元素实现上方注音；
- 换行符转换为 `<br>`，其他非汉字字符原样输出。

## 在线演示

将 `index.html` 部署到任意静态托管服务（如 GitHub Pages）后即可作为在线工具使用。

## 许可证

本项目采用 [MIT 许可证](LICENSE) 开源，可自由使用、修改和分发。
