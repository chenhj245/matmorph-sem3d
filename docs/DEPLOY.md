# 部署到网站

工具是一个独立的静态 HTML 文件，不需要后端、数据库或构建步骤。在线版和本地版是**同一个文件**。

## 放到 matmorph.com

把 `index.html` 复制到网站根目录下的 `tools/sem3d/`，访问 `https://matmorph.com/tools/sem3d/` 即可。

```bash
scp index.html <服务器>:<网站根目录>/tools/sem3d/index.html
```

页面不加载任何外部资源（字体、脚本、统计都没有），国内访问不受影响。

### Nginx

一般不用额外配置。如果网站是反向代理到应用服务器的，单独给这个目录走静态文件：

```nginx
location /tools/sem3d/ {
    alias /var/www/matmorph/tools/sem3d/;
    index index.html;
    add_header Cache-Control "no-cache";
}
```

`no-cache` 让浏览器每次检查有没有新版本，更新文件后用户刷新就能拿到。

### 前端框架（Next.js、Vue 等）

把 `index.html` 放到 `public/tools/sem3d/index.html`，框架会原样提供这个静态文件。

## GitHub Pages

仓库设置里打开 Pages（分支 `main`，目录 `/`），就能在 `https://<用户名>.github.io/<仓库名>/` 访问同一个工具。

## 改版本号和链接

`index.html` 开头的几个常量：

```js
const VERSION = "1.0.0";
const TOOL_URL = "https://matmorph.com/tools/sem3d/";   // 方法描述和页脚里的引用地址
const REPO_URL = "https://github.com/chenhj245/matmorph-sem3d";   // 页头的 GitHub 链接
const SITE_URL = "https://matmorph.com/";               // 「定量分析」和「了解 MatMorph」链接
```

改版本时同步更新 `CITATION.cff` 和 `CHANGELOG.md`。

## 隐私

图片在用户浏览器里解码和计算，不会发送到服务器。参数和语言选择保存在浏览器本地存储（localStorage）里，只在用户自己的电脑上。
