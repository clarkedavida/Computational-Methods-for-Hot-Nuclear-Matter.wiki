# Undergraduate project: Determination of $T_d$ in pure SU(3) LGT

**Authors:** D. A. Clarke, Kai Ebira, Daeton McClure, Coleman Rohde, Ed Wright.

**Institution:** University of Utah

**Abstract:**

## Introduction: general

### What is QCD?

Quantum Chromodynamics (QCD) is the theoretical framework of not only the interaction between quarks by gluons, but also the interaction of gluons with each other. The force carrier in QCD is the gluon, similar to what photons are in quantum electrodynamics. Unlike photons, gluons can stick together to form glueballs, which photons cannot do.

The nucleus of an atom is made up of protons and neutrons. These protons and neutrons are made of different kinds of quarks respectively. The proton is made of two up quarks and one down quark, and the neutron is made of two down quarks and one up quark. Up and down are two different types or “species” of quarks that have different electric charges. These charges are what cause protons and neutrons to have respective charges of 1 and 0. The strong force is the force that not only binds quarks to make protons and neutrons, but also holds protons and neutrons together in the nucleus, and it occurs because of interactions/exchanges of gluons. 

A gluon is the elementary particle that makes the strong force possible as it is what binds quarks together to form hadrons (particles made up of two or more quarks) and keeps nuclei together. Heuristically, one can think of this particle as a spring holding hadrons together. It is like a spring in the following sense: the farther two strongly-interacting particles get from each other, the stronger the interaction becomes and the more energy is required to separate them further.


### What are phase transitions?

### What is the deconfinement transition?


## Introduction: lattice

### How is the lattice defined?

### How will we diagnose confinement?

As mentioned above, we are interested in learning about when nucleons such as protons and neutrons "melt", i.e. we want to answer the question: "At what temperature can we separate quarks"?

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

We can speed up computational implementations by using parallel computing. The essence of this concept is taking a calculation or process on a computer, and running portions of it simultaneously. For example, if we want to add the numbers 1 through 10, we can have one process add 1 through 5, and another add 5 through 10. This reduces our calculation from adding 10 individual numbers to adding 5+1=6 numbers. With this example, we can speed it up even further by having more processes occurring at the same time. If we had 5 processing units, we could reduce this calculation to adding 2+3=5 numbers. 

We can picture this in reality with CPU cores/threads. If we have a CPU with multiple cores, we can have each core do a portion of the work, having them all work in parallel. Otherwise, we can have an array of connected computers, and accomplish the same thing with that. This is how some supercomputers function. 

## Results: computational setup

### What did we use to generate configurations?

### How many configurations were made?

### What did we use to analyze data?


## Results: deconfinement temperature

## Results: string tension (if time permits)

## Summary

## Acknowledgements

We would like to thank the folks organizing the Science Research Initiative (SRI) for managing that framework, without which this project would not exist. DAC is especially grateful for their support, patience, and encouragement.
DAC would also like to thank Carleton DeTar for letting him know about the SRI opportunity and for being a knowledgeable and empathetic mentor and friend.

The support and resources from the Center for High Performance Computing at the University of Utah are gratefully acknowledged.

## References

<a id="1">[1]</a> 
D. J. Gross and F. Wilczek. Ultraviolet behavior of non-abelian gauge
theories. Phys. Rev. Lett., 30(26):1343–1346, 1973.

<a id="2">[2]</a> 
H. D. Politzer. Reliable perturbative results for strong interactions?
Phys. Rev. Lett., 30(26):1346–1349, 1973.

<a id="3">[3]</a> 
Wilson, K. G., Confinement of quarks, Phys. Rev. D, 10(8):
2445–2459, 1974.

## Author contributions

DAC led the project and is an author of the SIMULATeQCD code.
All authors contributed to planning the Markov chains and generating configurations. KE wrote the "How to speed things up?" subsection. DM wrote the "what is QCD" subsection.