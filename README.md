# 王仕杰 · 个人主页

一个使用 HTML5、CSS3 与原生 JavaScript 编写的响应式个人主页，包含关于我、技能栈、项目经历和联系方式等板块。

## 技术栈

- HTML5 + CSS3（Flex/Grid、媒体查询、CSS 变量）
- 原生 JavaScript（IntersectionObserver 滚动显现、年份自动更新）
- Git 版本管理
- Nginx 静态站点部署

## 目录结构

```
.
├── index.html      # 页面结构
├── style.css       # 页面样式与响应式布局
├── script.js       # 交互脚本
├── README.md       # 项目说明
└── CHECKLIST.md    # 验收自查清单
```

## 在线地址

- 公网访问：http://162.14.97.59
- 服务器仓库：`/home/ubuntu/repos/mywebsite.git`
- 部署目录：`/var/www/mywebsite`

## 部署流程

```bash
# 本地修改并提交
git add .
git commit -m "update: 修改说明"
git push deploy main

# 服务器拉取更新
ssh myserver
cd /var/www/mywebsite
git pull origin main
```

Nginx 站点配置位于 `/etc/nginx/sites-available/mywebsite`，网站根目录指向 `/var/www/mywebsite`。

## 作者

王仕杰 · 2026 级计算机科学与技术
