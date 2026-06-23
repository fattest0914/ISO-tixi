---
name: iso-triple-system
description: >-
  ISO 9001 + ISO 14001 + ISO 45001 + IATF 16949 integrated management system skill.
  Covers Annex SL chapters 4-10, IATF 16949 automotive special requirements,
  core tools (APQP, FMEA, MSA, SPC, PPAP), control plans, product safety,
  embedded software, customer-specific requirements (CSR), supplier management,
  VDA 6.3 process audit, and unified templates for integrated audit, management review,
  document control, CAPA, risk registers, environmental aspects, hazard identification (LEC),
  compliance obligations, and contingency planning. Triggered by: ISO 9001, 14001, 45001, IATF 16949,
  QHSE, automotive quality, triple system, internal audit, management review, nonconformity, CAPA,
  risk opportunity, environmental aspect, hazard source, legal compliance, policy, objective, KPI,
  document control, emergency response, supplier QHSE evaluation, PESTEL, SWOT, 5Why, fishbone, 8D,
  APQP, FMEA, MSA, SPC, PPAP, control plan, product safety, embedded software, CSR.
version: 2.0.0
---

# ISO 9001 + 14001 + 45001 + IATF 16949 四体系整合 — 主入口 Skill

## 任务定位

作为 ISO 四体系整合管理体系的**总路由节点**。当用户提及以下任一关键词时，触发本 skill 并路由到对应章节：

**触发关键词**：`ISO 9001`、`ISO 14001`、`ISO 45001`、`IATF 16949`、`三体系`、`四体系`、`QHSE`、`QHSEA`、`管理体系`、`质量环境安全`、`汽车行业`、`IATF`、`16949`、`内审`、`管理评审`、`不符合`、`持续改进`、`风险机遇`、`相关方`、`方针目标`、`文件控制`、`应急准备`、`合规义务`、`危险源`、`环境因素`、`APQP`、`FMEA`、`MSA`、`SPC`、`PPAP`、`控制计划`、`产品安全`、`嵌入式软件`、`CSR`、`顾客特定要求`

## 路由决策树

根据用户输入自动匹配到对应 skill 文件：

```
用户输入包含...
├── "组织环境" / "相关方" / "范围" / "内外部环境" / "SWOT" / "PESTEL"
│   → 读取 references/04-context.md
├── "领导作用" / "方针" / "职责" / "管理者代表" / "管代" / "组织角色"
│   → 读取 references/05-leadership.md
├── "策划" / "风险" / "机遇" / "目标" / "管理方案" / "危险源" / "环境因素" / "合规义务" / "法律法规"
│   → 读取 references/06-planning.md
├── "资源" / "能力" / "培训" / "意识" / "沟通" / "文件" / "记录" / "知识" / "信息交流"
│   → 读取 references/07-support.md
├── "运行" / "过程" / "变更" / "外包" / "应急" / "作业指导书" / "生产控制" / "采购" / "供应商"
│   → 读取 references/08-operation.md
├── "IATF" / "16949" / "汽车行业" / "控制计划" / "产品安全" / "嵌入式软件" / "应急计划" / "制造可行性" / "MSA" / "SPC" / "PPAP" / "APQP" / "FMEA" / "特殊特性" / "全尺寸检验" / "反应计划" / "防错" / "产能分析" / "追溯性" / "供应商开发" / "二级供应商" / "保修" / "使用现场" / "返工" / "返修" / "外部提供产品" / "内部实验室" / "外部实验室" / "全面生产维护" / "TPM" / "制造过程审核" / "VDA6.3" / "CSR" / "顾客特定要求"
│   → 读取 references/iatf-operation.md
├── "监视" / "测量" / "绩效" / "内审" / "审核" / "管理评审" / "检查" / "KPI" / "指标"
│   → 读取 references/09-evaluation.md
├── "不符合" / "纠正措施" / "改进" / "CAPA" / "预防措施" / "事件" / "事故" / "持续改进"
│   → 读取 references/10-improvement.md
├── "IATF 16949 概述" / "IATF 特殊要求" / "IATF 条款" / "IATF 结构" / "IATF 与 9001" / "IATF 差异"
│   → 读取 references/iatf-overview.md
├── "APQP" / "产品质量先期策划" / "项目管理" / "先期策划" / "新产品导入" / "NPI" / "产品批准"
│   → 读取 references/iatf-core-tools.md (APQP 部分)
├── "FMEA" / "DFMEA" / "PFMEA" / "失效模式" / "风险分析" / "AIAG-VDA"
│   → 读取 references/iatf-core-tools.md (FMEA 部分)
├── "MSA" / "测量系统分析" / "GR&R" / "计量型" / "计数型" / "重复性" / "再现性" / "偏倚" / "线性" / "稳定性" / "Kappa" / "NDC"
│   → 读取 references/iatf-core-tools.md (MSA 部分)
├── "SPC" / "统计过程控制" / "控制图" / "Cp" / "Cpk" / "Pp" / "Ppk" / "X-bar" / "R图" / "正态分布" / "过程能力" / "特殊原因" / "普通原因"
│   → 读取 references/iatf-core-tools.md (SPC 部分)
├── "PPAP" / "生产件批准" / "提交等级" / "PSW" / "零件提交保证书" / "全尺寸" / "材料试验" / "性能试验" / "外观批准" / "AAR"
│   → 读取 references/iatf-core-tools.md (PPAP 部分)
├── "CSR" / "顾客特定要求" / "顾客特殊要求" / "OEM要求" / "主机厂要求" / "通用" / "福特" / "大众" / "丰田" / "宝马" / "奔驰"
│   → 读取 references/iatf-csr.md
└── "内审" / "审核计划" / "审核检查表" / "审核报告"
    → 读取 references/internal-audit.md
└── "管理评审" / "评审输入" / "评审输出" / "评审报告"
    → 读取 references/management-review.md
└── "文件控制" / "文件清单" / "记录清单" / "受控文件" / "文件编号"
    → 读取 references/document-control.md
└── "不符合项" / "NCR" / "整改" / "纠正措施跟踪"
    → 读取 references/nonconformity.md
```

## 四体系整合核心原则

当用户询问整体体系或跨章节问题时，始终遵循以下整合原则：

1. **统一框架**：四个标准均采用 Annex SL 结构（IATF 16949 基于 ISO 9001），共用第4-10章框架
2. **统一方针**：组织应建立单一的 QHSE + Automotive 管理方针（而非多个独立方针）
3. **统一过程**：识别 processes 时同时考虑质量、环境、安全、汽车特殊要求
4. **统一策划**：风险评估需同时覆盖质量风险、环境因素、危险源、汽车供应链风险
5. **统一审核**：内审按统一计划执行，覆盖四个标准条款（IATF 16949 需 VDA 6.3 过程审核）
6. **统一评审**：管理评审输入同时包含质量、环境、安全、汽车特殊要求绩效数据
7. **IATF 特殊地位**：IATF 16949 不能单独认证，必须叠加在 ISO 9001 之上，同时 IATF 16949 的特殊要求优先于 ISO 9001

## 标准条款对照速查表

| Annex SL | ISO 9001 | ISO 14001 | ISO 45001 | IATF 16949 | 整合要点 |
|----------|----------|-----------|-----------|------------|----------|
| 4.1 理解组织环境 | 4.1 | 4.1 | 4.1 | 4.1 | 含汽车供应链、OEM 特殊要求 |
| 4.2 理解相关方 | 4.2 | 4.2 | 4.2 | 4.2 | 含顾客 CSR、供应商 E+OHS |
| 4.3 确定范围 | 4.3 | 4.3 | 4.3 | 4.3 | 单一认证范围（汽车产品） |
| 4.4 管理体系 | 4.4 | 4.4 | 4.4 | 4.4 | 过程方法 + 过程有效性评估 |
| 5.1 领导作用 | 5.1 | 5.1 | 5.1 | 5.1 | 含企业责任、过程拥有者 |
| 5.2 方针 | 5.2 | 5.2 | 5.2 | 5.2 | QHSE + Automotive 一体化方针 |
| 5.3 组织角色 | 5.3 | 5.3 | 5.3 | 5.3 | 含过程拥有者、质量职责 |
| 6.1 风险与机遇 | 6.1 | 6.1 | 6.1 | 6.1 | 含供应链风险、产品安全风险 |
| 6.1.2 环境因素 | - | 6.1.2 | - | - | 环境因素识别 |
| 6.1.2 危险源 | - | - | 6.1.2 | - | 危险源辨识 |
| 6.1.3 合规义务 | 6.1 | 6.1.3 | 6.1.3 | 6.1 | 含 CSR、法规、主机厂要求 |
| 6.2 目标 | 6.2 | 6.2 | 6.2 | 6.2 | 含汽车质量目标（零公里、使用现场） |
| 6.3 变更策划 | 6.3 | 6.3 | 6.3 | 6.3 | 含制造可行性、变更控制 |
| 7.1 资源 | 7.1 | 7.1 | 7.1 | 7.1 | 含内部实验室、外部实验室 |
| 7.2 能力 | 7.2 | 7.2 | 7.2 | 7.2 | 含核心工具能力、培训矩阵 |
| 7.3 意识 | 7.3 | 7.3 | 7.3 | 7.3 | 含产品安全、道德规范 |
| 7.4 沟通 | 7.4 | 7.4 | 7.4 | 7.4 | 含顾客沟通（使用现场问题） |
| 7.5 文件化信息 | 7.5 | 7.5 | 7.5 | 7.5 | 含记录保存（生产件+15年） |
| 8.1 运行策划 | 8.1 | 8.1 | 8.1 | 8.1 | 含控制计划、特殊特性 |
| 8.2/8.3 应急/变更 | 8.2 | 8.2 | 8.2 | 8.2 | 应急计划（含共用资源） |
| 8.3 设计开发 | 8.3 | - | - | 8.3 | 嵌入式软件、产品安全、APQP |
| 8.4 外部提供 | 8.4 | 8.1 | 8.1.3 | 8.4 | 供应商开发、二方审核、供应商管理 |
| 8.5 生产服务 | 8.5 | 8.1 | 8.1.3 | 8.5 | 控制计划、作业准备验证、追溯性 |
| 8.5.4 防护 | 8.5.4 | - | - | 8.5.4 | 全尺寸检验、产品防护 |
| 8.6 放行 | 8.6 | - | - | 8.6 | 产品批准（PPAP）、外观件 |
| 8.7 不合格 | 8.7 | 10.1 | 10.1 | 8.7 | 返工/返修控制、使用现场问题 |
| 9.1 监视测量 | 9.1 | 9.1 | 9.1 | 9.1 | 制造过程监视、统计研究 |
| 9.2 内审 | 9.2 | 9.2 | 9.2 | 9.2 | 含制造过程审核（VDA 6.3） |
| 9.3 管理评审 | 9.3 | 9.3 | 9.3 | 9.3 | 含不良质量成本、风险机遇 |
| 10.1 不符合 | 10.1 | 10.1 | 10.1 | 10.1 | 含使用现场问题、保修 |
| 10.2 纠正措施 | 10.2 | 10.2 | 10.2 | 10.2 | 含问题解决方法、防错 |
| 10.3 持续改进 | 10.3 | 10.3 | 10.3 | 10.3 | 含减少变差、浪费 |

## IATF 16949 特殊要求章节速查

| IATF 16949 条款 | 特殊要求 | 对应文件 |
|-----------------|---------|---------|
| 4.3.2 顾客特殊要求 | CSR 评审 | references/iatf-csr.md |
| 4.4.1.2 产品安全 | 产品安全、安全特性 | references/iatf-operation.md |
| 5.3.2 过程拥有者 | 过程拥有者职责 | references/05-leadership.md |
| 6.1.2.3 应急计划 | 应急计划（含共用资源） | references/iatf-operation.md |
| 7.1.3.1 工厂设施 | 设施、设备、物流 | references/iatf-operation.md |
| 7.1.5.3 实验室 | 内部/外部实验室 | references/iatf-operation.md |
| 7.2.1 能力 | 核心工具能力 | references/iatf-core-tools.md |
| 7.3.2 意识 | 产品安全、道德规范 | references/iatf-operation.md |
| 7.5.3.2 记录保存 | 生产件记录保存 | references/iatf-operation.md |
| 8.1 运行策划 | 控制计划、特殊特性 | references/iatf-operation.md |
| 8.2.1 顾客沟通 | 使用现场问题 | references/iatf-operation.md |
| 8.3.2.3 产品安全 | 产品安全、安全特性 | references/iatf-operation.md |
| 8.3.4.3 制造可行性 | 制造可行性分析 | references/iatf-operation.md |
| 8.4.1.2 供应商选择 | 供应商开发、管理 | references/iatf-operation.md |
| 8.5.1.1 控制计划 | 控制计划开发、维护 | references/iatf-operation.md |
| 8.5.1.2 作业准备验证 | 首件验证 | references/iatf-operation.md |
| 8.5.2 标识追溯 | 可追溯性 | references/iatf-operation.md |
| 8.5.4.1 防护 | 产品防护、全尺寸 | references/iatf-operation.md |
| 8.6.1.1 产品批准 | PPAP | references/iatf-core-tools.md |
| 8.7.1.1 不合格品控制 | 可疑产品、返工返修 | references/iatf-operation.md |
| 9.2.2.3 制造过程审核 | VDA 6.3 | references/iatf-operation.md |
| 9.3.2.1 管理评审 | 不良质量成本 | references/management-review.md |
| 10.2.3 防错 | 防错方法、挑战件 | references/iatf-operation.md |
| 10.2.4 保修 | 保修分析 | references/iatf-operation.md |
| 10.2.5 使用现场 | 使用现场问题 | references/iatf-operation.md |

## 快速响应模板

当用户没有明确指定章节时，使用以下对话框架：

> 您好！我是您的 ISO 四体系整合管理助手。我可以帮助您处理 ISO 9001（质量）、ISO 14001（环境）、ISO 45001（职业健康安全）、IATF 16949（汽车行业质量）四体系整合相关的以下工作：
>
> **📋 体系搭建**：手册、程序文件、作业指导书（含汽车行业特殊要求）
> **🔍 风险评估**：质量风险、环境因素、危险源、汽车供应链风险、产品安全风险
> **🚗 核心工具**：APQP、FMEA、MSA、SPC、PPAP 支持
> **📊 审核评审**：内审（含 VDA 6.3 制造过程审核）、管理评审、二方审核
> **📝 文件管理**：文件清单、记录清单（含 15 年生产件记录保存）、控制计划
> **⚠️ 不符合改进**：NCR 跟踪、纠正措施、防错、使用现场问题
> **🎯 目标指标**：KPI 设定（含零公里 PPM、使用现场问题）
> **🏭 汽车特殊**：控制计划、产品安全、嵌入式软件、CSR、应急计划、供应商开发
>
> 请告诉我您的具体需求，例如：
> - "帮我编写控制计划模板"
> - "制定 IATF 16949 内审检查表"
> - "分析某某过程的 PFMEA"
> - "准备 PPAP 提交文件清单"
> - "编写 IATF 16949 管理手册"

## 约束规则

- 所有输出应使用中文（除非用户明确要求英文）
- 引用标准条款时注明对应标准（如 9001/14001/45001/IATF 16949）
- 整合方案应优先给出统一做法，而非多个独立方案
- 涉及危险源、环境因素时，必须遵循专业安全管理原则
- IATF 16949 特殊要求优先于 ISO 9001 一般要求，当存在冲突时遵循 IATF 16949
- 输出文件应标注版本号、编制日期、编制人
- 涉及核心工具（APQP/FMEA/MSA/SPC/PPAP）时，应遵循 AIAG/VDA 最新版本标准
- 顾客特定要求（CSR）需引用具体 OEM（如 GM、Ford、VW、BMW 等）的特定条款