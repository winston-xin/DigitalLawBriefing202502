# 🚀 部署指南

本指南将帮助您将数字政策与法规简报项目部署到GitHub Pages或其他Web服务器。

## 📋 前置要求

- Git 已安装并配置
- GitHub 账户
- (可选) 自定义域名

## 🎯 部署选项

### 选项1：GitHub Pages (推荐)

#### 方法1：自动部署（已配置工作流）

1. **创建GitHub仓库**
   ```bash
   # 在GitHub上创建新仓库：DigitalLawBriefing202502
   
   # 添加远程仓库
   git remote add origin https://github.com/your-username/DigitalLawBriefing202502.git
   ```

2. **推送到GitHub**
   ```bash
   git push -u origin master
   ```

3. **启用GitHub Pages**
   - 进入仓库的 `Settings` 标签页
   - 找到 `Pages` 部分
   - 在 `Source` 中选择 `GitHub Actions`

4. **等待部署完成**
   - GitHub Actions会自动构建和部署
   - 部署完成后可通过：`https://your-username.github.io/DigitalLawBriefing202502/` 访问

#### 方法2：手动部署

1. **启用GitHub Pages**
   - 进入仓库的 `Settings` → `Pages`
   - 在 `Source` 中选择 `Deploy from a branch`
   - 选择 `master` 分支和 `/ (root)` 文件夹
   - 点击 `Save`

2. **等待部署完成**
   - 几分钟后即可通过GitHub Pages URL访问

### 选项2：Netlify

1. **登录Netlify**（使用GitHub账户）
2. **点击 "New site from Git"**
3. **选择GitHub仓库**
4. **构建设置**：
   - Build command: 留空
   - Publish directory: 留空（根目录）
5. **点击 "Deploy site"**

### 选项3：Vercel

1. **登录Vercel**（使用GitHub账户）
2. **点击 "New Project"**
3. **选择GitHub仓库**
4. **构建设置**：
   - Framework Preset: Other
   - Build Command: 留空
   - Output Directory: 留空
5. **点击 "Deploy"**

### 选项4：传统Web服务器

1. **上传文件**
   ```bash
   # 使用FTP/SFTP或其他方式上传所有文件到服务器根目录
   ```

2. **配置Web服务器**
   - 确保服务器可以提供静态文件服务
   - 配置适当的MIME类型（.html, .css, .js）

## 🔧 自定义域名

### GitHub Pages

1. **修改CNAME文件**
   ```bash
   echo "your-domain.com" > CNAME
   git add CNAME
   git commit -m "Add custom domain"
   git push
   ```

2. **配置DNS**
   - 在域名提供商处添加CNAME记录：
   - `www.your-domain.com` → `your-username.github.io`
   - 或A记录指向GitHub Pages IP地址

### Netlify/Vercel

在平台设置中添加自定义域名，按照指示配置DNS记录。

## 📊 部署验证

部署完成后，请验证以下功能：

- [ ] 主页正常加载
- [ ] 所有政策文件链接可正常访问
- [ ] 搜索功能正常工作
- [ ] 响应式设计在移动端正常显示
- [ ] 所有图片和样式正确加载

## 🔍 故障排除

### 常见问题

1. **页面显示404**
   - 检查文件路径是否正确
   - 确认部署配置正确

2. **样式不加载**
   - 检查CSS文件路径
   - 确认文件编码正确

3. **搜索功能不工作**
   - 检查JavaScript是否正确加载
   - 查看浏览器控制台错误

4. **移动端显示异常**
   - 检查viewport设置
   - 验证CSS媒体查询

### 调试工具

- **浏览器开发者工具**：F12检查控制台错误
- **GitHub Actions日志**：在仓库的Actions标签页查看
- **Netlify/Vercel日志**：在平台控制台查看部署日志

## 📈 性能优化建议

1. **图片优化**
   - 使用WebP格式
   - 添加适当的压缩

2. **缓存策略**
   - 配置适当的缓存头
   - 使用CDN加速

3. **代码分割**
   - 考虑懒加载非关键JavaScript

## 🔐 安全考虑

- 定期更新依赖（如果有）
- 监控安全漏洞
- 使用HTTPS（GitHub Pages自动提供）

## 📞 获取帮助

如果遇到部署问题：

1. 查看项目的 [Issues](https://github.com/your-username/DigitalLawBriefing202502/issues)
2. 创建新的Issue并描述问题
3. 联系项目维护者

---

祝您部署顺利！🎉