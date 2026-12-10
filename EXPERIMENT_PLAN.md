# BioLTS – Task2Mecha Dataset Construction
## Experimental Master Plan

**项目：** BioLTS  
**应用任务：** Task2Mecha – Biomimetic Motion-driven Mechanism Design  
**当前数据基础：** 南大 NC 数据集（正式名称及版本待 D0 审计确认）  
**计划版本：** EXP-PLAN v1.0-draft  
**状态：** 总体实验规划，尚待执行和逐项验收

---

# 1. Experimental Objective

## 1.1 总体目标

基于南大 NC 数据集，建立面向 Task2Mecha 低自由度平面闭链腿机构逆向设计的标准化仿生运动任务数据集。

本次工作属于 BioLTS 的第一个应用数据集建设批次。

重点不是简单提取动物足端轨迹，而是建立从原始运动数据到机构逆向设计任务的完整处理链条。

总体流程：

```text
南大 NC 原始运动数据
        |
        v
M01 原始数据审计
        |
        v
M02 数据解析与标准化
        |
        v
M03 运动学状态恢复
        |
        v
M04 运动片段与步态周期提取
        |
        v
M05 三维运动与二维平面适配
        |
        v
M06 仿生运动特征计算
        |
        v
M07 数据质量评价
        |
        v
M08 DEV / VAL / TEST Benchmark
        |
        v
M09 Task2Mecha 任务接口
        |
        v
M10 机构逆向设计应用验证
        |
        v
Task2Mecha Dataset Release
```

## 1.2 本次研究边界

本次数据集主要服务于：

- 平面闭链腿机构逆向设计；
- 单输入低自由度机构；
- 单腿周期性运动；
- 六杆机构优先验证；
- 规定时序足端轨迹拟合；
- 拓扑生成、候选排序与数值精修。

预期步态类别包括 Walk、Pace、Trot、Canter，但必须以南大 NC 数据集实际提供的运动类别和审计结果为准。

Jump 等非周期运动可以保留为辅助数据，不强制纳入当前周期性机构 Benchmark。

本次不以动力学扩展和实体机器人制造为数据集建设的必要前置条件。

---

# 2. Experimental Architecture

将本次工作划分为五个研究模块和一个应用验证模块。

| 模块 | 名称 | 核心任务 |
|---|---|---|
| A | Data Source & Ingestion | 原始数据审计与标准化接入 |
| B | Kinematics & Gait Extraction | 运动学恢复与周期提取 |
| C | Task Representation | 二维适配与时序任务构建 |
| D | Descriptors & Quality | 运动特征与质量评价 |
| E | Benchmark & Dataset Release | 数据划分与数据集封装 |
| F | Task2Mecha Validation | 下游机构设计验证 |

模块之间存在依赖关系，但允许部分方法研究并行。

---

# 3. Module A – Data Source & Ingestion

## M01：原始数据审计

**研究目的：** 确认南大 NC 数据集的实际内容、来源和可用信息。

主要工作：

1. 确认数据集正式名称、发布机构和版本。
2. 获取原始发布文档及引用要求。
3. 确认数据许可及再分发限制。
4. 清点全部原始文件。
5. 解析文件格式和数据结构。
6. 统计运动片段和运动类别。
7. 检查原始时间戳、采样率、单位和坐标系。
8. 确认 COM、关节、足端、机身姿态等字段实际可用性。

量化指标：

| 指标 | 验收标准 |
|---|---|
| 原始文件登记覆盖率 | 100% |
| SHA256 哈希登记率 | 100% |
| 文件审计状态覆盖率 | 100% |
| 字段可用性确认率 | 100% |
| 来源及许可核查率 | 100% |
| 未知字段静默丢弃 | 0 |

交付物：

```text
M01/
├── README.md
├── source_registry.csv
├── file_manifest.csv
├── field_availability.csv
├── metadata_audit.csv
├── raw_data_statistics.csv
├── configs/
├── logs/
└── REPORT_M01.md
```

## M02：数据解析与标准化接入

**研究目的：** 建立可复用的数据解析接口，将原始文件转换成统一的数据组织形式。

主要工作：

1. 建立数据读取器。
2. 建立字段映射表。
3. 统一时间戳表示。
4. 统一单位和坐标系元数据。
5. 建立骨架和关节索引映射。
6. 保留原始数据和转换后数据之间的关联。
7. 建立数据完整性检查。
8. 建立失败文件和异常序列记录。

量化指标：

| 指标 | 验收标准 |
|---|---|
| 原始文件解析状态覆盖率 | 100% |
| 成功文件的解析成功率 | 100% |
| 数据字段来源登记率 | 100% |
| 单位及坐标系元数据覆盖率 | 100% |
| 原始文件哈希一致性 | 100% |
| 未记录解析失败 | 0 |

这里的成功文件是指格式和读取条件允许正常解析的文件，不能通过将损坏文件从统计分母中删除来美化解析率。

交付物：

```text
M02/
├── parsers/
├── field_mapping/
├── canonical_schema.json
├── parsed_data/
├── parsing_status.csv
├── tests/
├── configs/
└── REPORT_M02.md
```

---

# 4. Module B – Kinematics & Gait Extraction

## M03：运动学状态恢复

**研究目的：** 建立从标准化原始运动数据到全身和肢体运动学状态的转换流程。

主要工作：

1. 建立运动学模型。
2. 确认骨架父子节点关系。
3. 确认关节轴、正负方向及角度单位。
4. 根据正运动学恢复足端位置。
5. 获取或恢复 COM。
6. 获取或恢复机身姿态。
7. 计算关节角速度和加速度。
8. 计算足端速度和加速度。
9. 对照可用的原始参考数据验证运动学结果。

量化指标：

| 指标 | 验收要求 |
|---|---|
| FK 模型测试 | 全部通过 |
| 关节映射确认率 | 100% |
| 坐标系及单位记录率 | 100% |
| 运动学处理状态覆盖率 | 100% |
| FK 归一化 RMSE | 有独立参考时建议 ≤1% |
| 最大 FK 误差 | 有独立参考时建议 ≤2% |

FK 误差阈值需要在 Pilot 阶段验证。若没有独立足端参考数据，不得报告虚构的 FK 误差。

交付物：

```text
M03/
├── kinematic_model/
├── joint_mapping.csv
├── body_kinematics/
├── joint_kinematics/
├── foot_kinematics/
├── fk_validation.csv
├── visualization/
└── REPORT_M03.md
```

## M04：运动片段与步态周期提取

**研究目的：** 从连续运动中提取完整、可追溯的周期及单腿运动片段。

主要工作：

1. 识别有效运动片段。
2. 识别足端运动周期。
3. 检测 Touchdown 和 Liftoff。
4. 识别 Stance 和 Swing。
5. 计算周期长度。
6. 检查周期首尾位置和速度连续性。
7. 提取四条腿的周期。
8. 计算四肢相位关系。
9. 保留不完整周期和检测失败记录。

实验指标：

| 指标 | 评价方法 |
|---|---|
| 片段检测覆盖率 | 已检查片段 / 全部片段 |
| 周期提取成功率 | 有效完整周期 / 候选周期 |
| 事件检测 F1 | 与人工参考标注比较 |
| 事件时间误差 | 相对于周期时长的归一化误差 |
| 周期时长变异系数 | CV |
| 周期边界位置误差 | 归一化边界误差 |
| 周期边界速度误差 | 归一化速度差 |

Pilot 建议：

- 对不同来源、不同运动类别进行分层抽样；
- 抽取 30–50 个周期建立人工复核集；若可用周期不足则全部检查；
- 事件识别 F1 的初始目标为 ≥0.90；
- 事件时间中位误差初始目标为周期时长的 ≤2%。

这些指标需要通过人工标注和实际数据校准。

周期时长变异系数不作为唯一的周期删除标准。非稳态运动应保留其原始信息。

交付物：

```text
M04/
├── segment_registry.csv
├── cycle_registry.csv
├── contact_events/
├── gait_cycles/
├── limb_phase_matrix/
├── manual_validation/
├── failure_cases/
└── REPORT_M04.md
```

---

# 5. Module C – Task Representation

## M05：三维到二维平面适配

**研究目的：** 将三维运动转换为适合平面闭链腿机构逆向设计的二维目标，同时保留投影损失。

主要工作：

1. 建立腿部局部参考坐标系。
2. 统一前进、竖直、横向坐标。
3. 保留原始世界坐标。
4. 转换至腿部局部坐标。
5. 提取矢状面三维足端轨迹。
6. 计算横向运动幅度。
7. 计算投影损失。
8. 对任务进行平面适配性分类。

建议评价指标：

- Lateral Motion Ratio；
- Lateral RMS；
- Maximum Lateral Deviation；
- 3D-to-2D Projection Error；
- Projection-induced Feature Change。

初始阈值：

| 横向运动比 | 建议分类 |
|---|---|
| ≤5% | 平面主任务候选 |
| 5%–15% | 平面诊断任务候选 |
| >15% | 超出当前平面适配范围的候选 |

以上为待校准的初始筛选区间，不是不可修改的物理定律。

验收条件：

- 所有有效投影任务保留原始三维数据；
- 所有二维轨迹有坐标变换记录；
- 所有任务保留横向运动评价指标；
- 不因平面投影不适配而删除原始运动。

交付物：

```text
M05/
├── coordinate_frames/
├── foot_trajectories_3d/
├── foot_trajectories_2d/
├── projection_metrics.csv
├── task_suitability.csv
├── visualization/
└── REPORT_M05.md
```

## M06：Task2Mecha 标准化任务生成

**研究目的：** 将经过审计的单腿运动周期转换成可以直接供 Task2Mecha 使用的标准化任务。

主要工作：

1. 确认任务 ID 和来源关联关系。
2. 保存原始周期时间戳。
3. 保存真实周期长度。
4. 建立归一化相位。
5. 生成 Dense Trajectory。
6. 生成 Shape Representation。
7. 生成 Timed Target Trajectory。
8. 建立任务级数据接口。
9. 兼容当前冻结的 S01 协议。

三种表示：

| 表示 | 用途 |
|---|---|
| Dense | 完整稠密时序参考 |
| Shape | 几何形状分析 |
| Timed | 规定时序机构逆向设计 |

关键约束：

- 不使用任意逐点时间重映射。
- 不使用自由 DTW 降低规定时序误差。
- 不把 Shape Representation 当成 Timed Target。
- 保留真实周期长度。
- 历史 EAAI 目标单独保存，不覆盖新任务的周期时长。
- S01 的点数、误差定义、预算、初相约束和验收配置以冻结版本为准。

量化指标：

| 指标 | 验收标准 |
|---|---|
| 合格任务的 Dense 生成率 | 100% |
| 合格任务的 Shape 生成率 | 100% |
| 合格任务的 Timed 生成率 | 100% |
| 原始时间戳关联率 | 100% |
| 任务来源关联率 | 100% |
| S01 接口自动读取成功率 | 100% |

交付物：

```text
M06/
├── target_manifest.csv
├── dense_trajectories/
├── shape_representations/
├── timed_targets/
├── task_configs/
├── task_loader/
├── interface_tests/
└── REPORT_M06.md
```

---

# 6. Module D – Descriptors & Quality

## M07：仿生运动特征计算

**研究目的：** 建立周期级、片段级和逐帧级的运动描述体系。

主要工作：

### Temporal Features

- Cycle Duration；
- Stance Duration；
- Swing Duration；
- Stance Ratio；
- Swing Ratio；
- Phase。

### Foot Motion Features

- Stride Length；
- Step Height；
- Foot Velocity；
- Peak Velocity；
- Acceleration；
- Trajectory Smoothness。

### Body Motion Features

- COM Displacement；
- COM Velocity；
- COM Height Range；
- Body Orientation Variation；
- Roll / Pitch / Yaw Variation。

### Joint Motion Features

- Joint Range of Motion；
- Joint Angular Velocity；
- Joint Angular Acceleration；
- Joint Motion Smoothness。

### Coordination Features

- Inter-limb Phase Difference；
- Gait Symmetry；
- Left-right Coordination；
- Fore-hind Coordination。

量化指标：

| 指标 | 验收标准 |
|---|---|
| 特征定义登记率 | 100% |
| 可计算特征输出覆盖率 | 100% |
| 单位记录率 | 100% |
| 计算方法记录率 | 100% |
| 统计层级标记率 | 100% |
| 数值异常检查覆盖率 | 100% |

注意：

特征缺失时必须记录 unavailable。动力学特征不属于本模块的强制交付内容。

交付物：

```text
M07/
├── temporal_features/
├── foot_motion_features/
├── body_motion_features/
├── joint_motion_features/
├── coordination_features/
├── feature_dictionary.csv
├── feature_validation.csv
└── REPORT_M07.md
```

## M08：数据质量评价

**研究目的：** 建立统一的任务质量评价方法。

评价分为三个独立维度。

### Q1：Data Quality

- 原始文件完整性；
- 来源可追溯性；
- 运动学恢复可信度；
- 时间戳可靠性；
- 周期完整性。

### Q2：Task Suitability

- 平面投影适配程度；
- 时序信息完整性；
- 目标轨迹完整性；
- 事件标签可信度。

### Q3：Mechanism Feasibility

- 轨迹拟合能力；
- 机构拓扑适配性；
- 数值优化成功率；
- 工程约束通过率。

建议建立 A/B/C/F 状态：

| 等级 | 解释 |
|---|---|
| A | 数据可靠且适合当前核心任务 |
| B | 数据可靠，但存在需要说明的适配限制 |
| C | 数据有效，但不满足当前周期性平面任务要求 |
| F | 原始数据损坏或无法可靠处理 |

质量等级不代表机构设计成功等级。

量化指标：

- 各阶段成功率；
- 字段缺失率；
- 运动学验证误差；
- 周期质量分布；
- 投影损失分布；
- 各质量等级数量；
- 失败原因分布。

交付物：

```text
M08/
├── quality_metrics.csv
├── quality_status.csv
├── quality_rules.yaml
├── failure_registry.csv
├── quality_dashboard/
└── REPORT_M08.md
```

---

# 7. Module E – Benchmark & Dataset Release

## M09：DEV / VAL / TEST Benchmark 构建

**研究目的：** 建立独立、可复现的下游机构设计评价数据集。

主要工作：

1. 建立来源组层级关系。
2. 建立原始片段与周期关联。
3. 进行来源组级数据划分。
4. 检查跨集合数据泄漏。
5. 统计各步态类别分布。
6. 统计各运动特征分布。
7. 冻结 DEV、VAL、TEST。
8. 生成 FULL 数据集合。

建议初始划分比例：

- DEV：70%；
- VAL：15%；
- TEST：15%。

实际按独立来源组数量调整。如果独立来源组不足，不得强制凑比例。

量化验收：

| 指标 | 验收标准 |
|---|---|
| 任务来源关联率 | 100% |
| Split 归属覆盖率 | 100% |
| 同源跨集合泄漏 | 0 |
| 派生数据继承 Split | 100% |
| TEST 参与调参 | 0 |
| 数据划分可复现性 | 100% |

交付物：

```text
M09/
├── DEV/
├── VAL/
├── TEST/
├── FULL/
├── split_manifest.csv
├── leakage_audit.csv
├── benchmark_statistics.csv
└── REPORT_M09.md
```

## M10：数据集版本冻结与发布

**研究目的：** 形成可以长期维护、复现和扩展的数据集版本。

主要工作：

- 冻结 Schema；
- 冻结数据处理代码；
- 冻结配置文件；
- 保存原始文件哈希；
- 建立版本变更记录；
- 建立数据字典；
- 建立数据读取接口；
- 完成文档；
- 生成正式数据集版本。

量化指标：

| 指标 | 验收标准 |
|---|---|
| 数据文件哈希记录率 | 100% |
| Schema 文档覆盖率 | 100% |
| 配置文件覆盖率 | 100% |
| 处理脚本版本登记率 | 100% |
| 任务读取接口测试 | 全部通过 |
| 处理流程复现测试 | 全部通过 |

交付物：

```text
BioLTS-Task2Mecha-v1.0/
├── README.md
├── DATA_DICTIONARY.md
├── CHANGELOG.md
├── source_registry.csv
├── target_manifest.csv
├── schema/
├── data/
├── benchmark/
├── scripts/
├── configs/
├── quality_reports/
└── reproducibility/
```

---

# 8. Module F – Task2Mecha Application Validation

## M11：下游机构设计接口验证

**研究目的：** 确认 BioLTS 生成的标准化任务能够直接进入 Task2Mecha。

主要工作：

1. 读取 DEV 任务。
2. 检查时间信息。
3. 检查坐标系。
4. 检查目标点序列。
5. 接入冻结的 S01 任务接口。
6. 验证批量读取和自动化运行。

量化指标：

- 任务自动读取成功率；
- 坐标变换一致性；
- 目标时序一致性；
- S01 配置一致性；
- 批量运行成功率。

验收目标：所有符合接口条件的 DEV 任务均可自动读取，不需要逐条人工修改。

## M12：机构适配性与数据集应用实验

**研究目的：** 验证不同仿生运动任务是否能够支持不同机构设计研究。

建议从 DEV 选择 20–30 条具有代表性的任务；实际数量根据 DEV 规模调整。

固定实验条件：

- 候选拓扑生成策略；
- 机构参数边界；
- 数值精修方法；
- 优化计算预算；
- 工程约束；
- 轨迹评价标准。

统计：

| 指标 | 说明 |
|---|---|
| Initial RMSE | 初始拟合误差 |
| Final RMSE | 最终拟合误差 |
| Optimization Success Rate | 优化成功率 |
| Engineering Pass Rate | 工程约束通过率 |
| Computation Cost | 计算成本 |
| Topology Adaptation | 不同拓扑适配情况 |

进一步分析运动特征与机构设计结果的关联。

注意：

- 机构优化失败不能作为数据质量失败。
- TEST 仅在算法冻结后用于最终泛化评价。
- 不能只报告成功案例。
- 不同任务必须采用统一预算和评价口径。

交付物：

```text
M11_M12/
├── task_interface_tests/
├── mechanism_results/
├── optimization_logs/
├── engineering_validation/
├── statistical_analysis/
└── REPORT_APPLICATION.md
```

---

# 9. Overall Execution Schedule

初始排期约 6 周，实际根据原始数据规模和运动学模型复杂程度调整。

| 阶段 | 时间 | 模块 | 主要交付 |
|---|---|---|---|
| Phase 0 | 第1周 | M01–M02 | 原始数据审计、解析接口 |
| Phase 1 | 第2周 | M03 | 运动学状态 |
| Phase 2 | 第3周 | M04 | 周期与事件 |
| Phase 3 | 第4周 | M05–M06 | 标准化任务 |
| Phase 4 | 第5周 | M07–M10 | 特征、质量、Benchmark |
| Phase 5 | 第6周 | M11–M12 | Task2Mecha 验证 |

实际执行采用两轮：

**Pilot Round**

- 选取有代表性的少量原始片段；
- 完整运行 M01–M08 的核心流程；
- 进行独立审计；
- 修正 Schema 和处理方法；
- 冻结第一版处理配置。

**Full Construction Round**

- 对全量可用数据执行正式 Pipeline；
- 生成正式任务数据库；
- 完成 Benchmark；
- 进行 Task2Mecha 下游验证。

不得将 Pilot 的结果直接视为全量数据集结果。

---

# 10. Parallel Work Organization

建议将工作拆成以下独立工作包，方便分配给师弟。

| 工作包 | 负责模块 | 主要任务 | 前置依赖 |
|---|---|---|---|
| WP-A | M01–M02 | 数据审计与解析 | 无 |
| WP-B | M03 | 运动学恢复 | M02 |
| WP-C | M04 | 周期及事件识别 | M02，M03 |
| WP-D | M05–M06 | 平面适配与任务构建 | M03，M04 |
| WP-E | M07 | 运动特征计算 | M03，M04 |
| WP-F | M08–M10 | 质量、Benchmark、封装 | M01–M07 |
| WP-G | M11–M12 | Task2Mecha 验证 | M06，M09 |

可以并行开展：

- WP-A 与部分 WP-B 方法预研；
- WP-C 与 WP-E 的方法研究；
- WP-D 与 WP-E 的接口设计；
- WP-F 的质量规则和泄漏检测工具开发。

正式全量运行仍然需要遵循模块依赖。

---

# 11. Standard Experiment Deliverables

所有工作包统一使用以下交付结构：

```text
WP-XX/
├── README.md
├── objective.md
├── configs/
├── scripts/
├── tests/
├── input_manifest.csv
├── output/
├── logs/
├── visualizations/
├── metrics.csv
├── failure_cases/
└── REPORT_zh.md
```

每个任务必须说明：

1. 实验目的；
2. 研究问题或假设；
3. 输入数据和版本；
4. 具体执行方法；
5. 参数配置；
6. 量化评价指标；
7. 验收门槛；
8. 失败样本；
9. 运行命令；
10. 实验结论；
11. 后续建议。

不得只提交处理后的 CSV 或一段文字总结。

---

# 12. Task Assignment Template

后续分配给师弟的任务必须拆成独立、可验收的实验单元。

每个任务使用如下格式：

```text
Task ID:
所属模块:
任务名称:

一、实验目的

二、研究问题

三、输入数据
- 数据版本：
- 输入文件：
- 依赖模块：

四、具体工作
1.
2.
3.

五、输出结果
- 代码：
- 配置：
- 数据：
- 日志：
- 报告：

六、量化指标
- 指标1：
- 指标2：
- 指标3：

七、验收标准
- 
- 
- 

八、禁止事项
- 不修改原始数据
- 不静默删除异常样本
- 不虚构缺失字段
- 不改变已冻结的公共接口
- 不覆盖其他成员的工作目录

九、失败处理

十、提交时间与负责人
```

一个任务尽量只解决一个明确的问题。涉及不同方法比较的实验应独立编号。

---

# 13. Experimental Quality Gates

本项目采用阶段门控机制。

| Gate | 验收内容 | 后续权限 |
|---|---|---|
| G0 | 来源、许可、文件和字段审计 | 允许正式解析 |
| G1 | 数据解析及标准化通过 | 允许运动学恢复 |
| G2 | 运动学模型和验证通过 | 允许周期提取 |
| G3 | 周期、事件及质量验证通过 | 允许任务标准化 |
| G4 | 三维到二维适配及任务接口通过 | 允许全量任务构建 |
| G5 | 特征、质量和 Benchmark 审计通过 | 允许数据集冻结 |
| G6 | Task2Mecha 接口和应用验证通过 | 形成应用实验报告 |

未通过某个 Gate 时，应记录问题、失败样本和修正方案。

不得为了赶进度绕过质量检查。

---

# 14. Final Research Deliverables

本次建设最终应形成以下成果：

## A. Dataset

- 南大 NC 原始数据来源注册；
- 标准化运动学数据；
- 步态周期数据；
- 单腿三维轨迹；
- 二维机构任务；
- 运动特征；
- 数据质量标签；
- DEV / VAL / TEST / FULL。

## B. Software

- 数据解析器；
- 运动学恢复模块；
- 周期提取模块；
- 轨迹转换模块；
- 特征计算模块；
- 质量检查模块；
- 数据读取接口；
- Benchmark 加载接口。

## C. Documentation

- README；
- Data Dictionary；
- Schema；
- Experiment Reports；
- Quality Reports；
- Benchmark Protocol；
- CHANGELOG；
- Reproducibility Guide。

## D. Scientific Validation

- 不同步态运动特征分析；
- 三维到二维投影损失分析；
- 平面机构任务适配性分析；
- Task2Mecha 接口验证；
- 机构拟合与工程可行性分析。

---

# 15. Final Acceptance Criteria

本次 Task2Mecha 数据集建设完成，需要同时满足：

1. 原始数据来源、许可和版本可追溯。
2. 全部原始文件均有审计状态。
3. 运动学恢复具有独立验证或明确的验证限制。
4. 周期与事件标签具有来源类型。
5. 原始三维运动信息得到保留。
6. 二维任务转换过程可复现。
7. Dense、Shape、Timed 三种表示建立关联。
8. 运动特征具有明确的物理单位和计算定义。
9. 质量评价与机构可实现性评价相互独立。
10. DEV、VAL、TEST 按来源层级独立划分。
11. 数据接口能够自动接入 Task2Mecha。
12. 全部处理结果具有代码、配置、日志和版本记录。

---

# 16. Project Extension

本实验计划只负责 BioLTS 的第一个 Task2Mecha 应用数据集。

完成当前批次后，未来可以新增独立数据源批次：

- Source Batch 002；
- Source Batch 003；
- Source Batch 004。

新来源按照 BioLTS Core 规范接入，完成必要的审计、字段映射、运动学验证和质量检查后，再决定支持哪些 Task Profile。

不得为了保持不同来源表面上的字段完整而强行填补缺失信息。

**本项目的长期目标，是逐步建立一套具有持续扩展能力的仿生机器人运动基础数据集，而不是只完成一次性的 Task2Mecha 轨迹提取实验。**