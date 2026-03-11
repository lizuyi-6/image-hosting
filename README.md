# 📷 GitHub 图床

专门用于存储静态图片资源的仓库。

---

## 使用方式

### 上传图片
```bash
# 复制图片到仓库
cp your-image.png /tmp/image-hosting/
cd /tmp/image-hosting
git add .
git commit -m "Add image"
git push
```

### 获取链接
```
# Raw 直链
https://raw.githubusercontent.com/lizuyi-6/image-hosting/main/your-image.png

# jsDelivr CDN（国内加速）
https://cdn.jsdelivr.net/gh/lizuyi-6/image-hosting@main/your-image.png
```

---

## 目录结构

```
/
├── posts/          # 博客文章配图
├── projects/       # 项目截图
├── avatars/        # 头像
└── misc/           # 其他图片
```

---

## 限制

- 单文件 < 100 MB
- 总仓库 < 1 GB
- 月带宽 < 100 GB

**⚠️ 注意**：仅供个人低频使用，请勿用于商业或高流量场景。
