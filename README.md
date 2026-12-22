# Computational Models of Memory and Forgetting

A Python project exploring how memories can be represented, strengthened, forgotten, interfered with, and retrieved using simple computational models.

The goal of this project is to build increasingly sophisticated models of memory while developing an intuitive understanding of the mathematics and computational principles behind learning and forgetting.

# Models

## Phase 1 - Memory Dynamics

### Model 1 — Passive Memory Decay

Introduces a numerical representation of memory strength over time using exponential decay.

### Model 2 — Memory Reinforcement

Models how repeated reinforcement can strengthen a memory and keep it above a retrieval threshold.

### Model 3 — Spaced Repetition

Models how periodically reinforcing a memory can preserve its retrievability over longer periods of time.

### Model 4 — Memory Consolidation

Builds upon spaced repetition by allowing the decay rate to decrease as a memory is repeatedly reinforced, representing increasing resistance to forgetting.

### Model 5 — Memory Interference

Models how the formation of a new memory can interfere with and weaken the retrievability of an existing memory.

### Model 6 — Competitive Retrieval

Models retrieval as competition between memories, where a stronger competing memory can prevent another memory from being successfully retrieved.

## Phase 2 - Synaptic Plasticity

### Model 7 — Hebbian Learning

Introduces Hebbian learning, where the strength of a connection increases based on the simultaneous activity of presynaptic and postsynaptic neurons.

This allows memory strength to emerge from simulated neural activity rather than being manually assigned.

### Model 8 — Bounded Hebbian Learning

Extends the Hebbian learning model by introducing diminishing strengthening as a connection approaches its maximum strength.

This prevents connection strength from increasing indefinitely and causes repeatedly activated connections to converge toward an upper bound.

### Model 9 — Hebbian Learning with Rehearsal and Decay

Combines Hebbian strengthening with exponential decay.

At each event, a memory may be rehearsed, causing its neural connection to strengthen, or remain inactive, causing the connection to decay.

The model also compares several rehearsal probabilities to explore how rehearsal frequency affects long-term connection strength. More frequent rehearsal produces stronger and more persistent connections, while infrequent rehearsal allows decay to dominate.

## Phase 3 - Stochastic Analysis

### Model 10 — Monte Carlo Simulation of Rehearsal and Forgetting

Runs the rehearsal-and-decay model 1,000 times at each of 25 rehearsal probabilities to measure average final connection strength, variability between simulations, and the probability that a memory stays above a retention threshold.

Retention rises along an S-shaped curve rather than switching on at a sharp cutoff. The simulated means match the derived theoretical equilibrium

$$
w^* = \frac{p\eta}{p\eta + (1-p)\lambda}
$$

with a mean absolute error of about 0.001, and the equilibrium predicts a critical rehearsal probability of $p_c = 1/6 \approx 0.167$ at which expected connection strength reaches 0.5.

## Phase 4 - Recurrent Networks

### Model 11 — Interacting Neurons

Moves from single connections to a network of six neurons with binary activity, fixed excitatory and inhibitory weights, and a shared activation threshold.

Experiments remove inhibition, remove external stimulation, and raise the threshold to show how activity patterns depend on the balance between excitation, inhibition, input, and threshold.

### Model 12 — Hebbian Learning in a Neural Network

Adds bounded Hebbian learning to the network from Model 11, written in matrix form as

$$
W_{t+1} = W_t + \eta(\mathbf{x}\mathbf{x}^T)\odot(1-W_t)
$$

with self-connections removed. Four experiments show that the network:

1. Strengthens connections only between coactive neurons, matching the theoretical learning curve $w_t = 1-(1-\eta)^t$.
2. Reconstructs a learned pattern from a single-neuron cue and holds it without further stimulation (associative retrieval).
3. Merges two stored memories into one pattern when they share a neuron (representational crosstalk).
4. Retrieves two nonoverlapping memories independently, with zero intrusions compared with two per test for overlapping memories.

## Phase 5 - Associative Memory

### Model 13 — Classical Hopfield Networks

Introduces bipolar recurrent neural networks using symmetric
Hebbian weights, asynchronous updates, and an energy function.
Demonstrates successful reconstruction of corrupted memories,
nonincreasing network energy during retrieval, and independent
retrieval of two orthogonal memory patterns stored within a
shared weight matrix.

### Model 14 — Retrieval Robustness

Investigates how cue corruption and competing memories
affect associative retrieval in Hopfield networks.

Uses 10,000 Monte Carlo retrieval trials to validate the
theoretical 50% corruption threshold for single-memory
networks and demonstrate reduced retrieval robustness
when multiple memories are stored.

## Tools

- Python
- NumPy
- Matplotlib
- Jupyter Notebook

## Current Direction

The project now spans single-connection models of decay and reinforcement, Monte Carlo analysis, and a small recurrent network that learns and retrieves memories through Hebbian plasticity.

Model 12 leaves several limitations open, which point to natural next steps:

- Adding synaptic decay to the network, so stored connections can be forgotten
- Adding inhibition or synaptic weakening to the learning rule
- Using continuous rather than binary neural activity
- Scaling to larger networks and testing how many memories they can store and retrieve

Longer-term models may combine learning, decay, consolidation, interference, and competitive retrieval into a more complete computational memory system.

## Motivation

Memory is not simply a matter of storing or deleting information. Memories can weaken over time, become strengthened through repetition, interfere with one another, and compete during retrieval.

At the neural level, learning can also be understood as changes in the strength of connections between neurons.

This project explores how these processes can emerge from relatively simple mathematical rules and computational mechanisms, while developing an understanding of the intersection between mathematics, neuroscience, and cognitive science.