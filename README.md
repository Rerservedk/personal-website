# 王仕杰个人主页

学号：2026316010031

姓名：王仕杰

访问地址：http://162.14.97.59

## 项目简介

这是一个使用 HTML、CSS 和 JavaScript 编写的响应式个人主页，采用深色霓虹风格，包含关于我、技能栈、项目经历、最新动态和联系方式五个板块。网站通过 Git 管理版本，部署在 Ubuntu 云服务器上，由 Nginx 提供静态文件访问。

## 技术栈

- HTML5 / CSS3 / 原生 JavaScript
- Git 版本管理
- Nginx 静态站点服务
- Ubuntu 云服务器

## 目录结构

```text
git_lab/
├── index.html      # 页面结构
├── style.css       # 页面样式与响应式布局
├── script.js       # 年份、滚动显现等交互
├── README.md       # 项目说明
└── .gitignore      # Git 忽略规则
```

## 本地预览

直接用浏览器打开 `index.html` 即可，或在项目目录执行：

```bash
python -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 部署说明

1. 将代码推送到服务器上的 Git 仓库：

```bash
git remote add deploy ubuntu@162.14.97.59:/home/ubuntu/repos/mywebsite.git
git push deploy main
```

2. 登录服务器，在网站目录拉取最新代码：

```bash
ssh myserver
cd /var/www/mywebsite
git pull origin main
```

3. Nginx 站点配置：

```nginx
server {
    listen 80 default_server;
    server_name 162.14.97.59;
    root /var/www/mywebsite;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

4. 检查配置并重载：

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 页面板块

- 关于我：个人简介与学习方向
- 技能栈：HTML5、CSS3、JavaScript、Git、Nginx、Linux、Python、AI 辅助开发
- 项目经历：坦克大战、Git 实验项目、个人主页
- 最新动态：网站更新与部署记录
- 联系方式：邮箱与部署地址
