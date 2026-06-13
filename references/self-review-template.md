# Self-Review Template — 自审模板

> 每次发布前使用此模板进行自我审核。

**技能名称**：multi-agent-llm-wiki
**审核人**：[填写]
**审核日期**：YYYY-MM-DD

---

## 发布前检查清单

### 1. 基础信息核对
- [ ] SKILL.md 存在
- [ ] description 以 "Use when" 开头
- [ ] frontmatter 字段完整（name/description/version/author/license/platforms/metadata）
- [ ] type 为 workflow

### 2. 引用文件检查
- [ ] references/test_pool.md 存在
- [ ] references/failure_case_log.md 存在
- [ ] references/self-review-template.md 存在

### 3. 蚁群角色体系验证
- [ ] Lead（主协调者）定义完整
- [ ] Scout（侦察蚁）定义完整
- [ ] Worker（执行者）定义完整
- [ ] Reviewer（审查者）定义完整

### 4. 三大操作验证
- [ ] Ingest 操作流程完整（Scout→Worker→Reviewer）
- [ ] Query 操作流程完整（搜索→综合→输出）
- [ ] Lint 操作定义完整（检查项+报告）

### 5. 首次用户引导
- [ ] 引导触发条件明确
- [ ] 目录结构创建流程完整
- [ ] 配置文件保存逻辑正确

### 6. 错误处理
- [ ] vault 未配置处理
- [ ] 源文件不存在处理
- [ ] 配置文件损坏处理
- [ ] 边界场景覆盖完整

### 7. 测试覆盖
- [ ] test_pool.md 测试用例 ≥ 10条
- [ ] 覆盖语法验证
- [ ] 覆盖蚁群角色
- [ ] 覆盖三大操作
- [ ] 覆盖边界测试
- [ ] 覆盖回归测试

---

## 自审结论

| 检查项 | 结果 | 备注 |
|--------|------|------|
| 基础信息 | ✅ / ❌ | |
| 引用文件 | ✅ / ❌ | |
| 蚁群角色 | ✅ / ❌ | |
| 三大操作 | ✅ / ❌ | |
| 首次引导 | ✅ / ❌ | |
| 错误处理 | ✅ / ❌ | |
| 测试覆盖 | ✅ / ❌ | |

**自审结论**：✅ 可以发布 / ⚠️ 需要修复 / ❌ 阻塞发布

**需要修复的问题**：
1. [填写问题]
2. [填写问题]

**审核人签名**：________________