# Multi-Agent LLM Wiki — 测试用例池

**技能名称**：multi-agent-llm-wiki
**测试日期**：2026-06-13
**测试版本**：v1.0.0

---

## 语法验证

| 用例ID | 测试项 | 输入 | 预期结果 | 通过条件 |
|--------|--------|------|----------|----------|
| TC-SYNTAX-001 | frontmatter格式 | SKILL.md内容 | YAML格式正确 | 以`---`开头结尾 |
| TC-SYNTAX-002 | 必需字段 | frontmatter | 含name/description/version/author/license/platforms/type/metadata | 8字段存在 |
| TC-SYNTAX-003 | description长度 | description内容 | ≤1024字符 | `len <= 1024` |
| TC-SYNTAX-004 | description开头 | description内容 | 以"Use when"开头 | startswith("Use when") |
| TC-SYNTAX-005 | type字段 | frontmatter.metadata | type为workflow | `type == "workflow"` |

---

## 功能测试 - 蚁群角色

| 用例ID | 测试项 | 输入 | 预期结果 | 通过条件 |
|--------|--------|------|----------|----------|
| TC-ANT-001 | Lead存在 | agents检查 | 主协调者定义完整 | 有Lead指令模板 |
| TC-ANT-002 | Scout存在 | agents检查 | 侦察蚁定义完整 | 有Scout指令模板 |
| TC-ANT-003 | Worker存在 | agents检查 | 工蚁定义完整 | 有Worker指令模板 |
| TC-ANT-004 | Reviewer存在 | agents检查 | 护法定义完整 | 有Reviewer指令模板 |

---

## 功能测试 - 三大操作

| 用例ID | 测试项 | 输入 | 预期结果 | 通过条件 |
|--------|--------|------|----------|----------|
| TC-OP-001 | Ingest操作 | ingest命令 | Scout→Worker→Reviewer流程 | 三阶段流程完整 |
| TC-OP-002 | Query操作 | query命令 | 搜索Wiki→综合回答 | 有搜索+回答流程 |
| TC-OP-003 | Lint操作 | lint命令 | 脚本扫描→问题报告 | 有检查项定义 |

---

## 功能测试 - 首次引导

| 用例ID | 测试项 | 输入 | 预期结果 | 通过条件 |
|--------|--------|------|----------|----------|
| TC-INIT-001 | 首次引导触发 | vault不存在 | 触发引导流程 | 不崩溃 |
| TC-INIT-002 | 目录结构创建 | 用户确认路径 | 自动创建目录 | raw/wiki都创建 |
| TC-INIT-003 | 配置文件保存 | 初始化完成 | vault.json保存 | 配置文件存在 |

---

## 边界测试

| 用例ID | 测试项 | 输入 | 预期结果 | 通过条件 |
|--------|--------|------|----------|----------|
| TC-BOUND-001 | vault未配置 | 任意命令 | 触发首次引导 | 不崩溃 |
| TC-BOUND-002 | 源文件不存在 | ingest不存在的文件 | 友好错误提示 | 不崩溃 |
| TC-BOUND-003 | 查询无结果 | query无相关内容 | 输出建议 | 不崩溃 |
| TC-BOUND-004 | 多文件ingest部分失败 | 部分文件不存在 | 继续处理其他 | 不卡住 |

---

## 回归测试用例

| 用例ID | 测试项 | 输入 | 预期结果 | 通过条件 |
|--------|--------|------|----------|----------|
| RE-FM-001 | frontmatter完整性 | 修改必填字段 | 报错提示缺失 | 字段完整时正常 |
| RE-ANT-001 | 蚁群协作流程 | 完整ingest | Scout→Worker→Reviewer | 三阶段顺序执行 |
| RE-OP-001 | Ingest→Wiki更新 | ingest文件 | wiki页面创建+index更新 | wiki目录有变化 |
| RE-OP-002 | Query结果引用 | query问题 | 有来源引用 | 输出包含[[]]引用 |
| RE-ERR-001 | vault损坏 | 配置文件格式错误 | 提示重新初始化 | 不崩溃 |
| RE-ERR-002 | 目录结构缺失 | raw目录不存在 | 自动创建 | 不崩溃 |