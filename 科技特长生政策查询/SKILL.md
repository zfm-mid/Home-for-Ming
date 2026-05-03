---
name: "科技特长生政策查询"
description: "This skill should be used when the user wants to query technology/specialty student admission policies (科技特长生升学政策), batch query education policies by region, or execute the policy query script. It provides DeepSeek API integration for fetching programming/technology specialty student policies for primary and secondary school admissions in China."
agent_created: true
---

# 科技特长生升学政策查询

批量查询各地区编程/科技特长生升学政策，基于 DeepSeek API 生成结构化 CSV 数据。

## 功能说明

- 读取配置文件获取 API 密钥和文件路径
- 读取地区列表（支持注释行、跳过说明文字）
- 调用 DeepSeek API 查询每个地区的科技特长生政策
- 严格过滤赛事类型（禁止 Scratch、蓝桥杯、NOIP 等）
- 输出规范化 CSV 文件（UTF-8-sig 编码）

## 使用前提

首次使用需要准备：
1. DeepSeek API Key（从 [DeepSeek 平台](https://platform.deepseek.com/) 获取）
2. 地区列表文件（`地区.txt`，每行一个地区名称）
3. 创建 `config.json` 配置文件（参考 `references/config-template.json`）

## 执行流程

### 1. 检查配置文件

主脚本会自动查找同目录下的 `config.json`，必须包含：
- `api_key`: DeepSeek API 密钥
- `regions_file`: 地区列表文件路径
- `output_file`: 输出 CSV 文件路径
- `progress_file`: 进度文件路径

### 2. 调用 API 查询

使用 `scripts/query_policy.py` 脚本执行查询：

```bash
python scripts/query_policy.py
```

脚本功能：
- 自动加载 `config.json`
- 读取所有地区
- 逐个调用 DeepSeek API
- 解析 CSV 格式返回
- 过滤赛事（仅保留白名单赛事）
- 追加写入结果

### 3. 配置调整

如需修改查询参数，编辑 `config.json`：
- `model`: 模型名称（默认 `deepseek-chat`）
- `temperature`: 温度参数（默认 0）
- `api_endpoint`: API 端点

## 输出格式

CSV 文件包含以下列：
| 列名 | 说明 |
|------|------|
| 学段 | 小升初 / 初升高 |
| 地区 | 查询的地区名称 |
| 学校名称 | 招生学校 |
| 赛事/项目名称 | 具体竞赛名称 |
| 对升学的具体帮助 | 年份、人数、条件、对象、流程 |

## 赛事白名单

**允许的赛事**：
- Python编程赛 / Python创意编程赛
- 全国青少年Python编程竞赛
- 中国电子学会青少年Python编程等级测试
- NOC大赛Python赛项
- 全国青少年科技创新大赛
- 青少年机器人竞赛
- 青少年电子信息智能创新大赛

**禁止的赛事**：
- 图形化编程（Scratch、Blockly）
- 蓝桥杯
- NOIP、CSP-J/S、IOI
- C++信息学奥赛

## 断点续传

脚本每次执行会从头开始，清空旧数据后重新查询。
如需续传，修改 `scripts/query_policy.py` 中的 `start_index` 变量。
