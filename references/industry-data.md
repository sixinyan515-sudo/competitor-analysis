# 行业数据参考模板

本文件存放各行业的参考数据结构和示例，供skill生成报告时参考。

## 通用数据结构

### 公司基本面数据字段

```yaml
company_name:
  region: "所属国家/地区"
  entity: 
    - "公司主体"
    - "归属关系"
    - "母公司"
  team:
    - "核心成员"
    - "背景经历"
    - "核心优势"
  funding:
    round: "融资轮次"
    amount: "融资金额"
    date: "融资时间"
    total: "累计融资"
  investors:
    lead: "领投方"
    followers: "跟投方"
    attributes: "资本属性"
  listed: "是否上市"
  assessment: "基本面判断"
```

### 商务成熟度数据字段

```yaml
company_name:
  mau: "用户规模/MAU"
  arr: "ARR/收入能力"
  financial_support: "上市情况/财务支撑"
  pricing: "定价与收费模式"
  validation: "客户验证/市场验证"
  ecosystem: "生态与平台协同"
  assessment: "商务成熟度判断"
```

### 行业集中度分析维度

```yaml
market_concentration:
  tiers:
    first: "第一梯队："
    second: "第二梯队："
    third: "第三梯队："
  capital_concentration: "头部资本分布"
  revenue_concentration: "收入分布"
  user_concentration: "用户分布"
  judgment: "集中度判断（高/中/低）"
  trend: "未来趋势"
```

### 深度对比矩阵评分维度

```yaml
comparison_matrix:
  dimensions:
    - product_capability: # 产品能力
        weight: 0.25
        criteria: ["功能完整度", "场景覆盖", "稳定性"]
    - tech_strength: # 技术实力
        weight: 0.20
        criteria: ["技术先进性", "研发团队", "专利/创新"]
    - commercialization: # 商业化
        weight: 0.20
        criteria: ["收入规模", "盈利模式", "定价竞争力"]
    - user_experience: # 用户体验
        weight: 0.15
        criteria: ["易用性", "界面设计", "客户满意度"]
    - ecosystem: # 生态整合
        weight: 0.10
        criteria: ["平台协同", "第三方集成", "开发者生态"]
    - support_service: # 支持服务
        weight: 0.10
        criteria: ["客户服务", "技术支持", "培训/文档"]
  scoring: "1-5星，5星为行业顶尖"
```

### 雷达图数据维度

```yaml
radar_chart:
  dimensions:
    - core_function: "核心功能完整度"
    - usability: "易用性/体验"
    - technology: "技术先进性"
    - price_competitive: "价格竞争力"
    - customer_support: "客户支持"
    - market_share: "市场占有率"
  scale: "1-5分"
  format: "表格数据可直接用于Excel/PPT雷达图"
```

### 关键能力对比清单模板

```yaml
capability_checklist:
  format: "表格形式"
  columns: ["能力项", "竞品1", "竞品2", "竞品3", "领先者"]
  symbols:
    supported: "✅ 支持"
    partial: "⚠️ 部分支持"
    unsupported: "❌ 不支持"
    exclusive: "✨ 独有"
    basic: "📋 基础版"
    advanced: "🔥 高级版"
```

---

## AI营销视频生成行业数据示例

### 主要竞品数据

| 公司 | 融资总额 | ARR | MAU | 所属国家 |
|-----|---------|-----|-----|---------|
| Creatify | $23M | $10M+ | 150万+ | 美国 |
| TopView | $14M | 未公开 | 未公开 | 新加坡 |
| Pippit AI | 集团资源 | 未公开 | CapCut生态 | 中国 |
| 蝉镜 | 未独立融资 | 未公开 | 未公开 | 中国 |
| Accio Work | 集团资源 | 未公开 | 1000万+ | 中国 |
| Highlight AI | $40M | 未公开 | 50万+ | 美国 |
| inSai | 种子轮 | 未公开 | 未公开 | 中国 |

### 市场集中度判断

- **当前状态**：中度集中
- **第一梯队**：Creatify（商业化标杆）、Pippit AI（平台生态）、Accio Work（平台资源）
- **第二梯队**：TopView（出海高潜）、蝉镜（国内场景）
- **第三梯队**：inSai（垂直场景）、Highlight AI（技术标杆）
- **趋势**：未来集中趋势预计增强

---

## 其他行业数据模板

### SaaS行业

| 公司 | 融资 | ARR | 客户数 | 定价模式 |
|-----|------|-----|--------|---------|
| | | | | |

### 新能源汽车

| 品牌 | 市值/估值 | 销量 | 车型 | 价格区间 |
|-----|----------|------|------|---------|
| | | | | |

### 电商平台

| 平台 | GMV | 用户数 | 商家数 | 核心模式 |
|-----|-----|--------|--------|---------|
| | | | | |

---

## 数据来源说明

- 融资数据：Crunchbase、公司官网、公开报道
- 收入数据：公司公告、行业报告
- 用户数据：公司披露、第三方统计
- 市场数据：行业研究报告、券商分析
