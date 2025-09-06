# IssueDomain

## 目录结构
```
IssueDomain/
  Models/
  Ports/
  Infra/
  Extensions/
  Tests/
  copilot-instructions.md
  README.md
```

## 职责
- Issue 生命周期、标签、注释、MR 创建/合并

## 依赖
- .NET 8.0
- 推荐通过依赖注入扩展 `AddIssueDomain`

## 测试用法
- 进入 Tests 目录，运行 `dotnet test`
- 所有测试初始为 [Fact(Skip="TDD")]

## 领域契约导出
- 端口与模型已导出至 `.share/IssueDomain/`
