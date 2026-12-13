# neuSymbolic-Street-bike — Wiki

A MuJoCo motorcycle testbed for **safe reinforcement learning**: a spiking neural network (SNN) and an SAC agent, guarded by a formally specified **STL runtime safety shield**, with adversarial falsification, bit-exact audit trails and honest reporting.

## Headline numbers (audited, v0.1.0)

| Policy | Falls without shield | Falls with shield | Shield intervention |
|---|---|---|---|
| PD (teacher) | 0 / 200 | 0 / 200 | 25 % |
| SAC (500 k steps) | 0 / 200 | 0 / 200 | 27 % |
| **SNN** (5 seeds, median) | **175 / 200 (87.5 %)** | 0 / 200 | 53–67 % |

The SNN is a behaviour-cloned PD that **breaks under adversarial gusts**; the shield is what keeps it upright. Read the two columns together.

## Pages

- **Architecture** — how the env, shield and policies fit together
- **Reproducing the results** — exact commands and audited numbers
- **Falsification guide** — hunting and replaying counterexamples
- **Model card** — physics, Meijaard validation, limitations
- **Roadmap** — v0.2 goals (mirrors the pinned issue #1)

## Status

- CI: 25 tests passing
- Release: [v0.1.0](https://github.com/rafaelcontente/neuSymbolic-Street-bike/releases/tag/v0.1.0)
- License: Apache-2.0 · Cite: `CITATION.cff`

> Research prototype. **Not** a certified safety system and **not** for any real vehicle.
