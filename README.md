# garden-crosswalk · 跨线映射表


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Markdown` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-crosswalk/commits/main) · **门户与治理**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

> 回答：27 条线之间的数据、判据、失效模式、契约如何精确对应？

本仓是千界花园的连接层地图，把散落在各仓的对应关系收敛成可查询的单页：

- 失效模式映射：SID-F1/F2/F3/F6/F7/F8 在每条线的具体表现（含 TOE-SYLVA 260 公理、VEA 基率平原等真实案例）
- 数据流映射：C1-C5 契约在跨线流转中的角色与验证点
- 判据互操作表：每种判据的产生方、消费方、格式
- 分工矩阵（含方法同构标记）：27 条线各自不可替代的贡献

详情见 docs/跨线映射表.md。

---

**跨线连接层**：[映射表](https://github.com/YIMENGLAOSHI/garden-crosswalk) · [领域模板](https://github.com/YIMENGLAOSHI/garden-templates) · [端到端演示](https://github.com/YIMENGLAOSHI/garden-demo) · [总索引](https://github.com/YIMENGLAOSHI/garden-index)

---

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 跨线映射表：数据/判据/失效模式/契约在 27 条线之间的精确对应关系 |
| 所属体系 | 门户与治理 |
| 主语言 | Markdown |
| 提交 / 最近推送 | 11 次提交 / 2026-12-12 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

**花园运营层**：[状态登记](https://github.com/YIMENGLAOSHI/garden-registry) · [证据链（已归档→registry）](https://github.com/YIMENGLAOSHI/garden-registry) · [自我审计（已归档→registry）](https://github.com/YIMENGLAOSHI/garden-registry) · [总索引](https://github.com/YIMENGLAOSHI/garden-index)

## 目录说明

| 目录 | 用途 |
|---|---|
| `docs/` | 跨线映射表：编号、定位、失败码三张表，各线互指的单一事实源 |

## 复现命令

```bash
# 映射表结构自检（与 CI 一致）
python3 - <<'PY'
text = open("docs/跨线映射表.md", encoding="utf-8").read()
for sec in ("## 一、", "## 二、", "## 三、"):
    assert sec in text, "missing section %s" % sec
assert "| 失败码 |" in text
print("mapping table OK")
PY
```

未在本机验证：无。
