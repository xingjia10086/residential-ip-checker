# 🏠 住宅 IP 检测工具 | Residential IP Checker

一个简单、免费、开源的住宅 IP 检测工具，帮助您判断当前 IP 地址是否适合用于美国银行账户注册、信用卡申请等敏感操作。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/YOUR_USERNAME/residential-ip-checker.svg)](https://github.com/YOUR_USERNAME/residential-ip-checker/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/YOUR_USERNAME/residential-ip-checker.svg)](https://github.com/YOUR_USERNAME/residential-ip-checker/issues)

## 🌐 在线演示

访问：[https://YOUR_USERNAME.github.io/residential-ip-checker/](https://YOUR_USERNAME.github.io/residential-ip-checker/)

## ✨ 功能特点

- ✅ **完全免费**：无需注册，无需付费
- ✅ **隐私保护**：所有检测在浏览器本地完成，不存储任何数据
- ✅ **实时检测**：自动获取当前 IP 信息并分析
- ✅ **智能判断**：基于 ISP 特征自动识别 IP 类型
- ✅ **详细建议**：提供针对性的使用建议
- ✅ **多工具链接**：集成多个专业 IP 检测工具
- ✅ **响应式设计**：支持手机、平板、电脑访问

## 🎯 使用场景

### 适用于以下场景：

1. **美国银行账户注册**
   - Chase、Bank of America、Citi 等传统银行
   - Wise、Mercury、Payoneer 等金融科技公司

2. **信用卡申请**
   - 美国信用卡申请
   - 避免因 IP 问题被拒

3. **跨境电商**
   - Amazon、eBay 卖家账户
   - Shopify 店铺管理

4. **广告投放**
   - Google Ads、Facebook Ads
   - 避免账户被封

5. **其他敏感操作**
   - PayPal 账户管理
   - Stripe 商户账户

## 🚀 快速开始

### 方法一：在线使用（推荐）

直接访问：[https://YOUR_USERNAME.github.io/residential-ip-checker/](https://YOUR_USERNAME.github.io/residential-ip-checker/)

### 方法二：本地部署

1. **克隆仓库**
```bash
git clone https://github.com/YOUR_USERNAME/residential-ip-checker.git
cd residential-ip-checker
```

2. **打开文件**
```bash
# 直接用浏览器打开 index.html
open index.html  # macOS
start index.html # Windows
xdg-open index.html # Linux
```

### 方法三：部署到 GitHub Pages

1. Fork 本仓库
2. 进入仓库设置（Settings）
3. 找到 Pages 选项
4. Source 选择 `main` 分支
5. 保存后等待几分钟
6. 访问 `https://YOUR_USERNAME.github.io/residential-ip-checker/`

## 📊 IP 类型判断标准

### ✅ 住宅 IP（Residential IP）

**特征**：
- ISP：Comcast, AT&T, Verizon, Cox, Spectrum 等家庭宽带运营商
- 类型：Cable, DSL, Fiber, Broadband
- 风险评分：通常 < 25 分（Scamalytics）

**适用场景**：
- ✅ 银行账户注册
- ✅ 信用卡申请
- ✅ 高风控平台操作

### ❌ 数据中心 IP（Datacenter IP）

**特征**：
- ISP：Google Cloud, Amazon AWS, DigitalOcean, Vultr 等
- 类型：Hosting, Server, Cloud, Datacenter
- 风险评分：通常 > 50 分

**风险**：
- ❌ 容易被银行风控系统识别
- ❌ 可能导致账户被拒绝或冻结
- ❌ 不适合敏感操作

### ⚠️ 移动网络 IP（Mobile IP）

**特征**：
- ISP：T-Mobile, Verizon Wireless, AT&T Mobility 等
- 类型：Mobile, Cellular, 4G, 5G

**适用性**：
- ✅ 通常被视为住宅 IP
- ⚠️ 部分银行可能有额外验证
- ✅ 适合日常操作

## 🔍 推荐的深度检测工具

本工具提供基础检测，建议配合以下专业工具使用：

### 1. [IPinfo.io](https://ipinfo.io)
- **用途**：查看详细 IP 信息
- **特点**：ASN、ISP、地理位置、公司信息
- **推荐度**：⭐⭐⭐⭐⭐

### 2. [Scamalytics](https://scamalytics.com/ip)
- **用途**：欺诈评分（银行常用）
- **特点**：0-100 分评分系统
- **标准**：< 25 分安全，> 75 分高风险
- **推荐度**：⭐⭐⭐⭐⭐

### 3. [IPHub](https://iphub.info)
- **用途**：专业代理检测
- **特点**：识别 VPN、代理、Tor
- **推荐度**：⭐⭐⭐⭐

### 4. [IPQualityScore](https://www.ipqualityscore.com/free-ip-lookup-proxy-vpn-test)
- **用途**：综合质量评估
- **特点**：代理、VPN、欺诈、滥用检测
- **推荐度**：⭐⭐⭐⭐

### 5. [Whoer.net](https://whoer.net)
- **用途**：匿名性检测
- **特点**：DNS 泄露、WebRTC 泄露检测
- **推荐度**：⭐⭐⭐

## 🛠️ 技术栈

- **前端**：纯 HTML + CSS + JavaScript
- **API**：IPinfo.io（免费额度：50,000 次/月）
- **部署**：GitHub Pages（免费）

## 🤝 贡献指南

欢迎贡献代码、提出建议或报告问题！

### 如何贡献

1. **Fork 本仓库**
2. **创建特性分支**
```bash
git checkout -b feature/AmazingFeature
```

3. **提交更改**
```bash
git commit -m 'Add some AmazingFeature'
```

4. **推送到分支**
```bash
git push origin feature/AmazingFeature
```

5. **提交 Pull Request**

### 贡献方向

我们特别欢迎以下方面的贡献：

- 🔍 **更多检测方法**：添加新的 IP 类型判断逻辑
- 🌐 **多语言支持**：英文、日文、韩文等
- 📊 **数据可视化**：图表展示 IP 信息
- 🔧 **新功能**：批量检测、历史记录等
- 📝 **文档完善**：使用教程、最佳实践
- 🐛 **Bug 修复**：报告或修复问题

## 📋 待办事项

- [ ] 添加更多 ISP 关键词数据库
- [ ] 支持批量 IP 检测
- [ ] 添加 IP 历史记录功能
- [ ] 集成更多检测 API
- [ ] 添加多语言支持（英文、日文）
- [ ] 优化移动端体验
- [ ] 添加暗黑模式
- [ ] 提供 API 接口

## ⚠️ 免责声明

1. 本工具仅供学习和研究使用
2. IP 检测结果仅供参考，不构成任何保证
3. 使用本工具进行的任何操作，后果由用户自行承担
4. 请遵守当地法律法规和服务条款
5. 不建议使用本工具进行任何违法或违规操作

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源协议。

## 🙏 致谢

- [IPinfo.io](https://ipinfo.io) - 提供免费 IP 查询 API
- [Scamalytics](https://scamalytics.com) - 欺诈评分参考
- 所有贡献者和使用者

## 📞 联系方式

- **GitHub Issues**：[提交问题](https://github.com/YOUR_USERNAME/residential-ip-checker/issues)
- **Pull Requests**：[贡献代码](https://github.com/YOUR_USERNAME/residential-ip-checker/pulls)
- **Discussions**：[参与讨论](https://github.com/YOUR_USERNAME/residential-ip-checker/discussions)

## 🌟 Star History

如果这个项目对你有帮助，请给一个 ⭐️ Star！

[![Star History Chart](https://api.star-history.com/svg?repos=YOUR_USERNAME/residential-ip-checker&type=Date)](https://star-history.com/#YOUR_USERNAME/residential-ip-checker&Date)

---

**Made with ❤️ by the community**
