# Distributed Real-Time Orchestration of AI Agents on Edge-Cloud Architectures

**Verification of latency and consistency guarantees**

*Orchestration distribuée et temps réel d'agents IA sur architectures Edge-Cloud : vérification des garanties de latence et de cohérence*

## Context

Distributed AI-agent applications (edge intelligence) have to split computation between resource-constrained **Edge** nodes and the **Cloud**. Network dynamics and fluctuating resources make scheduling hard. This project tackles the problem from two sides and confronts them:

1. **Formal part (model checking).** Model data flows and scheduling policies as timed transition systems or timed automata. Specify properties in Metric Temporal Logic (MTL) or timed CTL, e.g.:
   > *It is always true that if a critical task is submitted, its result is processed and transmitted with a latency below Δ ms, even under network congestion.*

   Tool: **UPPAAL**.

2. **Experimental part.** Build a lightweight container orchestrator (K3s-style, or a custom design) that simulates an Edge-Cloud environment, drives AI agents built with a mainstream framework (**CrewAI**), and compare its measured performance with the bounds proved by model checking under different network loads.

## Repository layout

```
.
├── ROADMAP.md          
└── .github/            
```
