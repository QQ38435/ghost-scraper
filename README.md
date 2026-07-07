# Ghost Scraper — 隐身反爬采集

Hermes Skill：绕过防盗链、反爬虫、频率限制、Cookie 认证，实现无感批量数据采集。

## 安装

```bash
hermes skills install https://github.com/QQ38435/ghost-scraper
```

## 功能

| 能力 | 说明 |
|---|---|
| 防盗链绕过 | Referer 注入、Nginx valid_referers 绕过 |
| Cookie 注入 | 从浏览器一键导出 → Session 自动管理 |
| 频率控制 | 随机延时 + 指数退避重试 |
| 请求头伪装 | UA、Accept、Sec-Ch-Ua 全量伪造 |
| Anti-Bot | Playwright stealth、webdriver 隐藏 |
| 通用模板 | GhostScraper 类，换 URL 即用 |

## 实战案例

- 彼岸图网 4K 壁纸：403 → Referer 绕过 → Cookie 登录 → API 下载原图

⚠ 仅用于公开数据采集、个人账号、安全测试。禁止破解付费墙。
