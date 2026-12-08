# Pinpedia

单片机引脚百科：交互式 MCU 引脚图，讲清楚每个引脚能干什么、每个标签代表什么，以及怎么接线。

在线访问：https://0use-te.github.io/pinpedia/

## 已收录

| 芯片 | 厂商 | 封装 | 页面 |
| --- | --- | --- | --- |
| CH32V003F4P6 | 沁恒 WCH | TSSOP-20 | [chips/ch32v003f4p6](chips/ch32v003f4p6/) |

## 目录结构

```
index.html                 首页：选择芯片
chips/<芯片型号>/index.html  每颗芯片的引脚页
.github/workflows/pages.yml 推送到 main 后自动部署 GitHub Pages
```

## 添加新芯片

1. 复制 `chips/ch32v003f4p6/` 为 `chips/<新型号小写>/`，修改里面的引脚数据 `P`、资源表和接线表。
2. 在首页 `index.html` 的 `CHIPS` 列表里加一条记录。
3. 推送到 `main`，GitHub Actions 会自动发布。

纯静态 HTML，无需构建；本地直接用浏览器打开 `index.html` 即可预览。

> 引脚功能整理自厂商引脚图，设计电路前请以官方数据手册为准。
