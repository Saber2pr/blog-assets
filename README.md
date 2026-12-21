# Blog Assets

Public image assets used by Saber2pr's blog.

GitHub Pages URL:

`https://saber2pr.top/blog-assets/`

## 自动生成压缩 WebP

向 `main` 上传图片后，**Generate compressed WebP images** 工作流通过独立的 [Saber2pr/image-compressor](https://github.com/Saber2pr/image-compressor) Action 自动生成 WebP 副本，提交回仓库，并确保 GitHub Pages 构建生成后的提交。也可在 Actions 中手动运行。PR 只试转验证，不提交文件或部署。

原图和已有的 `.webp` 保留，不会替换博客里的图片链接。输出保留原扩展名，避免同名 PNG/JPG 冲突，例如：

```text
2026/12/emotion-stable-ai/header.png
2026/12/emotion-stable-ai/header.png.webp
```

对应 WebP 地址为 `https://saber2pr.top/blog-assets/2026/12/emotion-stable-ai/header.png.webp`。

- 支持已被 Git 跟踪的 JPEG、PNG/APNG、GIF、BMP、TIFF、ICO、AVIF，递归处理所有目录；SVG 等矢量文件不栅格化。多页 TIFF 使用首帧，GIF/APNG 保留动画帧、时长与循环设置。
- 默认 WebP 质量 **82**、编码 method **6**，最长边 **2048px**；仅缩小超大图片，小图不放大。保留透明背景及色彩配置，应用 EXIF 方向后不携带 EXIF 元数据。个别很小的图片转换后可能略大。
- `.github/webp-manifest.json` 记录源图、压缩参数和输出摘要，未变化时跳过编码；源图更新时重新生成。它由 Action 自动维护，不需要手工编辑。
- 删除源图时清理对应的自动生成副本；已被手工修改的副本不会自动删除。遇到未受管理的同名输出会报错，避免覆盖手工文件。
- 只提交生成的 WebP 和清单；不强制推送覆盖较新的图片提交。若运行期间 `main` 又有更新导致推送失败，后续排队任务或手动重跑会基于最新 `main` 处理。

所有步骤使用仓库自带的 `GITHUB_TOKEN`，不需要配置额外 Secret。生成任务需要 `contents: write` 和 `pages: write`。机器人提交不会自动触发后续工作流，因此任务会在必要时显式请求现有的分支式 Pages 构建；没有更改 Pages 的发布来源。

压缩实现和测试统一由独立的 image-compressor 仓库维护，本站只保留提交和 Pages 刷新逻辑。固定引用 v1.0.0，可在 `.github/workflows/webp.yml` 调整质量和最长边：

```yaml
- uses: Saber2pr/image-compressor@v1.0.0
  with:
    quality: '82'
    max-dimension: '2048'
    manifest: .github/webp-manifest.json
    stage: 'true'
```

`stage: true` 只暂存副本和清单，后续 commit、push 及 Pages 发布由本站工作流执行。Action 输出转换数量、原始体积、WebP 体积和节省比例；其他仓库也可直接引用。网站访问时如仍命中旧缓存，以 Pages 实际发布和 Cloudflare 缓存状态为准；本任务不清理 Cloudflare。

## 2026/12

- `emotion-stable-ai/header.png` — illustration for the essay “我们花十几年学着情绪稳定，结果把自己练成了低配版 AI”
- `consumption-tax-retail-shift/header.jpg` — automation warehouse illustration for the consumption-tax essay
- `agent-topology-snr.jpg` — Agent architecture topology comparison
- `no-tech-blog/01.png` through `no-tech-blog/04.png` — illustrations for the “不再记录技术之后，博客反而开始好看了” essay
