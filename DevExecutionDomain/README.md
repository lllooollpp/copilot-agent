# DevExecutionDomain

## 目录结构
```
DevExecutionDomain/
  Models/
  Ports/
  Infra/
  Extensions/
  Tests/
  copilot-instructions.md
  README.md
```

## 职责
- 开发过程自动化，驱动 VS Code 行为

## 依赖
- .NET 8.0
- 推荐通过依赖注入扩展 `AddDevExecutionDomain`

## 测试用法
- 进入 Tests 目录，运行 `dotnet test`
- 所有测试初始为 [Fact(Skip="TDD")]

## 领域契约导出
- 端口与模型已导出至 `.share/DevExecutionDomain/`
