# BioLTS
## Biomimetic Locomotion Task Set

**中文名称：** 仿生机器人运动基础数据集  
**项目定位：** 面向仿生机器人运动研究的长期、可扩展、可复用数据集与 Benchmark 平台  
**当前基础数据源：** 南大 NC 数据集（暂用名称，正式来源信息以 D0 审计为准）  
**当前重点应用：** Task2Mecha——仿生运动驱动的低自由度平面闭链腿机构逆向设计  
**项目状态：** 数据集建设与实验验证阶段  
**文档版本：** README v0.2-draft

---

# 1. Project Overview

## 1.1 项目简介

BioLTS（Biomimetic Locomotion Task Set）是一个面向仿生机器人运动研究的长期基础数据集项目。

项目旨在整合来自生物运动、动物运动捕捉、机器人运动捕捉、仿生机器人运动以及运动重定向等不同来源的连续运动数据，建立统一的数据组织、运动学恢复、运动事件识别、步态周期提取、运动特征描述和 Benchmark 构建体系。

BioLTS 不局限于某一种机器人形态、某一种步态，也不局限于某一个下游科研课题。

项目的核心目标是：

**将来源异构、表示形式不同的连续仿生运动数据，转换为具有明确物理意义、时序信息、运动语义、来源追溯和统一数据接口的结构化运动数据资源。**

BioLTS 既服务于当前的 Task2Mecha 研究，也为未来仿生机器人运动分析、机器人学习、运动生成、运动控制和性能评价等研究提供可复用的数据基础。

## 1.2 项目定位

BioLTS 采用：

**通用数据基础层 + 研究任务适配层 + 独立 Benchmark 层**

的总体架构。

其中：

- BioLTS Core：负责不同来源运动数据的接入、标准化、运动学恢复、特征提取、质量控制和统一存储。
- Task Profiles：针对不同科研问题定义特定任务表示、数据筛选条件和评价接口。
- Benchmark：建立具有明确来源独立性、任务定义和评价协议的实验数据划分。

不同研究任务可以共享相同的原始运动数据和通用运动学数据，但不应强制使用完全相同的任务定义。

## 1.3 当前建设基础

项目第一阶段以南大 NC 数据集作为主要基础数据源。

当前阶段优先完成：

1. 原始数据来源、版本、许可及文件结构审计。
2. 原始运动数据的统一解析与存储。
3. 运动学状态恢复与验证。
4. 步态周期、运动事件和单肢运动提取。
5. 运动学与仿生运动特征计算。
6. Task2Mecha 所需的二维时序足端任务构建。
7. 数据质量评价与 Benchmark 划分。

南大 NC 数据集的正式名称、发布机构、版本、实际字段、运动对象、步态类别和许可要求，以原始发布信息及项目 D0 审计结果为准。

不得仅凭数据集简称、论文描述或预期字段推断实际数据内容。

---

# 2. Research Objectives

BioLTS 的长期建设目标包括以下方面。

## 2.1 通用仿生运动数据标准化

建立统一的数据组织和处理规范，使不同来源的运动数据可以在保留原始信息的前提下进行统一管理。

主要研究内容：

- 异构运动数据解析；
- 统一时间表示；
- 坐标系与单位规范；
- 骨架和关节映射；
- 全身及肢体运动学恢复；
- 运动片段与事件识别；
- 来源追溯和版本管理。

## 2.2 多层次运动表示

建立从原始运动到结构化运动描述的分层数据体系。

数据层级包括：

1. 原始运动序列；
2. 标准化运动学状态；
3. 运动片段、事件和步态周期；
4. 运动性能与仿生特征；
5. 面向具体研究的标准化任务。

## 2.3 仿生运动特征研究

建立具有明确物理意义的运动特征体系。

主要涉及：

- 周期与相位特征；
- 步长、步高和运动范围；
- 足端位置、速度和加速度；
- 关节角度及运动特征；
- 身体姿态和质心运动；
- 四肢协调关系；
- 支撑与摆动特征；
- 具有可靠来源的动力学特征。

## 2.4 下游科研支持

BioLTS 计划逐步支持：

| 研究方向 | 主要用途 |
|---|---|
| Task-aware Mechanism Design | 任务感知机构生成与逆向设计 |
| Gait Analysis | 步态识别、周期分析和运动差异研究 |
| Robot Imitation Learning | 仿生运动先验及模仿学习 |
| Motion Generation | 仿生机器人运动轨迹生成 |
| Locomotion Control | 机器人运动控制与策略验证 |
| Motion Evaluation | 运动质量和运动性能评价 |
| Morphology-aware Learning | 运动特征与机器人形态的关联研究 |

以上为长期应用方向，具体能力取决于后续数据覆盖、任务接口和独立实验验证。

---

# 3. Data Architecture

BioLTS 采用分层数据架构。

## L0：Source Registry & Raw Motion

保存原始来源和未经修改的原始运动数据。

包括：

- 数据源名称和发布机构；
- 原始论文或数据发布页面；
- 数据版本；
- 许可及引用要求；
- 原始文件；
- 原始文件哈希；
- 数据片段 ID；
- 原始元数据；
- 原始标签。

原则：

原始数据不可被处理脚本覆盖。对于不允许重新分发的数据，仅保存合法的来源引用、文件索引、哈希及必要元数据。

## L1：Canonical Motion

建立统一的数据表示，解决不同来源之间的组织差异。

包括：

- 时间戳；
- 采样率；
- 单位；
- 坐标系；
- 根节点信息；
- 骨架结构；
- 关节名称和映射；
- 运动对象信息；
- 原始运动类别。

统一表示不能改变原始数据的物理意义。

## L2：Kinematic State

保存全身与肢体运动学状态。

### Body-level

- COM Position；
- COM Velocity；
- Body Position；
- Body Orientation；
- Body Height；
- Body Linear Velocity；
- Body Angular Velocity。

### Limb-level

- Joint Position；
- Joint Velocity；
- Joint Acceleration；
- End-effector Position；
- End-effector Velocity；
- End-effector Acceleration；
- Limb Coordination。

具体字段以原始数据和可靠恢复能力为准。

## L3：Motion Events & Segments

保存运动片段、事件和周期结构。

包括：

- Motion Segment；
- Gait Cycle；
- Stance；
- Swing；
- Touchdown；
- Liftoff；
- Contact State；
- Limb Phase；
- Inter-limb Coordination。

事件标签必须区分原始观测、人工标注和算法推断。

## L4：Motion Descriptors

保存周期级、片段级和逐帧级运动特征。

### Temporal Descriptors

- Cycle Duration；
- Phase；
- Stance Duration；
- Swing Duration；
- Velocity Profile。

### Locomotion Descriptors

- Stride Length；
- Step Height；
- Step Frequency；
- Gait Symmetry；
- Limb Coordination。

### Body Motion Descriptors

- COM Displacement；
- COM Velocity；
- Body Height Variation；
- Roll / Pitch / Yaw Variation。

### Joint Motion Descriptors

- Joint Range of Motion；
- Joint Angular Velocity；
- Joint Angular Acceleration；
- Motion Smoothness。

### Dynamic Extensions

在具有可靠测量或验证过的动力学仿真结果时，可以扩展：

- Joint Torque；
- Ground Reaction Force；
- Contact Force；
- Joint Power；
- Mechanical Work；
- Energy Consumption。

动力学扩展数据必须独立记录模型、参数和仿真条件。

## L5：Task-specific Representation

针对具体科研任务建立独立的数据适配层。

### Task2Mecha Profile

面向低自由度平面闭链腿机构逆向设计。

主要包括：

- 单腿周期任务；
- 三维足端运动；
- 矢状面二维足端轨迹；
- Dense Trajectory；
- Shape Representation；
- Timed Target Trajectory；
- 任务级运动特征；
- 平面适配性指标。

### Future Profiles

未来根据实际研究需要增加其他任务配置，例如：

- Robot Imitation Learning；
- Gait Classification；
- Motion Generation；
- Locomotion Evaluation；
- Morphology-aware Learning。

不同 Task Profile 不应修改或覆盖 BioLTS Core 中的原始数据。

---

# 4. Data Provenance & Evidence Types

所有数据字段必须保留来源类型。

建议采用以下分类：

| Type | Definition |
|---|---|
| observed | 原始数据直接提供或真实测量 |
| derived_kinematic | 坐标变换、正运动学或数值微分得到 |
| derived_statistical | 周期级或片段级统计计算 |
| annotation_inferred | 算法推断的事件或标签 |
| simulated_dynamic | 动力学模型或仿真计算 |
| unavailable | 当前无法可靠获取 |

每个派生字段至少记录：

- 字段名称；
- 单位；
- 输入字段；
- 计算方法；
- 坐标系；
- 处理脚本版本；
- 参数配置；
- 质量状态。

不能将推断的接触事件描述为真实接触测量，也不能将参考机器人动力学量与新设计机构的动力学量混为一谈。

---

# 5. Data Quality & Benchmark

## 5.1 数据质量评价

建立相互独立的评价维度：

1. Raw Data Quality：原始数据质量；
2. Kinematic Reliability：运动学恢复可信度；
3. Temporal Integrity：时间和周期完整性；
4. Motion Representation Quality：运动表示质量；
5. Task Suitability：具体任务适配性；
6. Mechanism Feasibility：机构可实现性。

数据质量合格不意味着适合所有下游任务。

不适合二维平面机构设计的三维运动，仍可能具有其他研究价值。

## 5.2 Benchmark

根据实际独立来源规模，建立：

- DEV：开发集；
- VAL：验证集；
- TEST：独立测试集；
- FULL：所有符合相应质量条件的任务集合。

数据划分优先依据：

1. Source Group；
2. Subject / Robot；
3. Recording Session；
4. Original Motion Sequence；
5. Derived Clip。

同一原始来源、同一原始片段及其派生周期不得跨集合拆分。

当独立来源数量不足时，必须如实报告，并采用适当的分组验证策略。

---

# 6. Data Governance & Versioning

BioLTS 是长期维护的数据集项目，因此数据治理与实验结果同样重要。

## 6.1 Stable IDs

建议建立：

- source_id；
- source_group_id；
- sequence_id；
- segment_id；
- cycle_id；
- limb_id；
- motion_id；
- target_id；
- task_profile_id。

具体 ID 设计以正式 Schema 为准。

## 6.2 Versioning

采用语义化版本管理：

- MAJOR：核心 Schema 或数据定义发生不兼容变化；
- MINOR：增加数据源、字段或兼容的新任务接口；
- PATCH：修复错误、补充元数据或不改变既有接口的数据质量修订。

每个版本必须包含：

- 数据版本；
- Schema 版本；
- 处理代码版本；
- 配置版本；
- 来源登记；
- 数据哈希；
- CHANGELOG。

## 6.3 Data Update

新增数据源时，必须先经过：

1. 来源与许可审计；
2. 文件结构审计；
3. 字段映射；
4. 标准化处理；
5. 质量评价；
6. 与现有 Schema 的兼容性检查；
7. 版本登记。

不能因为新数据源结构不同就静默修改原有数据。

---

# 7. Repository Structure

建议采用以下项目目录：

```text
BioLTS/
│
├── README.md
├── EXPERIMENT_PLAN.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
│
├── sources/
│   ├── source_registry.csv
│   └── source_documents/
│
├── raw/
│   ├── source_001/
│   ├── source_002/
│   └── manifests/
│
├── canonical/
│   ├── sequences/
│   ├── skeletons/
│   ├── metadata/
│   └── timebases/
│
├── kinematics/
│   ├── body/
│   ├── joints/
│   └── end_effectors/
│
├── events/
│   ├── contacts/
│   ├── segments/
│   └── gait_cycles/
│
├── descriptors/
│   ├── temporal/
│   ├── locomotion/
│   ├── body_motion/
│   ├── joint_motion/
│   └── dynamic/
│
├── task_profiles/
│   ├── task2mecha/
│   └── future_profiles/
│
├── benchmarks/
│   ├── DEV/
│   ├── VAL/
│   ├── TEST/
│   └── FULL/
│
├── schemas/
├── configs/
├── scripts/
├── tests/
├── experiments/
├── quality_reports/
├── visualizations/
├── logs/
└── docs/
```

实际项目可以根据存储方式调整。大型原始数据不一定全部放入代码仓库，应通过数据索引和合法存储路径管理。

---

# 8. Current Development Roadmap

## Phase 1：Initial Dataset Construction

当前阶段以南大 NC 数据集为基础。

主要任务：

- D0：数据源与原始数据审计；
- D1：统一解析与运动学恢复；
- D2：运动片段和步态周期提取；
- D3：运动特征计算和任务标准化；
- D4：质量评价和 Benchmark；
- D5：Task2Mecha 下游应用验证。

## Phase 2：BioLTS Core Improvement

在第一阶段数据流程稳定后：

- 完善通用 Schema；
- 优化不同数据源的接入接口；
- 建立自动化数据质量检查；
- 完善跨来源运动学兼容；
- 建立可复用的特征计算模块。

## Phase 3：Multi-source Expansion

逐步接入更多公开动物运动、机器人运动捕捉、仿生机器人运动和运动重定向数据。

每个新数据源独立审计，保留自己的来源信息和处理谱系。

## Phase 4：Multi-task Benchmark

逐步构建不同科研任务对应的 Benchmark：

- 机构逆向设计；
- 步态分析；
- 运动模仿；
- 运动生成；
- 运动性能评价。

不要求所有数据源都支持所有任务。

---

# 9. Research & Data Principles

所有参与者必须遵守：

1. 原始数据不可覆盖。
2. 来源、许可和引用信息必须完整。
3. 不根据预期 Schema 伪造字段。
4. 严格区分观测、派生、推断和仿真数据。
5. 保留原始时间戳和真实时间信息。
6. 保留原始三维运动信息。
7. 不因不适合某个下游任务而删除质量合格的数据。
8. 不将帧数、周期数直接当作独立来源数量。
9. 防止 DEV、VAL、TEST 数据泄漏。
10. 保留处理失败和质量不合格样本。
11. 每次处理必须可复现。
12. 新增数据源不能破坏原有数据兼容性。
13. 不提前假定某种步态或机构必然具有优势。
14. 不将计划中的实验描述为已经完成的成果。

---

# 10. Project Roles

项目负责人：

- 维护数据集总体架构；
- 冻结 Schema 和处理协议；
- 审核数据质量；
- 组织实验与 Benchmark；
- 管理数据版本；
- 评估下游科研价值。

数据处理成员：

- 原始数据解析；
- 运动学恢复；
- 周期识别；
- 运动特征计算；
- 质量评价；
- 可视化和数据封装。

算法与应用成员：

- 下游任务接口；
- 机构逆向设计；
- 运动学习与生成；
- Benchmark 评价。

所有成员必须提交代码、配置、日志、实验报告和可复现结果。

---

# 11. Project Definition

BioLTS 的长期目标不是建立某一个课题专用的数据文件集合，而是形成一套能够持续接入新来源、支持多种运动表示、服务多个科研方向的仿生机器人运动基础数据资源。

**BioLTS Core 负责保存和理解运动，Task Profiles 负责把运动转换为具体科研任务，Benchmarks 负责评价方法在独立任务上的表现。**

当前以南大 NC 数据集作为第一阶段建设基础，以 Task2Mecha 作为首个重点应用验证方向，逐步建立具有可追溯性、物理意义、时序完整性和实验可复现性的仿生运动数据基础设施。