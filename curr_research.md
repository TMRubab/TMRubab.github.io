---
layout: default
title: Current Research
---

# My Research Projects

## Automata Theory

I am highly interested in automata theory, particularly in understanding how powerful different models of computations are and what makes a particular problem hard. For example, vector addition systems with states (VASS) is a finite automaton where one can add a vector along each transition. The reachability problem asks whether given a source and a target configurations (a pair consisting a state and a vector), one can reach the target starting at the source. After many decades of research, this problem was proven to be Ackermann-complete, which means its runtime complexity is worse than any tower of exponential with a constant height! But if we relax the model to allow multiplying the vectors by a number in (0,1] before the addition, i.e., the so-called continuous VASS, then the reachability problem becomes NP-complete! Researchers have added various operations to VASS (e.g., zero tests, resets, etc.) and asked whether those same problems (reachability, coverability, etc.) are decidable and if so, what their complexities are. A general model that captures these operations is called Affine VASS. Here, one can multiply by a matrix before adding a vector along each transition. The problem of reachability and coverability can also be generalized to any semilinear set, where the acceptance condition of the automata is being a member of that semilinear set. To me, it is very interesting to understand which model and which problems are decidable and which are harder than which. These problems are not without their practical implication either. VASS naturally captures the idea of concurrency in programming and therefore, the theory built here can have significant applications in model checking.

### The complexity of Coverability in Affine VASS and Affine Continuous VASS
<a href = "https://users.mccme.ru/raskin/">Michael Raskin</a>, <a href = "https://arbalan96.github.io/">Dr. A. R. Balasubramanian</a>, and I have developed a complete classification of the coverability problem in Affine VASS and Affine Continuous VASS. The work is currently under review. It makes a connection between the existence of a matching (equivalently, satisfying Hall's condition) in the graph generated from the matrices in the Affine VASS and decidability of coverability, which is a completely novel idea.

### The complexity of Reachability and Coverability in Rational Affine VASS, Affine Continuous VASS, and Affine Parikh VASS

## Control Theory

### Kernel-Based Learning for Almost Sure Reachability Certificates

### Data-driven Synthesis of Verified Controller
