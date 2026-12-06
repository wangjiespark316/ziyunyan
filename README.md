# 西蜀子云筵 · 郫都院子（贵宾迎宾页）

![HTML5](https://img.shields.io/badge/HTML5-single%20page-e34f26)
![CSS3](https://img.shields.io/badge/CSS3-inline-1572b6)
![Static](https://img.shields.io/badge/type-static%20site-2ea44f)
![Server](https://img.shields.io/badge/served%20by-nginx-009639)

为「西蜀子云筵 · 郫都院子」制作的贵宾迎宾 H5：贵宾打开链接，就能看到本次宴请的预订信息、门店环境与特色菜品，单页静态 HTML、无后端，部署在 vertexlab.tech 旗下。

**在线地址：https://ziyunyan.vertexlab.tech**

## ✨ 页面内容

- **迎宾与预订信息**：宴请日期、宴别（午宴 / 晚宴）、用餐时间与预订包间，一屏看清
- **导航到店**：页面内附到店导航入口
- **明档展示区**：时令鲜鱼、酱园干货等档口介绍——「所见即所食」
- **精致雅包**：包间环境展示（如《渔趣》《渔乐》十人雅席）
- **打卡园林**：庭院景观照片
- **特色菜品**：招牌红汤黄辣丁、蒜泥红油凉菜等，配实拍图
- **联系与备案**：页脚附销售经理联系方式与 ICP 备案号

## 🚀 本地预览

纯静态站点，不需要构建。任选一种方式：

```bash
# 方式一：直接用浏览器打开 index.html

# 方式二：起一个本地静态服务器（更接近线上效果）
python3 -m http.server 8000
# 然后打开 http://localhost:8000
```

## 🌐 部署

整目录部署到服务器 `/var/www/ziyunyan`，由 nginx 托管；`ziyunyan.vertexlab.tech` 解析到该服务器，页面底部含 ICP 备案号。

> 服务器地址、账号、Token、密钥不在仓库记录。

## 📁 目录结构

```
.
├── index.html              # 站点入口：迎宾页全部内容（内联 CSS，单文件）
├── 西蜀子云筵-迎宾页.html   # 迎宾页的独立命名副本
├── assets/                 # 页面图片（门店环境、菜品实拍，共 13 张 JPG）
└── README.md
```

## 🛠️ 技术栈

- 单页静态 HTML，CSS 全部内联在页面中，无 JavaScript 框架、无后端
- 图片为本地 JPG 资源，随站点一同部署
- nginx 静态托管

## 📝 后记

这是给一家川菜庭院餐厅做的迎宾小页：宴请前把链接发给贵宾，时间、包间、环境、菜品都在一页里交代清楚，比单独发一段文字通知体面得多。页面里的预订信息按每场宴请单独替换。

*仓库未附开源许可证；站点内容（文案与照片）版权归门店所有。*
