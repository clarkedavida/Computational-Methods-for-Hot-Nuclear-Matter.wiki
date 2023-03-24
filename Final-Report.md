# Undergraduate project: Determination of $T_d$ in pure SU(3) LGT

**Authors:** D. A. Clarke, Kai Ebira, Daeton McClure, Coleman Rohde, Ed Wright.

**Institution:** University of Utah

**Abstract:**

## Introduction: general

### What is QCD?

Quantum Chromodynamics (QCD) is the theoretical framework of not only the interaction between quarks by gluons, but also the interaction of gluons with each other. The force carrier in QCD is the gluon, similar to what photons are in quantum electrodynamics. Unlike photons, gluons can stick together to form glueballs, which photons cannot do.

The nucleus of an atom is made up of protons and neutrons. These protons and neutrons are made of different kinds of quarks respectively. The proton is made of two up quarks and one down quark, and the neutron is made of two down quarks and one up quark. Up and down are two different types or “species” of quarks that have different electric charges. These charges are what cause protons and neutrons to have respective charges of 1 and 0. The strong force is the force that not only binds quarks to make protons and neutrons, but also holds protons and neutrons together in the nucleus, and it occurs because of interactions/exchanges of gluons. 

A gluon is the elementary particle that makes the strong force possible as it is what binds quarks together to form hadrons (particles made up of two or more quarks) and keeps nuclei together. Heuristically, one can think of this particle as a spring holding hadrons together. It is like a spring in the following sense: the farther two strongly-interacting particles get from each other, the stronger the interaction becomes and the more energy is required to separate them further. The interaction strength is parameterized by a quantity called the _coupling_; conventionally it is indicated with the letter $g$, with $g\ll1$ indicating _weak coupling_ and $g\gg1$ indicating _strong coupling_.


### What are phase transitions?

### What is the deconfinement transition?


## Introduction: lattice

As mentioned above, we are interested in learning about when nucleons such as protons and neutrons "melt", i.e. we want to answer the question: "At what temperature/energy can we separate quarks"? One of the first important discoveries related to this question was that of _asymptotic freedom_ in 1973, which is the theoretical observation that as one increases the energy, the interaction strength between quarks and gluons weakens [[1]](#1), [[2]](#2). In 1974, Ken Wilson put forward a new framework for understanding QCD, _lattice field theory_, and within that framework, he argued that in a system with infinitely heavy quarks[<sup>a</sup>](#a), one can expect a phase with confined quarks when $g$ is large, and a phase of free quarks when $g$ is small [[3]](#3).

### How is the lattice defined?

### How will we diagnose confinement?

The Polyakov loop is given on the lattice by

$P_{\vec{x}}\equiv\frac{1}{3}{\rm tr}\prod_\tau U_4(\vec{x},\tau),$

i.e. the Polyakov loop at a spatial site $\vec{x}$ is the product over all links starting at $\vec{x}$ pointing in the time direction. Since, as discussed above, the lattice has periodic BCs, this product closes on itself at the boundary, and hence is a loop. Heuristically, the Polyakov loop represents an infinitely heavy quark at the spatial site $\vec{x}$.
For the purpose of probing confinement, it
is convenient to define the spatial average of the Polyakov loop,

$P\equiv\frac{1}{N_s^3}\sum_{\vec{x}}P_{\vec{x}}.$

The Polyakov loop relates to $F_{q\bar{q}}$,
the free energy of an infinitely heavy quark-antiquark pair in
at temperature $T$ by [[4]](#4), [[5]](#5)

  $\exp\left[-\frac{F_{q\bar{q}}(r,T)}{T}\right] =\langle P_{\vec{x}}P^\dagger_{\vec{y}}\rangle,\qquad rT=|\vec{x}-\vec{y}|/N_\tau.$

At low temperatures, the Polyakov loop expectation value
$\langle |P|\rangle$ is zero. One way to see this is as follows:
Note that at large $r$, $P_{\vec{x}}$ and $P_{\vec{y}}$ are more or less
uncorrelated; therefore one finds

  $\langle P_{\vec{x}}P^\dagger_{\vec{y}}\rangle\approx\langle P_{\vec{x}}\rangle\langle P^\dagger_{\vec{y}}\rangle=\langle P\rangle\langle P^\dagger\rangle=\langle P\rangle\langle P\rangle^\dagger=|\langle P\rangle|^2.$

From the equation for the quark-antiquark free energy, we can write[<sup>b</sup>](#b)
something like

  $|\langle P\rangle|^2\sim\exp\left[-\frac{F_{q\bar{q}}(\infty,T)}{T}\right].$ 

Since $F_{q\bar{q}}$ is growing linearly with separation at low temperatures
due to confinement, the RHS of the above equation is zero. 

This argument shows that the $\langle P\rangle$ is the order parameter of the deconfinement transition when the quark masses are infinite. In particular we find

$\langle P\rangle=0$  means confined

$\langle P\rangle>0$ means deconfined


### How will we deal with systematic errors?


## Introduction: statistics of correlated data

### How do I calculate a mean and error bar?

### What is Markov Chain Monte Carlo?

### What is autocorrelation and how do I deal with it?


## Introduction: computer implementation

### How to store space-time on a computer?

Effectively all computers use the binary system for storage of information (a handful of ternary computers have existed historically). In essence, binary numbers can be represented as a 1 or a 0, and different structures created by arrangements of either of those states can represent different information. The transistor is the modern method for storing these states physically and is therefore a fundamental component of modern computing. 

Pointers are a means of connecting software and hardware. I understand them to be a reference made within a computer program to a piece of information stored within a computer's memory. This reference is called an address.


### How to make new configurations?

### How to speed things up?

We can speed up computational implementations by using parallel computing. The essence of this concept is taking a calculation or process on a computer, and running portions of it simultaneously. For example, if we want to add the numbers 1 through 10, we can have one process add 1 through 5, and another add 5 through 10. This reduces our calculation from completing 10 operations to only completing 6. With this example, we can speed it up even further by having more processes occurring at the same time. If we had 5 processing units, we could reduce this calculation to completing 4 operations. 

We can picture this in reality with CPU cores/threads. If we have a CPU with multiple cores, we can have each core do a portion of the work, having them all work in parallel. Otherwise, we can have an array of connected computers, and accomplish the same thing with that. This is how most supercomputers function. 

Of course, how much we can speed things up by, $S$, is limited to how much of the code can be parallelized, $P \in [0,1]$. It can be represented by using Amdahl's Law:

$S=\frac{T_s}{T_p}\leq\frac{1}{1-P}$

where $T_s$ and $T_p$ represent the time required for a task done by a computer running code sequentially and in parallelization respectively. Effectively, $S$ is the ratio of time saved through parallelization.

## Results: computational setup

### What software did we use?

### How many configurations were made?

| $N_\tau$  | $\beta$  |$T$ [MeV] | $N_{\rm conf}$ |
|---        |---       |---       |---             |
| 6         | 5.687    | 198      |                |
|           | 5.778    | 246      |                | 
|           | 6.818    | 268      |                | 
|           | 5.859    | 291      |                | 
|           | 5.89425  | 311      |                | 
|           | 5.921    | 327      |                |
|           | 5.597    | 349      |                | 
|           | 6.150    | 478      |                | 
| 8         | 5.811    | 198      |                | 
|           | 5.923    | 246      |                |
|           | 5.971    | 268      |                | 
|           | 6.019    | 291      |                | 
|           | 6.06239  | 312      |                |
|           | 6.091    | 327      |                |
|           | 6.133    | 349      |                | 
|           | 6.348    | 478      |                | 
| 10        | 5.926    | 198      |                | 
|           | 6.053    | 246      |                | 
|           | 6.106    | 268      |                | 
|           | 6.160    | 291      |                | 
|           | 6.20873  | 313      |                | 
|           | 6.238    | 327      |                | 
|           | 6.283    | 349      |                | 
|           | 6.512    | 478      |                | 
| 12        | 6.031    | 198      |                | 
|           | 6.169    | 246      |                | 
|           | 6.227    | 268      |                | 
|           | 6.284    | 291      |                | 
|           | 6.33514  | 313      |                | 
|           | 6.367    | 327      |                | 
|           | 6.414    | 349      |                | 
|           | 6.652    | 478      |                |  

### How do we know our data are robust?


## Results: deconfinement temperature

## Results: string tension (if time permits)

## Summary

## Acknowledgements

We would like to thank the folks organizing the Science Research Initiative (SRI) for managing that framework, without which this project would not exist. DAC is especially grateful for their support, patience, and encouragement.
DAC would also like to thank Carleton DeTar for letting him know about the SRI opportunity and for being a knowledgeable and empathetic mentor and friend.

The support and resources from the Center for High Performance Computing at the University of Utah are gratefully acknowledged.

## Footnotes

<a id="a">[a]</a>
Infinitely heavy quarks require infinite energy to move; hence they do not move and are therefore sometimes called _static quarks_. One can argue that a theory with static quarks is mathematically equivalent to a theory with no quarks at all, i.e. both theories will predict the same expectation values. This means that, depending on your perspective, you can view a pure $SU(3)$ theory as a theory with gluons and either (i) no quarks or (ii) static quarks.

<a id="b">[b]</a>
You may wonder how we jumped from $|\langle P\rangle|^2$ to $\langle|P|\rangle^2$, since it is generally
speaking not mathematically permissible to move the absolute value inside the
expectation value. It turns out that in the infinite volume limit this is
permissible. The reason is that $\langle({\rm Im} P)^2\rangle$
will approach zero as the spatial volume $N_s^3$ approaches infinity.

## References

<a id="1">[1]</a> 
D. J. Gross and F. Wilczek. "Ultraviolet behavior of non-abelian gauge
theories", Phys. Rev. Lett., 30(26):1343–1346, 1973.

<a id="2">[2]</a> 
H. D. Politzer. "Reliable perturbative results for strong interactions?",
Phys. Rev. Lett., 30(26):1346–1349, 1973.

<a id="3">[3]</a> 
Wilson, K. G., "Confinement of quarks", Phys. Rev. D, 10(8):
2445–2459, 1974.


<a id="4">[4]</a> 
L. D. McLerran and B. Svetitsky. "A Monte Carlo study of SU(2) Yang-
Mills theory at finite temperature", Phys. Lett. B, 98(3):195–198, 1981.

<a id="5">[5]</a> 
L. D. McLerran and B. Svetitsky. "Quark liberation at high temperature:
A Monte Carlo study of SU(2) gauge theory", Phys. Rev. D, 24(2):450–460,
1981.

## Author contributions

DAC led the project and is an author of the SIMULATeQCD code. He also wrote the first paragraph of the "Introduction: lattice" section and the "How will we diagnose deconfinement" section.

KE wrote the "How to speed things up?" subsection. 

EW wrote the "How to store space-time on a computer" subsection.

DM wrote the "what is QCD" subsection.

All authors contributed to planning the Markov chains and generating configurations. 