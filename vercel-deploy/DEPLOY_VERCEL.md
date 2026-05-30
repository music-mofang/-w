# 🚀 Vercel 部署指南（音乐摩方）

## 📦 已准备的部署文件

**文件名**：`vercel-deploy.zip`

**包含文件**：
```
dist/
├── index.html              # 主页面
├── 404.html               # 404错误页
├── vercel.json            # Vercel配置文件
├── _redirects             # 路由重定向配置
├── favicon.svg            # 网站图标
└── assets/
    ├── index-Bx0lzGMg.js  # JavaScript代码
    ├── index-Bx0lzGMg.js.map
    └── index-fb3T2Mfy.css  # CSS样式
```

---

## 🎯 Vercel 部署步骤（手动上传）

### 第一步：创建新仓库

1. 打开 https://github.com
2. 点击右上角 **「+」** → **「New repository」**
3. 填写信息：
   ```
   Repository name: yinyue-mofang
   Description: AI智能歌词生成器
   Private: ❌ 公开
   Initialize: ✅ 不勾选任何选项
   ```
4. 点击 **「Create repository」**

---

### 第二步：上传代码到 GitHub

**方法：使用 Git 命令行**

```bash
# 1. 进入项目目录
cd "e:\网站编程\项目8（根据旋律生成歌词）"

# 2. 初始化Git（如果还没有）
git init

# 3. 添加所有文件
git add .

# 4. 提交代码
git commit -m "Music Cube - AI Lyrics Generator"

# 5. 添加远程仓库（替换 YOUR_USERNAME 为你的GitHub用户名）
git remote add origin https://github.com/YOUR_USERNAME/yinyue-mofang.git

# 6. 推送到GitHub
git branch -M master
git push -u origin master
```

---

### 第三步：部署到 Vercel

1. 打开 https://vercel.com
2. 点击 **「Sign Up」**
3. 选择 **「Continue with GitHub」**
4. 授权 GitHub 访问
5. 点击 **「Add New...」** → **「Project」**
6. 找到 `yinyue-mofang` 仓库
7. 点击 **「Import」**

### 第四步：配置项目

在项目设置页面：

```
Framework Preset:      Vite（通常自动识别）
Root Directory:       ./
Build Command:        npm run build（通常自动识别）
Output Directory:     dist（通常自动识别）
```

**关键配置**：

1. **Environment Variables**（环境变量）：
   - 点击 **「Environment Variables」**
   - 添加：
     ```
     Name: QWEN_API_KEY
     Value: （留空或填入您的通义千问API密钥）
     ```
   - 点击 **「Save」**

2. **点击「Deploy」**

---

### 第五步：等待部署

1. Vercel 会自动构建（约1-2分钟）
2. 看到绿色 ✅ **「Ready」** 表示部署成功
3. 点击 **「Visit」** 访问网站

---

## 🌐 部署成功！

**网站地址**：`https://yinyue-mofang.vercel.app`

---

## 🔧 自定义域名（可选）

### 1. 购买域名

推荐平台：
- 阿里云：https://wanwang.aliyun.com
- 腾讯云：https://dnspod.cloud.tencent.com
- Namecheap：https://www.namecheap.com

推荐域名后缀：`.com`、`.cn`、`.io`

### 2. 配置域名

1. 在 Vercel 项目页面
2. 点击 **「Settings」** → **「Domains」**
3. 输入您的域名：`yourdomain.com`
4. 点击 **「Add」**
5. Vercel 会提供 DNS 配置信息

### 3. 配置 DNS

在域名管理后台添加：

```
记录类型: A
主机记录: @
记录值: 76.76.21.21

记录类型: CNAME
主机记录: www
记录值: cname.vercel-dns.com
```

### 4. 等待生效

DNS 配置通常在 10分钟-48小时内生效

---

## 🐛 常见问题解决

### 问题1：部署后显示 404

**原因**：缺少路由配置文件

**解决方案**：
1. 确认 `vercel.json` 文件已上传
2. 重新部署项目
3. 检查 Vercel 控制台的构建日志

### 问题2：页面空白

**原因**：JavaScript 加载失败或路径错误

**解决方案**：
1. 打开浏览器开发者工具（F12）
2. 查看 Console 错误信息
3. 检查 Network 中资源的加载状态

### 问题3：API 功能不工作

**原因**：API 密钥未配置

**解决方案**：
1. 在 Vercel 项目设置中添加环境变量
2. 变量名：`QWEN_API_KEY`
3. 变量值：您的通义千问 API 密钥

### 问题4：构建失败

**解决方案**：
1. 查看 Vercel 构建日志
2. 常见错误：
   - 依赖安装失败 → 检查 package.json
   - TypeScript 错误 → 检查代码语法
   - 路径错误 → 确认 vite.config.ts 配置

---

## 📊 Vercel 套餐对比

| 功能 | Free | Pro ($20/月) |
|------|------|-------------|
| 带宽 | 100GB/月 | 无限 |
| 服务器 | 共享 | 独立 |
| 自定义域名 | ✅ | ✅ |
| SSL证书 | ✅ | ✅ |
| 密码保护 | ❌ | ✅ |
| 访问分析 | 基础 | 高级 |
| 团队协作 | ❌ | ✅ |

**建议**：个人项目使用 Free 套餐完全够用！

---

## 🔄 更新部署

当您修改代码后：

### 方法一：自动部署（推荐）

只要连接了 GitHub，每次推送到 master 分支，Vercel 会自动重新部署：

```bash
git add .
git commit -m "Update"
git push
```

### 方法二：手动重新部署

1. 进入 Vercel 项目页面
2. 点击 **「Deployments」**
3. 找到最新部署
4. 点击 **「...」** → **「Redeploy」**

---

## 📞 技术支持

- Vercel 文档：https://vercel.com/docs
- GitHub 问题：https://github.com/vercel/vercel

---

## ✅ 部署检查清单

```markdown
□ GitHub 仓库已创建
□ 代码已推送到 GitHub
□ Vercel 账号已注册并登录
□ 项目已导入 Vercel
□ vercel.json 配置正确
□ 环境变量已设置（如需要）
□ 部署状态显示 "Ready"
□ 网站可以正常访问
□ 首页显示正确
□ 功能正常运行
```

---

## 🎉 恭喜！

您的「音乐摩方」网站已经成功部署到 Vercel！

现在可以分享给朋友使用了！ 🎵

**网站地址**：`https://yinyue-mofang.vercel.app`
