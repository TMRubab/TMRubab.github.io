---
layout: default
title: Current Research
---

# My Research Projects

## Automata Theory

<p>
  I am interested in automata theory, particularly in how the features of a model of computation shape what it can express and how hard it is to answer questions about its behavior. One of my favorite examples is a <em>vector addition system with states</em> (VASS), a finite automaton equipped with nonnegative integer counters. Each transition adds a fixed integer vector to the counters and can be taken only if all counters remain nonnegative. A configuration consists of a state and a counter vector. Given a source and a target configuration, the <em>reachability problem</em> asks whether some sequence of transitions leads from the source to the target.
</p>

<p>
  After decades of research, VASS reachability was shown to be
<em>ACKERMANN-complete</em>.
<a href="https://arxiv.org/abs/1903.08575">Leroux and Schmitz (2019)</a>
proved the upper bound, and
<a href="https://arxiv.org/abs/2104.13866">Czerwiński and Orlikowski (2021)</a>
and <a href="https://arxiv.org/abs/2104.12695">Leroux (2021)</a>
independently proved the matching lower bound. In other words, its worst-case running time grows faster than any fixed-height tower of exponentials in the input size. Yet a small change to the model, a continuous VASS, makes the same problem <em>NP-complete</em>. In a <em>continuous VASS</em>, each time a transition is taken, its update vector can be scaled by a factor in (0, 1] before it is added to the counters.
</p>

<p>
  I am especially interested in where the boundary of decidability lies and how the complexity changes on the decidable side. What happens, for instance, when we allow a transition to test whether a counter is zero or to reset it to zero? <em>Affine VASS</em> provide a general framework for studying such extensions. Each transition multiplies the current counter vector by a matrix and then adds an update vector. We can also vary the target by asking whether the system can reach a designated state with its counter vector in a given <em>semilinear set</em>. A singleton set gives ordinary reachability. The set of all vectors at least as large as a given target in every coordinate gives <em>coverability</em>.
</p>

<p>My current projects explore how the choice of counter updates affects the complexity of coverability.</p>

<h3>The complexity of coverability in affine VASS and affine continuous VASS</h3>

<p>
  Together with <a href="https://users.mccme.ru/raskin/">Michael Raskin</a> and
  <a href="https://arbalan96.github.io/">A. R. Balasubramanian</a>, I developed
  a complete classification of coverability in affine VASS and affine continuous
  VASS. For each class of update matrices, we determine whether coverability is
  decidable and, when it is, give its computational complexity. One aspect I find
  particularly interesting is the role of graph matching: Hall’s marriage theorem,
  a result about matchings in bipartite graphs, helps us identify where the
  boundary of decidability lies for Affine Continuous VASS. And for Affine VASS, it draws a boundary between <em>ACKERMANN-completeness</em> and <em>EXPSPACE-completeness</em>. Our paper is currently under review.
</p>

<h3>Rational matrices and Parikh automata</h3>

<p>
  I am now exploring two extensions of this work. The first asks how the
  classification changes when we allow rational entries in the update matrices.
  The second asks how the classification carries over to Parikh automata, where
  the vector added along each transition has only nonnegative entries.
</p>

## Control Theory

<p>
 I also study data-driven verification and control synthesis for stochastic
  systems. In verification, the goal is to use observed transitions to establish
  that the system satisfies a given property. In control synthesis, the goal is
  to design a controller that ensures the property holds. I have used the theory of conditional mean embedding to handle data-driven analysis.
</p>

<h3>Kernel-Based Learning for Almost Sure Reachability Certificates</h3>

<p>
  Together with <a href="https://people.mpi-sws.org/~rupak/">Rupak Majumdar</a>
  and <a href="https://hycodev.com/ssoudjani">Sadegh Soudjani</a>, I developed
  a data-driven algorithm for learning certificates of <em>almost sure
  reachability</em>. Such a certificate establishes that a stochastic system
  eventually reaches a specified target set with probability one. Our paper
  was accepted at IFAC 2026.
</p>

<h3>Data-Driven Synthesis of Verified Controllers</h3>

<p>
  <a href="https://hycodev.com/ssoudjani">Sadegh Soudjani</a> and I are now
  extending this approach to controller synthesis. Our goal is to learn a
  controller from data and certify that, under its chosen actions, the system
  reaches the target set with probability one. We are also studying how to
  synthesize controllers with safety guarantees that specify which states
  the system must avoid.
</p>
