# 股票新闻事件分析 Skills

让 AI 大模型直接调用专业金融数据的 Agent Skill，对 A 股个股进行多维度新闻事件分析。基于**新闻、研报、评级、行情、回购、分红**六层数据输出结构化新闻事件分析报告。

数据由 [今日投资数据市场](https://data-api.investoday.net) 提供，20 年金融数据积累，腾讯投资、毕马威 KPMG 金融科技 50 强认证。

---

## 快速开始

### 1. 获取 API Key

前往 [今日投资数据平台](https://data-api.investoday.net/login) 注册并创建 API Key。

### 2. 安装依赖

```bash
pip install -r requirements.txt
```

### 3. 配置 API Key

```bash
cp .env.example .env
# 编辑 .env，填入：INVESTODAY_API_KEY=your_key_here
```

### 4. 安装 Skill

将 `skills/` 目录复制到对应平台的 Skills 目录：

```bash
# Cursor — 个人级（适用所有项目）
cp -r skills/ ~/.cursor/skills/stock-news-event-analysis/

# Cursor — 项目级
cp -r skills/ .cursor/skills/stock-news-event-analysis/

# Claude Code
cp -r skills/ ~/.claude/skills/stock-news-event-analysis/

# OpenClaw
cp -r skills/ ~/.openclaw/workspace/skills/stock-news-event-analysis/
```

重启客户端后，AI 自动加载该 Skill。

---

## 功能特性

### 核心功能

- **六层事件分析**：新闻、研报、评级、行情、回购、分红
- **结构化报告输出**：一句话结论、事件画像总览、亮点与风险、详细分析、观察点
- **自动意图识别**：自动识别股票代码/名称，标准化为 6 位 A 股代码
- **合规风控**：不输出买卖建议、目标价、交易指令，仅做事件状态描述

### 分析维度

| 维度 | 数据窗口 | 核心指标 |
|------|----------|----------|
| 核心事件识别 | 近 30 天 | 公司/行业/宏观/行情新闻 |
| 情绪与影响判断 | 近 30 天 | 新闻情绪、影响路径 |
| 专业观点验证 | 近 90 天 | 研报舆情、机构评级 |
| 市场反应 | 实时 | 个股涨跌幅、板块联动 |
| 公司行动 | 近 365 天 | 回购计划、分红派息 |

---

## 使用示例

### 输入示例

```
分析 000977 最近新闻
浪潮信息最近有什么消息
帮我看看 600519 的事件面
分析 sz000001 最近的催化
```

### 输出示例

```markdown
# 浪潮信息（000977）新闻事件分析报告

## 🧭 一句话结论
**公司当前事件面状态为事件驱动偏正面，核心特征是公司新闻催化积极，机构研报验证较强。**

## 🪪 事件画像总览

| 维度 | 核心关注点 | 当前结论 |
|------|------------|----------|
| 核心事件识别 | 最近最重要的公司/行业/宏观/行情事件 | 公司发布业绩预告，行业政策利好 |
| 情绪与时效性 | 整体偏利多/中性/利空，事件是否仍在发酵 | 偏利多，事件正在发酵 |
| 专业观点验证 | 研报舆情、机构评级是否支持事件逻辑 | 机构研报验证较强 |
| 市场反应与综合判断 | 股价、板块、成交是否验证事件影响 | 市场反应积极 |

...
```

---

## 数据覆盖

本 Skill 调用以下 InvestToday MCP 工具（共 9 次固定调用）：

| 工具名 | 用途 | 调用次数 |
|--------|------|----------|
| `list_entity_related_news` | 实体相关新闻（公司/行业/宏观/行情） | 4 |
| `list_research_sentiment` | 研报舆情（近 90 天） | 1 |
| `list_report_stock_forecast_ratings` | 个股报告预测评级（近 90 天） | 1 |
| `get_stock_realtime_quote_merge` | 实时行情及板块联动 | 1 |
| `list_stock_repurchase_plans` | 股份回购计划（近 365 天） | 1 |
| `list_stocks_dividends` | 分红派息信息（近 365 天） | 1 |

---

## 输出模板

报告严格遵循以下结构（7 个二级标题）：

1. **🧭 一句话结论** - 整体事件面状态与核心特征
2. **🪪 事件画像总览** - 四维表格对比
3. **✅ 当前亮点** - 1-3 条积极信号
4. **⚠️ 当前风险** - 1-3 条风险因素
5. **🔍 详细事件分析** - 四层深度解析
   - 核心事件识别
   - 事件情绪与影响判断
   - 专业观点与市场验证
   - 综合判断
6. **👀 下一期重点观察** - 1-3 个观察点
7. **🛡️ 风险提示** - 合规声明

---

## 合规说明

- ✅ 仅描述事件状态、影响方向、验证强弱
- ✅ 输出风险来源和后续跟踪点
- ❌ 不输出买卖建议、目标价、止盈止损
- ❌ 不输出仓位配置、短线操作建议
- ❌ 不展示内部评分、计算过程

> 本 Skill 提供的金融数据仅供参考，不构成投资建议。请遵守相关法律法规和交易所规定，合法合规使用数据。

---

## 相关链接

- [今日投资数据市场](https://data-api.investoday.net/hub?url=%2Fapidocs%2Fai-native-financial-data)
- [常见问题](https://data-api.investoday.net/hub?url=%2Fapidocs%2Ffaq)
- [联系我们](https://data-api.investoday.net/hub?url=%2Fapidocs%2Fcontact-me)

---

## License

MIT
