# 🚀 快速开始 | Quick Start

5 分钟内完成部署，让全世界都能访问你的住宅 IP 检测工具！

## 📋 前置要求

- GitHub 账号
- Git 已安装（可选，用于命令行操作）

## ⚡ 最快部署方式（3 步）

### 第 1 步：Fork 本仓库

1. 点击页面右上角的 **"Fork"** 按钮
2. 等待几秒钟，仓库会复制到你的账号下

### 第 2 步：启用 GitHub Pages

1. 进入你 Fork 的仓库
2. 点击 **"Settings"**（设置）
3. 在左侧菜单找到 **"Pages"**
4. 在 "Source" 下：
   - Branch: 选择 `main`
   - Folder: 选择 `/ (root)`
5. 点击 **"Save"**

### 第 3 步：访问你的网站

等待 1-2 分钟后，访问：

```
https://YOUR_USERNAME.github.io/residential-ip-checker/
```

🎉 **完成！** 你的网站已经上线了！

## 📝 自定义修改

### 修改 README 中的链接

1. 在你的仓库中打开 `README.md`
2. 点击编辑按钮（铅笔图标）
3. 将所有 `YOUR_USERNAME` 替换为你的 GitHub 用户名
4. 提交更改

### 修改页面内容

1. 打开 `index.html`
2. 点击编辑按钮
3. 修改标题、描述等内容
4. 提交更改
5. 等待 1-2 分钟，网站自动更新

## 🔗 分享你的网站

复制以下链接分享给朋友：

```
https://YOUR_USERNAME.github.io/residential-ip-checker/
```

或者生成二维码：
- 访问 https://www.qr-code-generator.com/
- 输入你的网站链接
- 下载二维码图片

## 📱 在手机上测试

1. 打开手机浏览器
2. 访问你的网站链接
3. 连接代理或 VPN
4. 刷新页面查看检测结果

## 🎨 进阶定制

### 修改颜色主题

在 `index.html` 中找到 `<style>` 部分，修改：

```css
/* 主色调 */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* 改为你喜欢的颜色，例如：*/
background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
```

### 添加自己的 Logo

在 `<h1>` 标签中添加图片：

```html
<h1>
    <img src="your-logo.png" alt="Logo" style="height: 32px;">
    住宅 IP 检测工具
</h1>
```

### 添加统计功能

参考 `DEPLOYMENT.md` 中的 Google Analytics 配置。

## 🤝 贡献改进

如果你改进了检测算法或添加了新功能：

1. 在你的仓库中修改代码
2. 测试确保正常工作
3. 提交 Pull Request 到原仓库
4. 帮助更多人！

## 💡 使用技巧

### 技巧 1：添加到手机主屏幕

**iOS (Safari)**：
1. 访问网站
2. 点击分享按钮
3. 选择"添加到主屏幕"

**Android (Chrome)**：
1. 访问网站
2. 点击菜单（三个点）
3. 选择"添加到主屏幕"

### 技巧 2：快速检测

在浏览器中添加书签：
```
javascript:(function(){window.open('https://YOUR_USERNAME.github.io/residential-ip-checker/','_blank')})()
```

点击书签即可快速打开检测工具。

### 技巧 3：批量检测

如果需要检测多个 IP：
1. 连接第一个代理
2. 访问网站并截图
3. 切换代理
4. 刷新页面并截图
5. 对比结果

## 🐛 常见问题

### Q: 网站打不开？
A: 等待 5-10 分钟，GitHub Pages 首次部署需要时间。

### Q: 检测结果不准确？
A: 本工具提供基础检测，建议配合 Scamalytics 等专业工具使用。

### Q: 可以商用吗？
A: 可以，本项目采用 MIT 开源协议。

### Q: 如何更新到最新版本？
A: 在你的仓库页面点击 "Sync fork" → "Update branch"。

## 📞 需要帮助？

- 查看 [完整文档](README.md)
- 查看 [部署指南](DEPLOYMENT.md)
- 提交 [Issue](https://github.com/YOUR_USERNAME/residential-ip-checker/issues)

---

**开始使用吧！** 🚀
