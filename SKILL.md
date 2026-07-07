---
name: ghost-scraper
description: 隐身反爬采集 — 绕过防盗链、反爬虫、频率限制、Cookie 认证，实现无感批量数据采集。Use when scraping websites with anti-bot, hotlink protection, rate limiting, or login-gated downloads.
---

# Ghost Scraper — 隐身反爬采集

## 防盗链绕过

```python
headers = {"Referer": "https://目标网站.com/"}
resp = requests.get(image_url, headers=headers)
```

| 策略 | 绕过 |
|---|---|
| 空 Referer 拒绝 | 填来源页 URL |
| Nginx valid_referers | 用同级页面做 Referer |
| CDN 鉴权 token | 从 JS 提取 token 算法 |

## Cookie 注入

```python
session = requests.Session()
for pair in cookie_str.split("; "):
    k, v = pair.split("=", 1)
    session.cookies.set(k, v)
```

获取: F12 → Console → `copy(document.cookie)`

## 频率控制

```python
import time, random
time.sleep(random.uniform(1, 3))

def retry_with_backoff(func, max_retries=5):
    for i in range(max_retries):
        try:
            resp = func()
            if resp.status_code == 429:
                time.sleep(2 ** i)
                continue
            return resp
        except:
            time.sleep(2 ** i)
```

## Header 伪装

```python
DEFAULT_HEADERS = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/120",
    "Accept": "text/html,application/xhtml+xml",
    "Accept-Language": "zh-CN,zh;q=0.9",
    "Sec-Ch-Ua": '"Chromium";v="120"',
}
```

## Anti-Bot

```python
# Playwright 隐身
page.add_init_script("""
    Object.defineProperty(navigator, 'webdriver', {get: () => false});
""")
```

## 通用模板

```python
class GhostScraper:
    def __init__(self, base_url, cookie=None):
        self.base = base_url
        self.session = requests.Session()
        self.session.headers.update({"Referer": base_url})
        if cookie:
            for p in cookie.split("; "):
                k,v = p.split("=",1)
                self.session.cookies.set(k,v)
    
    def get(self, url, delay=(1,3)):
        time.sleep(random.uniform(*delay))
        return self.session.get(urljoin(self.base, url))
    
    def download(self, url, path):
        with open(path, "wb") as f:
            f.write(self.session.get(url).content)
        return os.path.getsize(path)
```

## Debug

```python
# 对比 curl
# curl -v URL -H "Referer:..." → 逐头对比

# 打印完整请求
print(resp.request.headers)
```

## 实战：彼岸图网

```
1. 直接访问 → 403 → 加 Referer → 200
2. 原图 → Cookie + /e/extend/netbiandownload.php?id=xxx → msg=6 → 真实链接
3. 频率 → 1-2秒间隔
```

⚠ 仅用于公开数据采集、个人账号、安全测试。禁止破解付费墙。
