# AGENTS.md

写给接手这个仓库的人和 AI 编程助手：先读完这里，再动文件。

## 1. 项目是什么

- SSU1053 课程作业：用 VuePress 做的个人博客，线上地址和目录说明见 [README.md](README.md)。
- 仓库是公开的，不要放密码、密钥和不想公开的个人信息。

## 2. 常用命令

| 做什么 | 命令 |
|---|---|
| 安装依赖 | `npm ci` |
| 本地预览 | `npm run docs:dev` |
| 构建 | `npm run docs:build`，结果在 `src/.vuepress/dist/` |

## 3. 换新电脑

1. 装 Node.js 22（和自动部署用的版本一样）。
2. 克隆仓库，执行 `npm ci`。
3. 配置 git 本地选项（不随克隆走）：

   ```powershell
   git config core.quotepath false
   git config push.followTags true
   git config fetch.pruneTags false
   ```

4. 执行 `npm run docs:build`，能构建成功再开始改。

旧电脑上的远程名叫 `blog`，重新克隆后会变成默认的 `origin`，不影响使用。

## 4. 不在仓库里的东西

- 文章和图片都在 `src/` 里，没有要另外拷的文件。
- 部署用的 `ACCESS_TOKEN` 存在 GitHub 仓库的 Secrets 里，换电脑不用管。过期了就在 GitHub 重新生成再填进去。
- `blog_pages` 分支是自动部署生成的网页，不要手动改，也不用拉到本地。

## 5. 开发流程与交付清单

- 推送到 `main` 后，GitHub Actions 会自动构建并发布，推送后到 Actions 页看一眼有没有通过。
- 只 commit，不 push，推送由仓库所有者来做。
- 提交信息用中文，写清为什么改；不加 `Co-Authored-By` 之类的 AI 署名。
- 一次提交只做一件事；`.env`、密钥和临时文件不提交。
- 收尾时用 `git status -sb` 看有没有没推送的提交，提醒仓库所有者推送。没推送的内容，另一台电脑拿不到。
