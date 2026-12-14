# 🏍️ neuSymbolic-Street-bike: The Honest Testbed for Safe Neuromorphic Control

> **Can a brain-inspired controller keep a falling motorcycle upright — and can we *mathematically guarantee* it stays safe?**

This is an open-source MuJoCo testbed for **safe reinforcement learning**. It pits a Spiking Neural Network (SNN) and an MLP baseline against an adversarial environment, guarded by a formally specified **Signal Temporal Logic (STL) runtime safety shield**. 

We don't just report the wins. **We report the failures as loudly as the victories, with bit-exact audit trails.**

---

## 🎯 The Problem: RL Lies in Simulation

Motorcycles below ≈ 5 m/s are unstable, falling inverted pendulums. Standard Reinforcement Learning agents learn to balance perfectly in training, but **fail silently under distribution shift** — a sudden crosswind, a slippery patch, or a slight mass change. 

The community often hides these failures. We ask a different question: *Instead of hoping the policy is robust, can we wrap it in a mathematical safety guarantee that intervenes before it's too late?*

---

## ⚡ The Scientific Takeaway (TL;DR)

> [!IMPORTANT]
> **The shield works. The SNN doesn't — without it.**
> 
> Our adversarial falsification reveals a critical insight: **The SNN's fragility is architectural, not just a limitation of Behaviour Cloning.** An MLP trained with the *exact same* DAgger regime is significantly more robust (~14% fall rate vs ~85% for the SNN under 80 N·m gusts). 
> 
> However, when guarded by the STL shield, **the SNN achieves a 0% fall rate**, proving that neuromorphic efficiency and formal safety are a powerful, viable combination for edge robotics.

---

## 📊 Headline Numbers (Audited, v0.1.0)

*Tested under 80 N·m adversarial crosswinds, 200 simulations per policy.*

| Policy | Falls **Without** Shield | Falls **With** Shield | Shield Intervention Rate |
| :--- | :---: | :---: | :---: |
| 🟢 **PD** (Heuristic Teacher) | 0 / 200 | 0 / 200 | 25 % |
| 🟢 **SAC** (500k steps) | 0 / 200 | 0 / 200 | 27 % |
| 🟡 **MLP** (DAgger Baseline) | 57 / 400 **(14.25 %)** | 5 / 400 **(1.25 %)** | 28 % |
| 🔴 **SNN** (5 Seeds, Median) | **165–187 / 200 (82.5–93.5 %)** | 🟢 **0 / 200 (0 %)** | **53–67 %** |

> [!WARNING]
> **Read the columns together.** A 0% fall rate with a 60% intervention rate means the **shield is doing the heavy lifting**, not the policy. The SNN imitates its teacher in calm weather but shatters under adversarial gusts. The shield is what makes it safe.

---

## 🔬 Core Pillars of the Testbed

| Component | What it does | Why it matters for research |
| :--- | :--- | :--- |
| 🧠 **Neuromorphic Control** | LIF Spiking Neural Network trained via DAgger | Provides a sparse, energy-efficient baseline ready for neuromorphic hardware (Loihi, SpiNNaker). |
| 📊 **MLP Baseline** | Dense network, identical training regime | Isolates architectural fragility from learning-algorithm limitations. |
| 🛡️ **STL Safety Shield** | Enforces `G(\|roll\| < 0.8 rad)` via predictive robustness | Provides a **mathematical guarantee**, replacing fragile reward-shaping hacks. |
| ⚔️ **Adversarial Falsification** | Evolutionary search hunts for worst-case gusts | Proves robustness empirically. If it can break, we find out *how* and *when*. |
| 🔬 **Bit-Exact Auditing** | Logs commit hashes, seeds, and metrics per run | **100% reproducibility.** Reviewers and peers can replay any counterexample. |

---

## 🗺️ Explore the Project

| Page | What's inside |
| :--- | :--- |
| 🏗️ [**Architecture**](Architecture) | Control loop diagrams, component mapping, and design trade-offs. |
| 🧪 [**Reproducing Results**](Reproducing-the-Results) | Exact CLI commands, multi-seed tables, and how to verify our claims. |
| ⚔️ [**Falsification Guide**](Falsification-Guide) | The adversarial envelope, search mechanics, and counterexample replay. |
| 📋 [**Model Card**](Model-Card) | Physics parameters, Meijaard validation status, and **bugs we fixed**. |
| 🚀 [**Roadmap**](Roadmap) | v0.2 goals (DVS event-camera emulation, model mismatch), and how to contribute. |

---

## 🚀 Verify it yourself in 60 seconds

We believe in radical reproducibility. No hidden seeds, no cherry-picked runs.

```bash
# 1. Clone and setup
git clone https://github.com/rafaelcontente/neuSymbolic-Street-bike
cd neuSymbolic-Street-bike
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# 2. Verify the foundation (25 tests, ~15s)
python -m pytest -q 

# 3. Watch the SNN break (and the shield save it)
python src/falsify.py --policies snn --budget 50 --seed 1