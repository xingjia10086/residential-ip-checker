# 部署指南 | Deployment Guide

本文档介绍如何将住宅 IP 检测工具部署到 GitHub Pages 并让所有人访问。

## 🚀 快速部署到 GitHub Pages

### 步骤 1：创建 GitHub 仓库

1. **登录 GitHub**
   - 访问 https://github.com
   - 登录您的账户

2. **创建新仓库**
   - 点击右上角 "+" → "New repository"
   - 仓库名称：`residential-ip-checker`
   - 描述：`A simple tool to check if your IP is residential or datacenter`
   - 选择 "Public"（公开）
   - 勾选 "Add a README file"
   - 点击 "Create repository"

### 步骤 2：上传文件

#### 方法 A：通过 Web 界面上传（简单）

1. 在仓库页面点击 "Add file" → "Upload files"
2. 拖拽以下文件到页面：
   - `index.html`
   - `README.md`
   - `LICENSE`
   - `CONTRIBUTING.md`
   - `.gitignore`
3. 填写 commit 信息：`Initial commit`
4. 点击 "Commit changes"

#### 方法 B：通过 Git 命令行（推荐）

```bash
# 1. 克隆仓库
git clone https://github.com/YOUR_USERNAME/residential-ip-checker.git
cd residential-ip-checker

# 2. 复制文件到仓库目录
# 将 index.html 等文件复制到这个目录

# 3. 添加文件
git add .

# 4. 提交
git commit -m "Initial commit: Add residential IP checker"

# 5. 推送到 GitHub
git push origin main
```

### 步骤 3：启用 GitHub Pages

1. **进入仓库设置**
   - 点击仓库页面的 "Settings"

2. **找到 Pages 设置**
   - 在左侧菜单找到 "Pages"

3. **配置 Pages**
   - Source: 选择 `Deploy from a branch`
   - Branch: 选择 `main` 分支
   - Folder: 选择 `/ (root)`
   - 点击 "Save"

4. **等待部署**
   - 等待 1-2 分钟
   - 页面会显示：`Your site is live at https://YOUR_USERNAME.github.io/residential-ip-checker/`

5. **访问网站**
   - 点击链接或直接访问
   - 🎉 完成！

## 🔧 自定义域名（可选）

如果您有自己的域名，可以配置自定义域名：

### 步骤 1：添加 CNAME 记录

在您的域名 DNS 设置中添加：

```
类型: CNAME
名称: ip-checker (或其他子域名)
值: YOUR_USERNAME.github.io
```

### 步骤 2：在 GitHub 配置

1. 进入仓库 Settings → Pages
2. 在 "Custom domain" 输入：`ip-checker.yourdomain.com`
3. 勾选 "Enforce HTTPS"
4. 保存

### 步骤 3：添加 CNAME 文件

在仓库根目录创建 `CNAME` 文件：

```
ip-checker.yourdomain.com
```

提交并推送：

```bash
echo "ip-checker.yourdomain.com" > CNAME
git add CNAME
git commit -m "Add custom domain"
git push
```

## 📊 监控和分析（可选）

### 添加 Google Analytics

在 `index.html` 的 `</head>` 前添加：

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### 添加访问统计

可以使用：
- [Google Analytics](https://analytics.google.com)
- [Plausible](https://plausible.io)
- [Umami](https://umami.is)

## 🔄 更新网站

### 方法 A：通过 Web 界面

1. 在 GitHub 仓库中找到要修改的文件
2. 点击文件，然后点击编辑按钮（铅笔图标）
3. 修改内容
4. 填写 commit 信息
5. 点击 "Commit changes"
6. 等待 1-2 分钟，网站自动更新

### 方法 B：通过 Git

```bash
# 1. 修改文件
# 编辑 index.html 或其他文件

# 2. 提交更改
git add .
git commit -m "Update: improve detection algorithm"

# 3. 推送
git push origin main

# 4. 等待自动部署（1-2 分钟）
```

## 🐛 故障排除

### 问题 1：网站无法访问

**解决方案**：
1. 检查 GitHub Pages 是否已启用
2. 确认分支选择正确（main）
3. 等待 5-10 分钟（首次部署可能较慢）
4. 清除浏览器缓存

### 问题 2：样式或脚本不加载

**解决方案**：
1. 检查文件路径是否正确
2. 确保所有资源使用相对路径
3. 检查浏览器控制台错误信息

### 问题 3：API 请求失败

**解决方案**：
1. 检查 IPinfo.io API 是否可用
2. 确认没有超过免费额度（50,000 次/月）
3. 检查网络连接

### 问题 4：自定义域名不工作

**解决方案**：
1. 确认 DNS 记录已生效（可能需要 24-48 小时）
2. 检查 CNAME 文件内容正确
3. 确保勾选了 "Enforce HTTPS"

## 📈 性能优化

### 1. 启用缓存

GitHub Pages 自动启用缓存，无需额外配置。

### 2. 压缩资源

可以使用工具压缩 HTML/CSS/JS：
- [HTMLMinifier](https://www.willpeavy.com/tools/minifier/)
- [CSS Minifier](https://cssminifier.com/)
- [JavaScript Minifier](https://javascript-minifier.com/)

### 3. 使用 CDN

对于外部资源，使用 CDN 加速：
```html
<!-- 使用 CDN 加载字体 -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

## 🔒 安全建议

1. **不要在代码中硬编码 API Key**
   - 使用环境变量或后端代理

2. **启用 HTTPS**
   - GitHub Pages 自动提供 HTTPS

3. **定期更新依赖**
   - 检查并更新使用的库和 API

4. **监控异常访问**
   - 使用 Google Analytics 监控流量

## 📞 获取帮助

如果遇到问题：

1. 查看 [GitHub Pages 文档](https://docs.github.com/en/pages)
2. 提交 [Issue](https://github.com/YOUR_USERNAME/residential-ip-checker/issues)
3. 参与 [Discussions](https://github.com/YOUR_USERNAME/residential-ip-checker/discussions)

---

**祝您部署顺利！** 🎉
