# 拾光 · 影像笔记

单文件静态图片博客（HTML + 内联 CSS/JS）。照片全部走外链，所以仓库里只要一个 `index.html`。

## 部署到 GitHub Pages

1. 在本仓库点 **Add file → Upload files**，把 `index.html` 拖进来，Commit。
2. 打开 **Settings → Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，目录选 **/ (root)**
   - 点 **Save**
3. 等 1～2 分钟，访问 `https://kairosPop.github.io/shiguang/`

## 站点说明

- 五个页面：首页 / 作品 / 手记 / 关于 / 管理（hash 路由）
- 登录门：账号 `YQ`、密码 `shiguang`（前端校验，仅用于拦截随手打开的人）
- 「管理」里的上传只存在访问者本机浏览器（IndexedDB），其他人看不到
- 首页右下角可播放合成的背景音乐

## 更新

改完 `index.html` 重新上传覆盖即可，Pages 会自动重新发布。