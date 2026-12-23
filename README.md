# Shadowrocket Claude 全套防风控分流模块 (2026-12)

收录 Claude / Anthropic 核心、客服 (Intercom)、监控 (Datadog / Sentry)、支付与反欺诈 (Stripe / Sift)、人机验证 (Cloudflare / hCaptcha)、KYC 身份核验 (Persona / Yoti) 及埋点统计 (Statsig / Fathom) 共 **38 个域名 + 4 个 IP 段（42 条规则）**。

## 文件说明

- `claude.module`：**推荐导入**。支持 `#!arguments` 参数化配置，默认全部走 `PROXY`；若你在小火箭里建了专门的固定出口策略组（例如 `Claude`），可在「配置 -> 模块 -> 点击本模块 -> 参数」中把 `policy` 改为 `Claude`，无需改动文件。
- `claude-proxy.module`：无参数纯静态版，直接写死 `PROXY`，兼容极老版本客户端。
- `claude.list`：`RULE-SET` 规则集格式，方便在自定义 `.conf` 配置文件中通过 `RULE-SET,<URL>,Claude` 引用。

## 手机端 Shadowrocket 导入与防坑要点

1. **导入链接（推送到 `MugiSuika/shadowrocket-claude` 后可用）**：
   - Raw 地址：
     ```text
     https://raw.githubusercontent.com/MugiSuika/shadowrocket-claude/main/claude.module
     ```
   - 手机 Safari 一键唤起小火箭安装：
     ```text
     shadowrocket://install?module=https://raw.githubusercontent.com/MugiSuika/shadowrocket-claude/main/claude.module
     ```
2. **调整模块顺序（关键）**：
   - 打开小火箭 **配置 -> 模块**，**长按本模块拖动到列表最顶部**（排在所有去广告模块之上，防止去广告规则把 `us.sentry.io` 等域名 `REJECT` 掉）。
3. **固定单一出口**：
   - 若小火箭全局只有一个家宽节点，默认 `PROXY` 即可；
   - 若订阅中有多个地区节点且主策略开启了自动测速切换，建议在「配置 -> 编辑配置 -> 策略组」新建一个固定单节点的策略组（如 `Claude`），再在本模块的「参数」中将 `policy` 填为 `Claude`。
