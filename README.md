# 工业产品智能质检系统 MVP（工单02）

本目录是工单02【MVP验证型工单】的工程骨架，目录与文件按工单02 第 1.2 节（数据目录）、
第 2.4 节（黄金测试集管理规范）、第 5.1 节（工程化要求）建立，用于承接后续代码与数据。

## 1. 项目定位

MVP 需要打通三条相互关联的核心链路：

1. **数据准备链路**：数据集接入 → 格式解析 → 数据检查 → 标准化处理 → 数据集划分 → 测试样本管理
2. **模型验证链路**：选择数据集 → 配置算法模型 → 加载模型权重 → 单样本/批量推理 → 结果可视化
3. **评测分析链路**：加载黄金测试集 → 批量运行模型 → 指标计算 → Badcase 收集 → 缺陷归因 → 评测报告生成

产品形态包括两部分：面向使用者的检测页面，以及面向算法工程师的**白盒调试工作台**。
白盒调试要求：能从一条错误结果反向追踪到原始输入、数据集版本、模型版本、模型参数、
推理输出和评测记录。

## 2. 范围红线

本工单只验证：基础视觉检测、视觉异常检测、铸件分类、音频异常检测及其评测闭环。

不实现（留待工单03 及后续）：

- 视觉与音频的深度多模态融合
- VLM 大模型质量诊断
- RAG 知识库与智能诊断 Agent
- 复杂工业生产线实时控制
- ERP、MES 等生产系统真实业务联动

## 3. 目录结构

```
industrial-qc-mvp/
├── datasets/
│   ├── D01_DeepPCB/
│   │   ├── raw/              原始数据（不入库）
│   │   ├── processed/        标准化处理后数据（不入库）
│   │   ├── annotations/      标注文件
│   │   └── splits/           训练/验证/测试划分
│   ├── D02_MVTecAD/
│   ├── D03_Casting/
│   ├── D04_MIMII_Pump/
│   └── D05_MIMII_DUE/
├── configs/                  模型与实验配置
├── models/                   模型权重与版本说明（权重不入库）
├── src/
│   ├── data/                 数据接入、解析、检查、划分
│   ├── vision/               D01 / D02 / D03 视觉任务
│   ├── audio/                D04 / D05 音频任务
│   ├── evaluation/           指标计算、Badcase 归集、报告生成
│   └── api/                  FastAPI 接口层
├── tests/                    测试代码与测试用例记录
├── experiments/              实验记录（配置、日志、结果）
├── badcases/                 三类核心 Badcase 归因记录
├── reports/                  评测报告
├── golden_test_set/          黄金测试集（独立目录，不与训练数据混放）
│   ├── manifest.jsonl        测试样本清单（JSONL，每行一条）
│   ├── D01_DeepPCB/ ...
│   ├── review/
│   │   ├── human_review.csv
│   │   └── label_changes.csv
│   └── versions/
│       ├── v1.0.json
│       └── changelog.md
├── requirements.txt
├── .gitignore
└── README.md
```

`datasets/D02`—`D05` 与 D01 同构（raw / processed / annotations / splits），分别对应各自的数据形态：
D02 为正常/异常图像与 Mask，D03 为 OK/NG 分类图像，D04、D05 为音频与工况信息。

## 4. 数据集映射

| 编号 | 数据集 | 任务类型 | 说明 |
| --- | --- | --- | --- |
| D01 | DeepPCB | 目标检测 | PCB 六类缺陷检测 |
| D02 | MVTec AD | 异常检测 | 图像级判断 + 像素级定位 |
| D03 | Casting | 分类 | 铸件 OK / NG |
| D04 | MIMII Pump | 音频异常检测 | 水泵声音正常/异常 |
| D05 | MIMII DUE | 音频异常检测 | 跨工况泛化测试 |

必须使用工单01 确定的数据集，不允许用其他数据集替换必做数据。

数据入库必须完成六步：原始数据备份 → 格式解析（图片尺寸、音频采样率、标签格式）→
标签检查（标注与样本一一对应）→ 重复与损坏文件检查 → 数据集划分（防止同源相似样本跨集合泄漏）
→ 生成数据集清单及版本号。

原始数据与模型权重不入库，获取方式、版本与校验信息在接入后补充到本文件。

## 5. 黄金测试集规范

黄金测试集独立存放，不与训练数据混放，单条样本采用 JSONL 契约：

```json
{
  "case_id": "D01_TEST_0001",
  "dataset_id": "D01",
  "dataset_version": "v1.0",
  "task_type": "object_detection",
  "input_path": "datasets/D01/test/0001.jpg",
  "ground_truth": {"class": "defect_class", "bbox": [[120, 80, 160, 125]]},
  "scenario": "small_defect",
  "difficulty": "hard",
  "expected_output": {"must_detect": true, "expected_class": "defect_class"},
  "review_status": "human_verified"
}
```

必须满足：case_id 唯一；有原始文件路径与数据集版本；有真实标签或人工审核记录；
测试集不参与训练；版本变更留存记录；自动生成标签未经人工核验不得作为 Ground Truth。

每次运行黄金测试集都要记录：测试集版本、模型名称与版本、模型参数、起止时间、
预测结果文件、评测指标、失败样本清单、运行日志。

## 6. 安装与运行

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

服务启动（实现后）：

```bash
uvicorn src.api.main:app --reload --port 8000
```

## 7. 工程规范

- 分支：main、develop 与任务 feature 分支
- 提交：Conventional Commits（feat / fix / test / docs / refactor）
- 版本 Tag：至少形成 MVP 基线版本与验收版本
- 过程证据：Git 地址、分支与 Commit 记录、合并记录、Tag、测试报告、实验日志、运行截图
- 建议最低 15 条有效 Commit，覆盖数据接入、模型实现、评测、前后端、测试与文档
- Code Review 重点：数据路径与标签映射、划分泄漏、接口契约、指标计算、错误处理、
  硬编码路径、是否把模拟数据当成真实结果

## 8. 验收红线

一票否决项（出现任一即不通过）：

1. D01—D04 任一必做数据集没有实际接入
2. 只有算法代码，没有可运行的 MVP 流程
3. 使用训练集结果冒充测试集结果
4. Golden Test Set 没有真实标签或人工核验记录
5. 评测指标无法通过保存的预测结果重新计算
6. 模型结果与原始样本、模型版本无法关联
7. 伪造指标、虚构测试结果、把 Mock 结果说成真实推理结果
8. 没有 Git 仓库和有效开发过程记录
9. 没有提交测试用例及实际执行记录
10. 没有真实 Badcase 及对应归因证据

## 9. 当前状态

本目录为**工程骨架**：目录结构、契约文件、评测与工程规范已就位。

尚未接入的部分：数据集原始文件、模型代码与权重、评测脚本、接口实现、页面。
所有指标必须来自真实测试集上的模型输出，当前不提供任何占位或编造的数值。
