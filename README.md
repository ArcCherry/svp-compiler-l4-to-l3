# SVP Compiler: L4 → L3

将 L4 Logic Chain 编译为 L3 Logic Block 的 AI 编译器。

## 职责

- 读取 L4 流程定义
- 为每个 `process` 类型的 step 生成 L3 Block
- 识别需要的类型定义
- 生成伪代码、契约、错误处理

## 输入

`.svp/l4/flows.yaml`

## 输出

`.svp/l3/{domain}.yaml`

## 使用

```bash
# 通过 MCP
svp_compile(level: 4)

# 或直接
npx @semanticvoxelprotocol/compiler-l4-to-l3 --project . --input .svp/l4/flows.yaml
```
