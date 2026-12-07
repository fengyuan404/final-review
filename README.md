# 期末复习总结

大学课程期末复习资料汇总。

## 包含课程

| 课程 | 地址 |
| --- | --- |
| JavaWeb | [/javaweb/](https://final-review.pages.dev/javaweb/) |
| 数据库（MySQL） | [/database/](https://final-review.pages.dev/database/) |
| 路由交换 | [/routing/](https://final-review.pages.dev/routing/) |
| 毛概 | [/maogai/](https://final-review.pages.dev/maogai/) |
| CET-4 作文 | [/cet4-writing/](https://final-review.pages.dev/cet4-writing/) |
| 考试安排 | [/exam/](https://final-review.pages.dev/exam/) |
| 关于本站 | [/about/](https://final-review.pages.dev/about/) |

## 在线访问

网站已部署至 Cloudflare Pages：

[https://final-review.pages.dev/](https://final-review.pages.dev/)

## 目录结构

```
index.html              首页（课程导航）
404.html                自定义错误页
_redirects              旧中文地址 -> 新路径的 301 跳转
_headers                响应头配置
javaweb/index.html      /javaweb/
database/index.html     /database/
routing/index.html      /routing/
maogai/index.html       /maogai/
cet4-writing/index.html /cet4-writing/
exam/index.html         /exam/
about/index.html        /about/
_shared/js/             共享脚本（mermaid）
```

每个页面都自包含 HTML + CSS + JS，新增课程时按同样的目录结构加一个文件夹即可，路径保持英文短横线命名。

## 本地预览

页面在子目录中，导航使用相对路径，直接双击 `index.html` 也能点通；想要和线上完全一致的效果，建议起一个本地服务：

```bash
python -m http.server 8000
# 然后打开 http://localhost:8000/
```

## 技术栈

- 纯 HTML / CSS / JavaScript
- 无后端依赖，静态部署
- 响应式设计，支持移动端

## 贡献

如有补充或修改建议，欢迎提交 Issues 或 Pull Request。

---

祝你考试顺利！
