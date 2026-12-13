# VIC-HTN: Verifiable Intent Compilation with LLMs as Untrusted Parsers

> **Code and benchmark coming soon.**

**Authors:** Hong Kang, Eric Wang, Oguzhan Baser, Nico Vergauwen, Sam Kazemian, Elahe Sadeghi, Weixu Zhang, Yankai Chen, Xiuying Chen, Xue Liu

## Overview

**VIC-HTN** (*Verifiable Intent Compilation via Hierarchical Task Networks*) is a neuro-symbolic compiler for decentralized finance (DeFi) that restricts the LLM to an untrusted semantic parser emitting only a typed declarative intent (`IntentIR`). A deterministic envelope then completes missing fields, plans hierarchically, grounds execution-critical parameters from a trusted registry and pinned chain state, verifies constraints, and abstains on ambiguous or infeasible requests.

We evaluate VIC-HTN on **RIVET**, a benchmark of 4,300 episodes grounded in real, replay-verified Ethereum mainnet transactions (including 300 mined multi-step composites) across 12,900 natural-language variants.

## Planned Release

We will release the following artifacts under a permissive license:

- [ ] VIC-HTN compiler, protocol registry, and deterministic symbolic envelope
- [ ] RIVET benchmark corpus (4,300 replay-verified episodes and 12,900 NL variants)
- [ ] Pinned state caches, evaluation harness, and reproduction scripts
