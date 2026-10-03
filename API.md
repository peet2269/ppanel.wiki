# API

全部接口都是 **GET**，返回 JSON，不需要认证（认证在 nginx 那层）。

## GET /api/stats

全量快照。**会触发服务探测**，所以比其它接口慢（约 1 秒，公网探测那条更慢）。

```bash
curl -s localhost:8090/api/stats
```

```jsonc
{
  "ts": 1791049256,
  "cpu": { "percent": 1.5, "cores": 4 },
  "mem": { "total_mb": 1931.4, "used_mb": 876.4, "percent": 45.4 },
  "load": { "load1": 0.42, "load5": 0.38, "load15": 0.35, "cores": 4, "level": "ok", "verdict": "…" },
  "disk": { "percent": 63.0, "used_gb": 4.1, "total_gb": 6.5, "free_gb": 2.4 },
  "net": { "down_bps": 0, "up_bps": 0, "rx_total": 123, "tx_total": 456, "down_human": "0 B/s", "up_human": "0 B/s" },
  "temps": [ { "label": "cpu", "celsius": 45.0 } ],
  "services": [ { "key": "web", "name": "…", "ok": true, "code": "200", "ms": 12, "home": "…" } ],
  "today": { "requests": 254, "errors": 3, "bytes": 1234567, "bytes_human": "1.2 MB" },
  "sys": { "hostname": "…", "uptime": "12 天 3:45", "os": "…" }
}
```

> 服务探测结果有 **8 秒缓存**，连续调用不会把服务器打满。

## GET /api/history

历史曲线数据。

| 参数 | 说明 |
|---|---|
| 不带 | 内存缓冲，秒级粒度，180 个点（15 分钟） |
| `range=15m` | 落盘，1 分钟粒度 |
| `range=1h` | 落盘，1 小时范围 |
| `range=6h` | 同上 |
| `range=24h` | 同上 |

```bash
curl -s localhost:8090/api/history?range=6h
```

```json
[ { "ts": 1791049056, "cpu": 0.4, "mem": 46.7, "down": 0, "up": 0, "avg_down": 0, "avg_up": 0 } ]
```

- `down` / `up` 是**峰值**（更能反映真实带宽）
- `avg_down` / `avg_up` 是均值

## GET /api/alerts

告警状态。

```bash
curl -s localhost:8090/api/alerts
```

```jsonc
{
  "active": [
    { "key": "disk", "level": "critical", "title": "磁盘空间告急",
      "detail": "根分区已用 93.5%，仅剩 0.80 GB", "ts": 1791044221, "state": "active" }
  ],
  "recent": [ /* 最近 30 条流水，含已恢复的 */ ],
  "thresholds": { "disk_pct": 90, "mem_pct": 92, "load_ratio": 1.6,
                  "cpu_sustained": 95, "cpu_sustain_secs": 120 },
  "ts": 1791044250
}
```

告警类型：

| key | 级别 | 条件 |
|---|---|---|
| `svc:<名字>` | critical | 探测不通 |
| `disk` | critical | 使用率 ≥ `disk_pct` |
| `mem` | warn | 使用率 ≥ `mem_pct` |
| `load` | warn | load1/核数 ≥ `load_ratio` |
| `cpu` | warn | **连续** `cpu_sustain_secs` 秒 ≥ `cpu_sustained` |

**去抖**：同一类 10 分钟内不重复报。恢复正常时会写一条 `state: resolved` 的流水。

## GET /api/authlog

登录日志。

| 参数 | 默认 | 说明 |
|---|---|---|
| `ip` | — | 按 IP 过滤（子串匹配） |
| `limit` | 200 | 最多返回多少条（上限 500） |

```bash
curl -s "localhost:8090/api/authlog?ip=203.0.113.5"
```

```jsonc
{
  "rows": [
    { "ts": "2026-10-04T00:48:18+08:00", "ip": "203.0.113.5", "ok": false,
      "status": 401, "uri": "/", "ua": "curl/8.4.0", "kind": "命令行工具",
      "dur": "0.000", "banned": true }
  ],
  "summary": { "total": 13, "ok": 10, "fail": 3, "ips": 4, "banned": 1 },
  "logpath": "/var/log/nginx/panel-auth.log"
}
```

`kind` 是自动归类的客户端类型：浏览器 / 命令行工具 / 脚本爬虫 / 其它。
`banned` 表示该 IP 当前在 fail2ban 的封禁名单里。

> ⚠️ 需要先按 [[安全加固#② 拿到真实客户端 IP（关键）]] 配好
> `log_format panel_auth`，否则解析不了。

## GET /api/svc

所有服务的详情。**较慢**（每个服务都要探活 + 读 ps）。

```bash
curl -s localhost:8090/api/svc
```

## GET /api/svc/<key>

单个服务详情。未知 key 返回 **404**。

```bash
curl -s localhost:8090/api/svc/chess
```

结构见 [[服务详情]]。

## 状态码

面板自身**只返回 200 / 404 / 500**。
**401 来自 nginx**（认证失败），不是面板发的。
