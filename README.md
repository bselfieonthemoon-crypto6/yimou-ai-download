# 衣谋Ai 下载页

这是一个纯静态下载页，可以免费部署到 GitHub Pages、Cloudflare Pages、Netlify 或 Vercel。

## 推荐免费方案

推荐组合：

- 安装包：GitHub Releases
- 下载页：GitHub Pages 或 Cloudflare Pages

原因是两个安装包比较大：

- `flow-lite/dist/衣谋Ai-0.1.0.dmg`：129MB
- `flow-lite/dist/衣谋Ai-Setup-0.1.0.exe`：103MB

Pages 类静态站点适合放网页，不适合直接放大安装包。GitHub Releases 更适合托管发布包。

## 发布步骤

1. 在 GitHub 新建一个仓库，例如 `yimou-ai-downloads`。
2. 创建 release，标签名用 `v0.1.0`。
3. 上传这两个文件到 release：
   - `flow-lite/dist/衣谋Ai-0.1.0.dmg`
   - `flow-lite/dist/衣谋Ai-Setup-0.1.0.exe`
4. 下载页已经使用当前仓库的 release 链接。
5. 把 `download-page` 目录部署到 GitHub Pages 或 Cloudflare Pages。

## 本地预览

直接双击打开 `index.html` 即可预览页面。

如果用命令行：

```bash
cd download-page
python3 -m http.server 8080
```

然后打开：

```text
http://localhost:8080
```
