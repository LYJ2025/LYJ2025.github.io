# LYJ2025.github.io

Lemonia 的个人网站静态站点仓库，由 [Hexo](https://hexo.io/)（8.1.2 + landscape 主题）生成，通过 GitHub Pages 发布。

- **站点地址**：<https://lyj2025.github.io/>
- **Hexo 源码仓库（主站）**：<https://gitlab.mcsog.top/Lemonia/blog>
- **主站地址（GitLab Pages）**：<https://blog-1b88a3.pages.mcsog.top>

## 说明

本仓库只存放 Hexo 生成的静态文件（`public/` 的内容）和 `.nojekyll`，不包含 Hexo 源项目。GitHub Pages 从 `main` 分支根目录发布。

站点源码、文章与构建配置均已迁移到 GitLab 仓库，日常更新请在 GitLab 仓库中编辑并推送，由 CI 自动构建发布；本仓库仅作为 GitHub Pages 的静态镜像保留。

## 目录

```
.
├── .nojekyll        # 跳过 Jekyll 处理
├── index.html       # 首页
├── about/           # 关于页
├── archives/        # 归档
├── categories/      # 分类
├── tags/            # 标签
├── 2026/            # 文章
├── css/ js/ fancybox/  # 主题静态资源
```
