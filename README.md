# fafa-rules
熊猫证券相关分流规则（入金 / 交易）

## 目录结构

- `rules/clash.yaml` — Clash payload 格式
- `rules/list.txt` — 纯文本列表格式

## 当前规则

| 域名 | 备注 | PC | iOS | Android |
|------|------|:--:|:---:|:-------:|
| m.lbkrs.com | 入金 | ✅ | ✅ | ✅ |
| api.lbctrl.com | 交易 | ✅ | ✅ | ✅ |
| geotest.lbkrs.com | 交易-地区检测 |  | ✅ | ✅ |
| *-gl.lbkrs.com | 交易-海外接口（通配） |  |  | ✅ |
