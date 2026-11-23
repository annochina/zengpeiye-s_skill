---
name: ddd-docstrings
description: >-
  Chinese docstrings for DDD-style layered code (domain, application, interfaces,
  infrastructure). Layer-specific what to document, aggregates, adapters, and
  optional declarative steps (BT/XML/YAML). Use with chinese-docstrings for
  language and Google style. Use when the user asks for 分层注释, DDD docstrings,
  or comments under domain/application/interfaces/infrastructure.
---

# DDD 分层：注释与 Docstring 补充规范

## 定位

- **语言、Google 风格、手术式改动**：以 [chinese-docstrings](../chinese-docstrings/SKILL.md) 为基线（若用户未指定语言，默认中文）。
- **本文**只补充 **四层（或类似分层）职责下写什么**，以及与**声明式配置、可注册步骤、外部适配器**相关的说明习惯；不绑定具体业务域（零售、操控、导航等）。

## 目标

让读代码的人能分清：**业务规则在哪一层、编排在哪一层、对外契约在哪一层、外部系统映射在哪一层**。不为显而易见代码堆字，但**聚合不变量、用例边界、对外协议、适配器降级**必须可追溯。

## 分层注释要点

| 层（常见目录） | 应写清 | 避免 |
|----------------|--------|------|
| **domain/** | 业务规则、聚合根/实体职责、不变量、何时非法、领域事件含义 | 具体 broker topic、HTTP 路径、SDK 类名（除非领域类型本身表达该概念） |
| **application/** | 用例意图、调用顺序假设、幂等/并发、与领域服务的协作边界 | 重复 domain 已写的规则细节 |
| **interfaces/** | 对外协议：API/消息/CLI 的入参语义、错误表现、超时、线程/回调模型 | 实现类内部的适配细节 |
| **infrastructure/** | 端口实现：外部系统映射、配置键、重试/降级、仿真与生产差异 | 用基础设施细节「解释」本应在 domain 表达的业务规则 |

**依赖方向**：docstring 表述应符合「向内依赖 domain」——上层可提下层**抽象契约**，下层 docstring **不得**依赖上层用例名。

## Docstring 格式（分层场景）

- 服务类、实体、值对象、应用服务方法：优先 **Google 风格**（中文小节）。
- **可注册的原子步骤**（如装饰器 `@step`、`@handler` 等）：若项目已约定**键值清单** docstring（`name:` / `description:` / `args:` / `input:` / `output:` / `block:` / `note:` 等），视为合法，**不必**强行改成 `Args`/`Returns`；缺失的黑板键、配置键、与声明式节点名的对应关系须补全。

模板（应用服务方法）：

```python
def place_order(self, command: PlaceOrderCommand) -> OrderId:
    """提交下单用例。

    Args:
        command: 下单命令；须已通过领域校验。

    Returns:
        新订单标识。

    Raises:
        DomainValidationError: 违反聚合不变量时抛出。
    """
```

模板（聚合根）：

```python
class Order:
    """订单聚合根。

    不变量：行项非空；状态仅允许 draft → submitted → …
    """
```

模板（基础设施适配器）：

```python
class PaymentGatewayAdapter:
    """支付网关端口实现。

    映射：内部 ``PaymentIntent`` ↔ 供应商 CreateCharge API。
    降级：超时后……（若存在）
    """
```

## 声明式配置与步骤

当行为由 **XML / YAML / JSON** 等声明式定义驱动时：

- 在对应 **步骤类、工厂或加载器** 的 docstring 中**点名配置路径或逻辑类型键**（如任务类型枚举值、节点名），避免读者只读 Python 误以为逻辑全在代码里。
- 步骤 docstring 说明：**读写的共享上下文键**、前置条件、与声明式文件中节点 id/类型的对应（若不能从配置一眼看出）。
- 已用键值清单 `input` / `output` 描述上下文键时，不重复长段；**仍缺**的信息用 `note:` 或 `description:` 补一行。

## 行内注释（分层相关）

- **domain**：标出非显而易见的业务例外、单位、状态机转移条件。
- **infrastructure**：标出与供应商文档不一致的 workaround、重试次数来源（配置键）。
- 禁止用 `#` 重复 docstring 已写的分层职责说明。

## 与测试的关系

- 跨层契约（尤其 **interfaces** 与 **application**）若有契约测试或集成测试，可在 `Note` 中写「详见 `tests/...`」（可选）。

## 执行方式

1. 先判断目标符号所在**层**，再按上表补注释；不跨层抄袭表述。
2. 先读文件既有风格；与 **chinese-docstrings** 冲突时，以**本文件既有风格**为准，只补缺口。
3. **优先补**：聚合根、领域服务、应用服务公开方法、端口接口、对外 API 实现、跨包导出符号。
4. **可不补**：纯透传 DTO、单行 getter、字段名已自解释且无不变量的 dataclass（除非用户要求全覆盖）。
5. 同一次改动内不混用 NumPy / Google / 键值清单等多种风格于**同一类**。

## 验证（可选）

- docstring 与类型注解一致；私有方法（`_` 前缀）一行说明副作用即可。
- 可用项目已配置的 `ruff` / `pydocstyle` 等检查工具。
