---
name: openrouter-rankings
description: |
  查询 OpenRouter 模型排行榜。支持综合榜、编程、法律、营销等多个分类。
  
  触发场景：
  (1) 用户要求查 OpenRouter 榜单/模型排行
  (2) 问"最好的编程模型是哪个"、"中文模型排行"
  (3) 用户要求更新榜单数据
  
  前置条件：本地服务需在 http://localhost:3001 运行（~/dev/rankings）
---

# OpenRouter Rankings

本地 API 服务：`http://localhost:3001`（后台运行，修复了 Playwright 兼容性问题）

## 可用分类

| 分类 | API 路径 |
|------|---------|
| 综合榜 | `/api/rankings/all` |
| 编程 | `/api/rankings/programming` |
| 角色扮演 | `/api/rankings/roleplay` |
| 营销/SEO | `/api/rankings/seo` 或 `/api/rankings/marketing` |
| 法律 | `/api/rankings/legal` |
| 金融 | `/api/rankings/finance` |
| 健康 | `/api/rankings/health` |
| 科技 | `/api/rankings/technology` |
| 科学 | `/api/rankings/science` |
| 学术 | `/api/rankings/academia` |

## 使用方式

### 查询榜单
用 `exec` 执行 curl 调用，返回 JSON 后格式化输出给用户：

```bash
curl -s http://localhost:3001/api/rankings/all
curl -s http://localhost:3001/api/rankings/programming
```

**输出格式要求：** 必须包含以下四列：
1. **排名** - rank 字段
2. **公司** - 从 link 字段提取（如 `/xiaomi/mimo-v2-pro` → `Xiaomi`）
3. **模型名** - name 字段（去掉公司前缀，如 `Xiaomi / MiMo-V2-Pro` → `MiMo-V2-Pro`）
4. **Token量** - 30天使用量，单位：B(十亿)/M(百万)
5. **变化** - tokenChangePercent，相比上次抓取的变化百分比

### Token量说明
- 单位：B = 十亿（billion），M = 百万（million）
- 如 `995.0B` = 995 billion tokens
- 指该模型最近30天在 OpenRouter 上的总使用量

### 公司提取逻辑
从 `link` 字段提取：公司名 = link.split('/')[1]
- `/xiaomi/mimo-v2-pro` → Xiaomi
- `/anthropic/claude-3.5-sonnet` → Anthropic
- `/deepseek/deepseek-v3` → DeepSeek

### 格式化输出模板
```
📊 OpenRouter {分类名}榜（共 N 条）
======================================================================
 1. [公司名] 模型名                    995.0B     +2%
```

**注意：** 忽略 rank 为 None 或 name 为空 的脏数据行。

### 更新榜单
手动触发重新抓取：

```bash
curl -s http://localhost:3001/api/scrape
```

## 服务管理

启动服务：
```bash
cd ~/dev/rankings && ~/.bun/bin/bun run src/server.ts
```

检查服务是否运行：
```bash
curl -s http://localhost:3001/api/rankings/all > /dev/null && echo "服务正常" || echo "服务未运行"
```