<!--
Sync Impact Report:
Version: None → 1.0.0 (MAJOR bump - initial constitution creation)
Modified Principles: None (initial creation)
Added Sections: 
  - Core Principles (5 principles)
  - Technology Stack Constraints
  - Development Workflow
Removed Sections: None
Templates Status:
  ✅ plan-template.md - Constitution Check section compatible
  ✅ spec-template.md - No changes needed
  ✅ tasks-template.md - No changes needed
Follow-up TODOs: None
-->

# Git GPUI Constitution

## Core Principles

### I. Rust-First Architecture
所有核心功能必须使用Rust实现。Rust的选择确保内存安全、并发性能和系统可靠性。代码必须遵循Rust最佳实践，包括所有权模型、错误处理和生命周期管理。禁止使用unsafe代码块，除非有明确的性能需求且经过充分论证。

### II. GPUI Component-Based UI
用户界面必须使用gpui和gpui-component框架构建。所有UI组件必须基于gpui-component架构，确保组件化、可复用性和一致的UI体验。组件必须遵循单一职责原则，保持组件小而专注。UI状态管理必须通过gpui的状态管理系统进行。

### III. Git2-rs Integration (NON-NEGOTIABLE)
所有Git操作必须通过git2-rs库进行。禁止直接调用git命令行工具或使用其他Git库。git2-rs提供了完整的Git操作API，确保跨平台兼容性和性能。所有Git操作必须包含适当的错误处理和用户友好的错误消息。

### IV. Test-First Development
关键功能必须采用测试驱动开发（TDD）。在实现任何Git操作功能之前，必须先编写测试用例。测试必须覆盖单元测试、集成测试和UI测试。Git操作相关的测试必须使用真实的Git仓库或临时测试仓库。所有测试必须在CI/CD流程中自动运行。

### V. Performance & Responsiveness
UI操作必须保持流畅，60fps帧率目标。Git操作不应阻塞UI线程，所有耗时操作必须在后台线程执行。大仓库操作（如diff、log）必须支持增量加载和分页。内存使用必须优化，避免在处理大型仓库时出现内存溢出。

## Technology Stack Constraints

**核心语言**: Rust (edition 2024+)  
**UI框架**: gpui, gpui-component  
**Git库**: git2-rs  
**测试框架**: cargo test (内置)  
**目标平台**: 跨平台（macOS, Linux, Windows）

所有依赖必须通过Cargo.toml管理。禁止引入不必要的依赖。新增依赖必须经过性能和安全审查。

## Development Workflow

**代码审查**: 所有PR必须验证是否符合本宪法原则。特别是Git操作必须通过git2-rs实现，UI组件必须使用gpui-component。

**测试要求**: 新功能必须包含相应的测试。Git操作功能必须包含集成测试，使用真实或模拟的Git仓库。

**性能审查**: 任何可能影响性能的变更必须包含性能基准测试。UI操作必须保持响应性。

**文档要求**: 所有公共API必须包含文档注释。复杂Git操作必须包含使用示例。

## Governance

本宪法优先于所有其他开发实践。修改宪法需要：
1. 文档化修改理由
2. 评估对现有代码的影响
3. 提供迁移计划（如适用）
4. 更新版本号（遵循语义化版本）

所有PR和代码审查必须验证是否符合宪法原则。复杂性必须经过充分论证。违反宪法原则的代码必须修改或提供明确的例外理由。

**Version**: 1.0.0 | **Ratified**: 2025-01-27 | **Last Amended**: 2025-01-27
