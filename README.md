# 威软访客 - WordPress 智能流量分析插件

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/wordpress)](https://github.com/weiruankeji2025/wordpress)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![官网](https://img.shields.io/badge/官网-weiruan.org-blue)](https://weiruan.org)

一款完全开源免费、专业现代化的 WordPress 流量和访客分析工具，提供详尽的数据分析和精美的可视化界面。

## 功能亮点

- **完全开源免费**：无任何付费功能限制，永久免费使用
- **隐私友好**：所有数据存储在您自己的服务器，不依赖第三方服务
- **轻量高效**：对网站性能影响极小，追踪脚本仅数 KB
- **核心分析**：独立访客 / 新访客 / 回访访客统计、页面浏览量、会话数 / 跳出率 / 平均时长、趋势图表
- **流量来源分析**：直接访问、搜索引擎详细列表（Google、百度、Bing、搜狗、360、神马等，含名称/图标/网址）、社交媒体来源、外部链接引荐、UTM 参数完整支持
- **访客画像**：IP 地址显示、国家/省份/城市三级定位与地区排行榜、设备品牌型号识别（Apple、Samsung、华为、小米等）、设备类型、浏览器与操作系统分布、屏幕分辨率
- **实时监控**：当前在线访客数量、实时访客列表、热门页面实时排名、地理分布可视化
- **页面级分析**：热门页面排行、入口/出口页面、页面停留时间、滚动深度追踪
- **3D 可视化界面**：3D 立体卡片、渐变色主题、悬浮交互动效、光泽反射、金银铜牌 TOP3 排行榜
- **其他**：事件追踪（点击、下载、外链）、数据导出（CSV/JSON）、WordPress 仪表板小部件、多时间段对比、自动过滤机器人流量

## 安装 / 使用

系统要求：WordPress 5.0+、PHP 7.4+、MySQL 5.6+。

1. 将 `jeanalytics` 文件夹上传到 `/wp-content/plugins/` 目录
2. 在 WordPress 后台「插件」页面激活插件，插件将自动创建必要的数据库表
3. 在后台菜单找到「威软访客」开始使用

在「威软访客 → 设置」页面可配置：是否追踪已登录用户 / 管理员、排除 IP 地址、数据保留天数、实时刷新间隔、是否显示仪表板小部件。

插件创建的数据表：`wp_jea_visitors`（访客信息）、`wp_jea_pageviews`（页面访问）、`wp_jea_sessions`（会话）、`wp_jea_events`（事件追踪）、`wp_jea_realtime`（实时访客）、`wp_jea_stats_daily` / `wp_jea_stats_pages` / `wp_jea_stats_referrers`（每日/页面/来源统计汇总）。

隐私说明：所有数据存储在您自己的服务器上，不使用任何第三方追踪服务；访客识别使用匿名哈希，不存储敏感个人信息；自动过滤机器人流量。

文件结构（`jeanalytics/`）：主插件文件 `jeanalytics.php`，`includes/` 下含数据库、追踪、AJAX、统计、GeoIP、导出与后台管理类，`assets/` 为后台样式与追踪/交互脚本，`templates/` 为仪表板、实时访客、页面统计、来源统计、访客分析与设置页面模板。

致谢：Chart.js（图表可视化）、免费 GeoIP API（地理位置服务）。

## 相关项目

- [威软工具箱（全部工具）](https://weiruan.org/index.php/tools/)
- [weiruan-web](https://github.com/weiruankeji2025/weiruan-web) — 智能网页分析油猴脚本
- [weiruan-tools](https://github.com/weiruankeji2025/weiruan-tools) — 威软 Toolbox 在线媒体工具箱

## License

[MIT](LICENSE) — 完全开源免费，可自由使用、修改和分发。
