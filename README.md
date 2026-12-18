# 陈啸宇 · Hilbert-1205

厦门大学信息与计算科学本科生（2023–2027），关注 **AI for Science、数值方法** 与 **可复现研究**。

`Python` · `PyTorch` · `NumPy` · `MATLAB` · `Lean 4` · `LaTeX`

---

## 开源贡献

### Left to Solve / Open Math Agents

Lean 4 归约 `reductions/oeis-a085495.R3.lean` 已合并到 [lefttosolve2/open-math-agents](https://github.com/lefttosolve2/open-math-agents)：

- [PR #297119](https://github.com/lefttosolve2/open-math-agents/pull/297119)，2026-12-17 已合并
- 该工作将目标化归为四个待证输入，通过上游 Lean 4 类型检查与公理审计

## 精选项目

### PINNs Burgers 方程复现

用 PyTorch 复现 PINNs 的连续时间 Burgers 方程正/反问题：对比 Adam 与 L-BFGS，并补做 L-BFGS 训练阶段。Forward 相对 L2 误差 **0.155%**；Inverse 从 2000 个观测中恢复 `λ1=0.9993`、`λ2=0.00319`。

[代码](https://github.com/Hilbert-1205/pinns-burgers-repro) · [复现报告](https://github.com/Hilbert-1205/pinns-burgers-repro/blob/main/report.md)

### CFDPython：12 Steps to Navier–Stokes

用 NumPy 独立实现 12 步有限差分教程，补充 CFL 稳定性、网格收敛阶与解析解验证。观测收敛阶约 **1.0**；Channel flow 相对 Poiseuille 解析解的 L2 误差降至 **0.41%**。

[代码](https://github.com/Hilbert-1205/cfd-12-steps-repro) · [复现报告](https://github.com/Hilbert-1205/cfd-12-steps-repro/blob/main/report.md)

---

以可复现的代码、数据和文档，把计算结果讲清楚。
