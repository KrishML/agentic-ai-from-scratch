# 🏗️ Architecture — From ML Pipelines to Agent Graphs

## 1. Traditional ML / LLM Pipelines

```
Input → Model → Output
```

Stateless, single‑shot, no autonomy.

## 2. Loop‑Based Agents

```
State → Decide → Act → Update → Loop
```

Powerful but fragile:
- Hard to debug
- Easy to infinite‑loop

## 3. Graph‑Based Agents (LangGraph)

```
        ┌────────┐
        │ State  │
        └───┬────┘
            ↓
        ┌────────┐
        │ Decide │◄── LLM
        └───┬────┘
            ↓
        ┌────────┐
        │ Action │◄── Tools
        └───┬────┘
            ↓
        ┌────────┐
        │Reflect │
        └────────┘
```

### Why Graphs Win

- Explicit control flow
- Built‑in safety
- First‑class multi‑agent support

## 4. Multi‑Agent Systems

Supervisor → Planner → Executor → Critic

Agents communicate via **messages**, not shared brains.

---

This architecture scales from toy demos to production systems.
