# ppt

常用 PPT 封面 / 内容页底图模板库，配合 PPT 生成 skill 使用。

## 目录结构

```
templates/
  <template-id>/
    template.json    # 元数据：尺寸、字体、配色、文字占位符位置
    cover.pptx       # 封面（可编辑，文字为 xxx 占位）
    cover_bg.png     # 封面底图（无文字，1920×1080）
    preview.png      # 封面预览（带 xxx 占位文字）
    content.pptx     # 内容页（可选）
    content_bg.png   # 内容页底图（可选）
```

## 模板列表

| ID | 名称 | 封面 | 内容页 |
|---|---|---|---|
| [bupt-editorial-frame](templates/bupt-editorial-frame) | 北邮 · 学术书封双线框 | ✅ | — |

![bupt-editorial-frame](templates/bupt-editorial-frame/preview.png)

## 使用方式

- **直接用 pptx**：打开 `cover.pptx`，替换标题 / 副标题占位符中的 `xxx`。
- **作为底图**：把 `cover_bg.png` 设为整页背景，按 `template.json` 中 `placeholders` 的坐标（英寸）放置文字。
- **skill 调用**：读取 `template.json` → 拿到底图与文字框坐标 → 生成幻灯片。

## 新增模板

1. 新建 `templates/<id>/`，放入上述文件（文字一律用 `xxx` 占位，去除个人信息与文档属性中的作者）。
2. 补全 `template.json`。
3. 在本 README 的模板列表中加一行。
