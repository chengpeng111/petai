# PetAI 审核支持网站

## 网站地址（部署后）

- **营销网址**: https://chengpeng111.github.io/petai
- **技术支持网址**: https://chengpeng111.github.io/petai/index.html
- **登录信息页面**: https://chengpeng111.github.io/petai/login.html

## 本地预览

双击 `index.html` 即可在浏览器中预览。

## 部署到 GitHub Pages

### 方法一：手动上传（推荐新手）

1. 登录 GitHub：https://github.com
2. 点击右上角「+」→ 「New repository」
3. Repository name 填写：`petai`
4. 选择「Public」
5. 点击「Create repository」
6. 点击「uploading an existing file」
7. 将 `support-website` 文件夹里的所有文件拖进去
8. 点击「Commit changes」
9. 等待 1-2 分钟，网站就上线了！

### 方法二：使用 Git 命令行

```bash
# 1. 克隆仓库
git clone https://github.com/chengpeng111/petai.git

# 2. 进入目录
cd petai

# 3. 复制网站文件
cp support-website/* .

# 4. 提交
git add .
git commit -m "Add support website"

# 5. 推送
git push origin main
```

## 开启 GitHub Pages（如果需要）

1. 进入仓库页面
2. 点击「Settings」
3. 左侧点击「Pages」
4. Source 选择「Deploy from a branch」
5. Branch 选择「main」
6. 点击「Save」
7. 等待 1-2 分钟即可访问

---

## App Store 审核信息

| 字段 | 值 |
|------|-----|
| 营销网址 | https://chengpeng111.github.io/petai |
| 技术支持网址 | https://chengpeng111.github.io/petai/index.html |
| 测试账号用户名 | testuser |
| 测试账号密码 | Test123456 |

## 自定义域名（可选）

如果以后有自定义域名，可以在 GitHub Pages 设置中添加：
1. Settings → Pages
2. Custom domain 填写你的域名
3. 按域名提供商的指引添加 DNS 记录
