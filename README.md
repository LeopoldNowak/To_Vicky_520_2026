# 520 电子情书 H5

这是一个可直接部署到 GitHub Pages 的静态 H5 页面。

## 文件说明

- `index.html`：推荐使用的正式版。文字由 HTML/CSS 渲染，可以编辑。
- `content.js`：文案配置文件。改这里的中文即可更新 H5 文字。
- `mockup.html`：原图版。使用 6 张生成图作为整页背景，视觉和生成图完全一致，但图片里的文字不能单独编辑。
- `assets/mockups/page1.png` ~ `page6.png`：6 张 UI 参考图/原图版背景。

## 如何上传到 GitHub Pages

1. 新建一个 GitHub 仓库，或使用已有仓库。
2. 把本文件夹内所有文件上传到仓库根目录。
3. 进入仓库 `Settings` → `Pages`。
4. `Build and deployment` 选择：
   - Source: `Deploy from a branch`
   - Branch: `main` / `/root`
5. 保存后等待 GitHub Pages 生成链接。

## 如何修改文字

打开 `content.js`，修改 `window.LOVE_LETTER_CONTENT.pages` 里面的内容。

例如：

```js
{
  type: "future",
  indicator: "5 / 6",
  title: "关于以后",
  paragraphs: [
    "我希望我们不是互相束缚，<br>而是让彼此更自由。"
  ]
}
```

说明：

- `<br>` 表示换行。
- `<strong>文字</strong>` 表示重点强调。
- 不建议改 `type`，否则页面结构会变。

## 两个版本的区别

- 访问 `index.html`：可编辑文字，模板为 CSS 复刻版，适合正式发布。
- 访问 `mockup.html`：完全使用生成图，视觉最接近/等于预览图，但文字已经嵌进图片，不能单独编辑。

如果你需要“既完全等于图片，又能编辑图片里的文字”，需要重新做 PSD/Figma 分层源文件，或用 HTML/CSS 从零复刻每个元素。当前包已经提供了可部署的折中方案：正式版可编辑，原图版可保留完整预览。
