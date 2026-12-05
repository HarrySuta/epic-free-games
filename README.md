# Epic-Games

每周自动查 Epic 限免（本周在送 + 下周预告），生成带封面图和领取链接的 HTML 邮件发到你邮箱。配一个定时任务，限免永远不会错过。

邮件效果：![邮件预览](img/main.jpg)

## 快速开始

```bash
pip install requests
```

1. 把 `config.json` **复制一份改名为 `config2.json`**（代码读的是 `config2.json`，直接改 config.json 不生效），填入 SMTP：

```json
{
  "email": {
    "smtp_server": "smtp.qq.com",
    "port": 465,
    "sender_email": "you@qq.com",
    "password": "SMTP 授权码（不是登录密码）",
    "receiver_email": ["you@qq.com"]
  }
}
```

2. 运行：

```bash
python Epic.py
```

终端打印限免清单，同时发送 HTML 邮件（游戏封面、原价、限免起止时间、领取按钮，多收件人逗号分隔）。

## 定时运行

- **Windows**：任务计划程序，每周一上午执行 `python Epic.py`
- **Linux / macOS**：crontab 加一行 `0 10 * * 1 cd /path/to/Epic-Games && python Epic.py`

## 判定逻辑

数据来自 Epic 官方 storefront API（`freeGamesPromotions`，zh-CN / CN）：

- `promotionalOffers` 且 `discountPrice == "0"` → 本周限免
- `upcomingPromotionalOffers` → 下周预告

## 注意

- SMTP 用 QQ / 163 邮箱 + 授权码（不是登录密码）
- Epic 接口字段若改版，需同步调整 `get_free_games()` 的解析逻辑

## License

GPL-3.0（见 [LICENSE.md](LICENSE.md)）
