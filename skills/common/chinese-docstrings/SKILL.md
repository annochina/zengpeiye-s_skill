---
name: chinese-docstrings
description: >-
  Guides Chinese docstrings and inline comments for Python and similar
  codebases. Google-style docstrings, when to comment, CN prose with EN
  identifiers/API names, and minimal surgical edits. Use when the user asks
  for 中文注释, docstrings, module docs, or documentation consistency. Not tied
  to any domain or architecture pattern.
---

# 中文注释与 Docstring 规范（通用）

## 目标

在**不制造噪音**的前提下，让公开 API、模块边界与非显而易见行为可被 IDE、审阅者与后续维护快速理解。遵循**手术式改动**：不为显而易见代码写冗长说明，但**公共契约、副作用、失败模式与跨模块约定**必须写清楚。

## 语言策略（默认：**中文**）

- **模块、类、函数/方法的 docstring**：正文与 `Args` / `Returns` / `Raises` / `Note` / `Example` 等小节说明一律使用**中文**。
- **行内注释（`#`）**：使用**中文**。
- **保持英文的部分**（不算「英文注释」）：代码中的**标识符**、**类型注解**、**环境变量名**、**第三方 API / SDK 名**、**协议资源名**（URL、topic、队列名等，以项目为准）、**配置文件键名**、**引用路径**；在中文句子里可原样夹写。
- **任务范围内统一**：同一文件或同一任务涉及的说明性文字不要中英混写两套风格；若历史为英文说明，用户要求中文时，**仅将本次触及范围内的说明性文字改为中文**，不要借机全仓库翻译。

用户明确要求其他语言时，按其要求覆盖本节。

## Docstring 格式

- **默认**：**Google 风格**（`Args` / `Returns` / `Raises` 等小节说明用中文）。
- **类 docstring**：首段为摘要；需要多段时空行后接详细说明。
- **按实际语义添加小节**：有参数写 `Args`，有返回写 `Returns`，会向调用方抛出异常写 `Raises`；必要时 `Yields`、`Note`、`Example`（仅非平凡用法）。
- **模块 docstring**：一句说明职责；可选短列表说明主要导出或依赖方向。
- **dataclass / TypedDict / Protocol**：字段名已自解释时可省略逐字段 docstring；公开类型若承载业务含义或单位约束，在类 docstring 或 `Note` 中说明。
- 目标文件**已有**其他合法格式（键值清单、NumPy 风格等）：**沿用既有风格**，只补缺失信息，不强行统一改写。

模板（函数）：

```python
def process_order(order_id: str, *, dry_run: bool = False) -> Result:
    """用一句话说明做什么（面向调用方，不写实现细节）。

    Args:
        order_id: 业务订单唯一标识。
        dry_run: 为 True 时不落库，仅校验并返回预览结果。

    Returns:
        处理结果；失败时 message 须可诊断。

    Raises:
        ValidationError: 入参不合法时抛出。
    """
```

模板（类）：

```python
class OrderService:
    """订单生命周期相关的应用服务。

    线程安全：……（若相关）
    """
```

模板（模块）：

```python
"""本包提供……（一句）。与上层/下层的边界：……（可选）。"""
```

## 按代码角色的注释要点（架构无关）

按**目录名或包名**推断职责时，只写该层**调用方必须知道**的信息，避免把实现细节泄漏到错误的抽象层：

| 角色（示例目录名） | 建议写清的内容 |
|-------------------|----------------|
| 领域 / 模型 / `domain` | 业务规则、不变量、状态机含义、何时非法 |
| 应用 / 用例 / `application` | 用例前置条件、编排顺序假设、幂等与并发 |
| 接口 / API / `api` `interfaces` | 对外协议、错误码、超时、鉴权、线程模型 |
| 基础设施 / 适配 / `infra` | 外部系统映射、重试/降级、仿真与生产差异 |
| 工具 / `utils` `shared` | 副作用、线程安全、性能或缓存假设 |

若项目无上述分层，则按**模块实际职责**写，不强行套用特定架构术语。

## 行内注释（`#`）

- 仅在**非显而易见**处使用：并发、单位、坐标系、魔法数来源、与配置/声明式文件的耦合。
- 禁止重复代码已表达的语义（例如 `# increment i`）。
- 临时规避：`# FIXME:` / `# HACK:` 须带**原因与指向**（issue、文档或责任人可选项）。

## 与配置、测试的关系

- 行为由**外部配置、脚本或声明式定义**（YAML/JSON/XML/SQL 迁移等）决定时，docstring 中**点名相关路径或键**，避免读者只读代码产生误解。
- 公开函数若已有测试，可在 `Note` 中写「详见 `tests/...`」（可选）。

## 执行方式

1. **先读**目标文件上下文的命名与既有风格，再补注释；不统一重排无关格式。
2. **语言**：补充或修改的 docstring、行内注释默认使用**中文**。
3. **优先补**：公开 API、抽象基类、跨包导入的符号、异常类型、长分支中的业务含义。
4. **可不补**：单行 getter、显而易见的 `__str__`、纯数据且字段名自解释的简单 dataclass（除非用户要求全覆盖）。
5. 同一次改动范围内**同一风格**：不要同一文件混用 NumPy 与 Google 等与既有风格冲突的格式。

## 验证（可选）

- 运行项目配置的 linter（`ruff`、`pydocstyle` 等）前，保证 docstring 与类型注解不矛盾。
- 私有方法（`_` 前缀）：一行 docstring 说明副作用即可，不强迫全套 `Args/Returns`。
