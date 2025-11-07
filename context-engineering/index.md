# Context Engineering 知识库导航

> **Context Engineering**: 为AI编程助手工程化上下文的学科，使其具备端到端完成工作所需的必要信息。Context Engineering比提示工程好10倍，比直觉编程好100倍。

## 🎯 核心理念

### Prompt Engineering vs Context Engineering

**Prompt Engineering (提示工程):**
- 专注于巧妙的措辞和特定的表达方式
- 局限于如何表达任务
- 就像给某人一张便利贴

**Context Engineering (上下文工程):**
- 提供全面上下文的完整系统
- 包含文档、示例、规则、模式和验证
- 就像编写包含所有细节的完整剧本

### 为什么Context Engineering重要

1. **减少AI失败**: 大多数智能体失败不是模型失败，而是上下文失败
2. **确保一致性**: AI遵循项目模式和约定
3. **支持复杂功能**: AI可以通过适当的上下文处理多步骤实现
4. **自我纠错**: 验证循环允许AI修复自己的错误

## 📚 知识库结构

### Level 0 - 快速入门 (必读)
- **quick-guide.md** - 上下文工程核心概念和快速开始指南 (约200行)

### Level 1 - 方法论深入 (按需)
- **methodology.md** - PRP工作流程详细说明
- **best-practices.md** - 最佳实践和模式
- **templates-guide.md** - 模板使用和定制指南

### Level 2 - 实战应用 (按需)
- **advanced-patterns.md** - 高级上下文工程模式
- **validation-strategies.md** - 验证和质量保证策略
- **troubleshooting.md** - 常见问题和解决方案

### Level 3 - 模板资源 (工具)
- **templates/** - PRP和INITIAL模板库
  - `prp_base.md` - 基础PRP模板
  - `prp_base_tdd.md` - TDD版本PRP模板
  - `initial_template.md` - 特性请求模板
- **examples/** - 示例代码和实现参考

## 🚀 使用流程

### 标准两阶段工作流
1. **Generate Phase**: 创建comprehensive PRP(产品需求提示)
2. **Execute Phase**: 执行PRP实现功能

### 核心组件
- **INITIAL.md**: 特性请求文档
- **PRP**: 包含实现蓝图、验证门和上下文的全面文档
- **Examples**: 代码模式和结构参考
- **Validation Gates**: 可执行的测试和检查

## 🛠️ 实用工具

### Context Engineering 检查清单
- [ ] 提供了全面的文档和API参考
- [ ] 包含了相关的代码示例和模式
- [ ] 定义了可执行的验证门
- [ ] 考虑了常见陷阱和库特性
- [ ] 遵循项目现有约定和结构

### 质量评估标准
- **上下文完整性**: 是否包含了实现所需的所有信息
- **验证可执行性**: AI是否能独立运行所有验证步骤
- **模式一致性**: 是否引用和遵循了现有的项目模式
- **实现路径清晰**: 是否提供了明确的实现步骤
- **错误处理文档**: 是否记录了错误处理模式

## 🎯 成功要素

1. **明确的特性描述**: 在INITIAL.md中详细说明功能和需求
2. **丰富的示例**: examples/文件夹对成功至关重要
3. **验证门**: PRP包含AI必须通过的可执行测试
4. **文档引用**: 包含官方API文档和库指南
5. **项目约定**: 自定义CLAUDE.md以包含项目特定规则

## 📖 相关资源

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Context Engineering Best Practices](https://www.philschmid.de/context-engineering)
- 原始项目: [Context-Engineering-Intro](https://github.com/coleam00/Context-Engineering-Intro)

---

**记住**: Context Engineering的目标是通过全面的上下文实现一次性实现成功。