# Computational Models of Memory and Forgetting

How do memories strengthen, fade, interfere with one another, and get retrieved? This project explores those questions through 14 computational models in Python, building from a single exponential decay curve to Hopfield networks that reconstruct corrupted memories.

Each model addresses a limitation or question raised by earlier ones. The notebooks include the math, code, plots, and interpretation, and the later ones also cover hypotheses and limitations.

## Key Results

- **Theory matches simulation (Model 10).** A derived equilibrium for memory strength under random rehearsal and decay matches Monte Carlo means with a mean absolute error of approximately 0.0012.
- **Overlapping memories merge (Model 12).** In a small Hebbian network, two memories sharing one neuron collapse into a single merged pattern during retrieval. Nonoverlapping memories are retrieved with zero intrusions.
- **Stored memories compete (Model 14).** At 40% cue corruption, a 100-neuron Hopfield network storing one memory recovers it in 100% of trials. With five stored memories, exact recovery falls to 46.8%.

![Effect of memory interference on Hopfield network retrieval robustness](images/model_14_retrieval_comparison.png)

## Models

| # | Model | Core idea |
|---|---|---|
| | **Phase 1: Memory Dynamics** | |
| 1 | [Passive Decay](phase_01_memory_dynamics/01_passive_decay.ipynb) | Memory strength decays exponentially |
| 2 | [Reinforcement](phase_01_memory_dynamics/02_memory_reinforcement.ipynb) | A review strengthens a memory, with diminishing returns |
| 3 | [Spaced Repetition](phase_01_memory_dynamics/03_spaced_repetition.ipynb) | Periodic reviews keep a memory retrievable for longer |
| 4 | [Consolidation](phase_01_memory_dynamics/04_memory_consolidation.ipynb) | Each review also slows future decay |
| 5 | [Interference](phase_01_memory_dynamics/05_memory_interference.ipynb) | New learning weakens an existing memory |
| 6 | [Competitive Retrieval](phase_01_memory_dynamics/06_competitive_retrieval.ipynb) | An intact memory can lose to a stronger competitor |
| | **Phase 2: Synaptic Plasticity** | |
| 7 | [Hebbian Learning](phase_02_synaptic_plasticity/07_hebbian_learning.ipynb) | Coactive neurons strengthen their connection |
| 8 | [Bounded Hebbian Learning](phase_02_synaptic_plasticity/08_bounded_hebbian_learning.ipynb) | Strengthening slows as a connection nears its maximum |
| 9 | [Rehearsal and Decay](phase_02_synaptic_plasticity/09_hebbian_learning_with_rehearsal_and_decay.ipynb) | Random rehearsal competes with forgetting |
| | **Phase 3: Stochastic Analysis** | |
| 10 | [Monte Carlo Rehearsal](phase_03_stochastic_analysis/10_monte_carlo_rehearsal.ipynb) | Repeated simulations test a derived equilibrium |
| | **Phase 4: Recurrent Networks** | |
| 11 | [Interacting Neurons](phase_04_recurrent_networks/11_interacting_neurons.ipynb) | Excitation, inhibition, input, and threshold shape activity |
| 12 | [Hebbian Network Learning](phase_04_recurrent_networks/12_hebbian_network_learning.ipynb) | A network learns patterns and recalls them from partial cues |
| | **Phase 5: Associative Memory** | |
| 13 | [Hopfield Networks](phase_05_associative_memory/13_hopfield-network.ipynb) | Memories act as stable states of an energy function |
| 14 | [Retrieval Robustness](phase_05_associative_memory/14_retrieval_robustness.ipynb) | Cue corruption and competing memories limit recall |

## Selected Findings

### Rehearsal vs. forgetting (Models 9 and 10)

At each step, a connection is rehearsed with probability $p$ or decays:

$$
w_{t+1} =
\begin{cases}
w_t + \eta(1-w_t) & \text{with probability } p \\
w_t - \lambda w_t & \text{with probability } 1-p
\end{cases}
$$

Setting the expected change to zero gives the long-run mean strength ([handwritten derivation](images/equilibrium_derivation.png)):

$$
w^* = \frac{p\eta}{p\eta + (1-p)\lambda}
$$

Model 10 tests this with 1,000 simulations at each of 25 rehearsal probabilities. With $\eta = 0.05$ and $\lambda = 0.01$, the equilibrium reaches the 0.5 retention threshold at $p_c = 1/6 \approx 0.167$.

The probability of finishing above that threshold rises along an S-shaped curve rather than switching on at a sharp cutoff.

### Learning and crosstalk in a network (Model 12)

Bounded Hebbian learning extends to a full network in matrix form, with self-connections removed:

$$
W_{t+1} = W_t + \eta(\mathbf{x}\mathbf{x}^T)\odot(1-W_t)
$$

After training, a six-neuron network rebuilds a three-neuron pattern from a single active neuron and holds it without further input. When two stored patterns share a neuron, activity spreads from one representation to the other during retrieval.

Neither memory's learned connections are erased, but the network cannot recall the tested overlapping patterns independently. In contrast, both nonoverlapping patterns are successfully reconstructed with zero unintended neural activations.

### Retrieval under corruption (Models 13 and 14)

The implemented Hopfield networks use bipolar states ($\pm 1$), symmetric weights, zero self-connections, and asynchronous updates that never increase the network's energy:

$$
E(\mathbf{x}) = -\frac{1}{2}\mathbf{x}^T W \mathbf{x}
$$

Model 14 flips a fraction of a stored pattern's neurons and measures how often a 100-neuron network recovers the intended pattern exactly.

The experiments use 500 retrieval trials per corruption level, with randomized corruption locations and asynchronous update orders. The five-memory condition uses ten independently trained networks sharing one target memory, with 50 trials per network at each corruption level.

Across ten corruption levels and two memory-load conditions, a total of 10,000 Monte Carlo retrieval trials are conducted.

| Cue corruption | 1 stored memory | 5 stored memories |
|---:|---:|---:|
| 10% | 100% | 100% |
| 25% | 100% | 98.8% |
| 40% | 100% | 46.8% |
| 49% | 100% | 1.0% |
| 50% | 49.2% | 0.2% |
| 51% | 0% | 0% |

With one memory, recall succeeds below 50% corruption and fails above it, where the network instead converges to the inverse pattern. At exactly 50% corruption, retrieval succeeds in 49.2% of trials, closely matching the theoretical prediction of 50%.

With five stored memories, retrieval performance declines earlier and more gradually across the tested corruption levels, demonstrating reduced robustness due to interference between memory representations.

Despite achieving only 46.8% exact retrieval success at 40% corruption, the five-memory networks maintain a mean bitwise accuracy of 83.4% across all trials. Unsuccessful exact retrieval therefore does not necessarily imply complete loss of information about the intended memory.

## Getting Started

```bash
git clone https://github.com/arjundutia/neural-forgetting.git
cd neural-forgetting
pip install numpy matplotlib notebook
jupyter notebook
```

Each notebook is self-contained, so you can open any model directly or follow them in order.

The notebooks were created with Python 3.13. Models 10, 13, and 14 use fixed random seeds for reproducibility. Model 9 does not, so its curves change between runs.

## Limitations

These are simplified computational models, not biologically accurate simulations. Parameters such as learning rates, decay rates, and thresholds were chosen by hand rather than fitted to human or neural data.

The network experiments are also relatively small, using 6 to 100 neurons and at most five stored memories. Model 14 evaluates one target memory across ten independent sets of competing memories, limiting the generalizability of its quantitative results.

Agreement between mathematical predictions and simulations establishes consistency within the model's assumptions rather than biological validity.

## Next Steps

- **Model 15:** Investigate how network size, memory load, and pattern similarity affect storage capacity and retrieval interference.
- **Model 16:** Introduce synaptic decay and rehearsal into recurrent associative memory networks.
- Combine learning, consolidation, interference, and forgetting in a unified computational memory system.
- Produce a research report documenting the mathematical foundations, experimental methodology, results, and limitations.

## Reference

Hopfield, J. J. (1982). Neural networks and physical systems with emergent collective computational abilities. *Proceedings of the National Academy of Sciences, 79*(8), 2554–2558. https://doi.org/10.1073/pnas.79.8.2554