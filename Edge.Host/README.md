# Edge.Host

## 目录结构
```
Edge.Host/
  Program.cs
  Edge.Host.csproj
  README.md
```

## 职责
- 作为主机入口，聚合各领域，驱动最小自动化主流程。

## 运行方法
1. 在根目录执行：
   ```bash
   dotnet run --project Edge.Host/Edge.Host.csproj
   ```
2. 控制台将输出完整的「拉取 Issue → AI 决策 → 执行动作 → 创建 MR → 合并 MR」流程。

## 依赖
- .NET 8.0
- 依赖各领域项目（已通过 ProjectReference 引用）

## 扩展
- 可替换 Mock 逻辑为真实领域服务
- 支持依赖注入、配置等
