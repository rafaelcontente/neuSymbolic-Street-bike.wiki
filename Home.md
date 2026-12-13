# 🏍️ neuSymbolic-Street-bike — Wiki

> **Can a brain-inspired controller keep an unstable motorcycle upright — and can we *prove* it stays safe?**

A MuJoCo motorcycle testbed for **safe reinforcement learning**: a spiking neural network (SNN) and an SAC agent, guarded by a formally specified **STL runtime safety shield**, with adversarial falsification, bit-exact audit trails and honest reporting.

---

## 🎯 The problem

Motorcycles below ≈ 5 m/s are **falling inverted pendulums**. Standard RL agents learn to balance in training but **fail silently** under distribution shift — a gust, a slippery patch, a mass change. This project asks: *can we build a controller that not only balances, but comes with a mathematical safety guarantee?*

## 🔬 The approach

| Component | What it does | Why it matters |
|---|---|---|
| 🧠 **Spiking Neural Network** | Brain-inspired, sparse firing, neuromorphic-ready | Efficient control, but fragile without safety |
| 🛡️ **STL Safety Shield** | Enforces `G(\|roll\| < 0.8 rad)` with predictive robustness | **Mathematical guarantee**, not just a reward penalty |
| ⚔️ **Adversarial Falsification** | Evolutionary search hunts for worst-case gusts | Proves robustness — or exposes fragility |
| 📋 **Audit Trail** | Every run logs commit, seeds, hashes, metrics | **Bit-exact reproducibility**, peer-review ready |

---

## 📊 Headline numbers (audited, v0.1.0)

> [!IMPORTANT]
> **The shield works. The SNN doesn't — without it.**

| Policy | Falls without shield | Falls with shield | Shield intervention |
|---|---|---|---|
| 🟢 **PD** (teacher) | 0 / 200 | 0 / 200 | 25 % |
| 🟢 **SAC** (500 k steps) | 0 / 200 | 0 / 200 | 27 % |
| 🔴 **SNN** (5 seeds, median) | **175 / 200 (87.5 %)** | 🟢 0 / 200 | 53–67 % |

> [!WARNING]
> **Read the two columns together.** A low fall rate with high intervention means the **shield**, not the policy, is doing the work. The SNN imitates its PD teacher in calm weather but **breaks under adversarial gusts** — and the shield saves it 53–67% of the time.

---

## 🗺️ What you'll find here

| Page | What's inside |
|---|---|
| 🏗️ [**Architecture**](Architecture) | Control loop diagram, component map, design choices |
| 🧪 [**Reproducing the results**](Reproducing-the-Results) | Exact commands, audited numbers, multi-seed tables |
| ⚔️ [**Falsification guide**](Falsification-Guide) | Adversarial envelope, search mechanics, counterexample replay |
| 📋 [**Model card**](Model-Card) | Physics parameters, Meijaard validation, limitations, bugs fixed |
| 🚀 [**Roadmap**](Roadmap) | v0.2 goals, good-first-issues, how to contribute |

---

## ✅ Status

| Metric | Value |
|---|---|
| 🧪 **CI tests** | 25 passing |
| 📦 **Release** | [v0.1.0](https://github.com/rafaelcontente/neuSymbolic-Street-bike/releases/tag/v0.1.0) |
| 📜 **License** | Apache-2.0 |
| 📖 **Cite** | `CITATION.cff` |
| 🌐 **Live demo** | [GitHub Pages](https://rafaelcontente.github.io/neuSymbolic-Street-bike/) |

---

## 🚀 Get started in 60 seconds

```bash
git clone https://github.com/rafaelcontente/neuSymbolic-Street-bike
cd neuSymbolic-Street-bike
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python -m pytest -q                    # 25 tests, ~15 s
python src/falsify.py --policies snn --budget 50 --seed 1

You'll see the SNN fall ~44/50 times without the shield,﻿ and 0/50 with it.‭

⚠️ What this is not
[!︄CAUTION]
This is a research prototype.︊ It is not a certified safety system and not for any real vehicle.⁣ Safety claims hold only inside the declared envelope (3.5–4.5 m/s, μ 0.7–1.1, gusts ≤ 80 N·m). See Model card for full limitations.⁮

💬 Contribute

Open problems are open invitations.⁢ Pick a [good first issue](https://github.com/rafaelcontente/neuSymbolic-Street-bike/issues/1) or open a discussion.⁮ Negative results welcome — this project reports its failures as loudly as its victories.︄

Star the repo · [★ GitHub](https://github.com/rafaelcontente/neuSymbolic-Street-bike)