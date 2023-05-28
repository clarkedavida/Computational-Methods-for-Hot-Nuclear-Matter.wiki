# Undergraduate project: Determination of $T_d$ in pure SU(3) LGT

**Authors:** [D. A. Clarke](https://github.com/clarkedavida), [Kai Ebira](https://github.com/kaiebira), [Daeton McClure](https://github.com/DaetonM), [Coleman Rohde](https://github.com/rohdog2003), [Ed Wright](https://github.com/edWright177).

**Institution:** University of Utah

**Abstract:** Bound states of quarks, the hadrons, are held together by the strong interaction at ordinary temperatures and densities. At extremely high temperatures and/or chemical densities, for instance at the center of neutron stars and in the early universe, hadrons will dissociate into their constituents, quarks and gluons, passing into a quark-gluon plasma (QGP) phase. In this project, a group of first-year undergraduates led by a postdoc work at zero chemical potential and estimate the temperature at which this dissociation occurs. To simplify the calculation and save computing time, we work in the limit of infinitely heavy quarks, which is called pure SU(3). In this limit, this dissociation phenomenon is known as deconfinement, and the deconfinement temperature is denoted $T_d$. Ultimately we find $T_d=319.61(74)$ [MeV], which is about 2% higher than the known literature value. The discrepancy may be due to poor control over the continuum extrapolation or finite volume effects.

## Introduction: general

### What is QCD?

Quantum Chromodynamics (QCD) is the theoretical framework of not only the interaction between quarks by gluons, but also the interaction of gluons with each other. The force carrier in QCD is the gluon, similar to what photons are in quantum electrodynamics. Unlike photons, gluons can stick together to form glueballs, which photons cannot do.

The nucleus of an atom is made up of protons and neutrons. These protons and neutrons are made of different kinds of quarks respectively. The proton is made of two up quarks and one down quark, and the neutron is made of two down quarks and one up quark. Up and down are two different types or “species” of quarks that have different electric charges. These charges are what cause protons and neutrons to have respective charges of 1 and 0. The strong force is the force that not only binds quarks to make protons and neutrons, but also holds protons and neutrons together in the nucleus, and it occurs because of interactions/exchanges of gluons. 

A gluon is the elementary particle that makes the strong force possible as it is what binds quarks together to form _hadrons_ (particles made up of two or more quarks) and keeps nucleons together. Heuristically, one can think of this particle as a spring holding hadrons and their constituents together. It is like a spring in the following sense: the farther two strongly-interacting particles get from each other, the stronger the interaction becomes and the more energy is required to separate them further. The interaction strength is parameterized by a quantity called the _coupling_; conventionally it is indicated with the letter $g$, with $g\ll1$ indicating _weak coupling_ or small interaction strength and $g\gg1$ indicating _strong coupling_ or large strength.


### What are phase transitions?

The simplest examples of phase transitions that everyone is familiar with are the melting of ice, and the boiling of water. In each case the phase transition takes one phase of water to another (solid to liquid and liquid to gas respectively). But there also exist less familiar phases and phase transitions such as supercritical fluids and sublimation (solid to gas).
Phase transitions also occur in more exotic, less physically fundamental contexts such as protein folding, lipid organization (membrane formation), fish schooling, and bacterial colony growth [[1]](#1).
Roughly speaking, a _phase_ or _state_ of matter refers to how constituents of that matter organize themselves; within a phase,
the matter tends to have uniform physical properties. One can bring about a change of phase by adjusting some _control parameter_, such
as temperature or volume.

Symmetry and order are paramount to the study of phase transitions. There is an almost intuitive understanding that a solid is more "ordered" than a liquid. This order is quantitatively described through the _order parameter_ ($\Psi$). Generally an order parameter is zero for the disordered phase and non-zero for the ordered phase.

Besides indicating phases, order parameters can be used to classify phase transitions. _First-order transitions_ have a discontinuity in the order parameter varied over a control parameter (e.g. temperature) at the point of phase transition and are associated with a latent heat. By contrast, _second-order transitions_ are continuous in the order parameter at the point of phase transition and are not associated with a latent heat. The most familiar example of a first-order transition is the melting of ice into water. As ice is heated at atmospheric pressure its temperature increases until it reaches $0\textdegree$ C. Although more heat is added to the system the temperature does not increase further until a fixed amount of energy (per unit mass) has been added and the ice transitions into water; this is the _latent heat_. Furthermore there is a discontinuity in the density at the critical point. 

In this report, we will study the QCD phase transition when the quark masses are infinite, a simplification sometimes called _pure SU(3)_. 
The transition from a hadron gas to a quark-gluon plasma in pure SU(3), which we discuss in the next section, is also a first-order phase transition [[2]](#2).

### What is SU(3)?

SU(3) is an important group for understanding strong interactions. A _group_ $G$ is defined by the elements of a set, equipped with an operation that satisfies some properties. For $G$ to be a group, it needs to be closed under the operation, there needs to exist an identity, and there needs to exist an inverse. Some examples of groups are multiplication over all real numbers (excluding zero) and addition over all integers. 

SU(3) can be represented as a bunch of matrices, and its group operation can be represented as matrix multiplication.
The "S" in SU(3) means "special", which is a shorthand way to say the determinant of each element is 1. The "U" stands for "unitary", which means that the transpose, complex conjugate matrix of a group element $U$ is its inverse, i.e. multiplying the conjugate transpose matrix by the original matrix should give you the identity matrix. We write this as $U^\dagger=U^{-1}$. The 3 in SU(3) stands for the number of "colors" in the group. This value can be increased or decreased, but 3 is the value needed for real-world strong interactions. 

Color charge is another kind of charge besides electric charge. Not all particles have color charge, but quarks and gluons do. A color can cancel with its anticolor. When you have 3 colors, which we call "red", "green", and "blue", they add together to make "white", which means they have zero color charge. Composite
particles made of quarks and gluons should have zero total color charge.
One way to see that the color group must be SU(3) and not e.g. SU(2), is as follows: With SU(2) you will end up with a nonzero value for the total color charge in things like protons and neutrons.

All of this matters because every particle is completely indistinguishable from another of its kind (with the same spin). This applies to gluons in the same way, so every gluon with the same color charge and spin are identical. This is because they are all manifestations of an everpresent _gluon field_, which exists at all points in space and time. At each point in space and time, there is an SU(3) matrix representing this field, which is why SU(3) is so important for our simulations.

### What is the deconfinement transition?

Confinement is essentially the principle that, at typical pressures and temperatures, quarks exist in pairs with anti-quarks, or as discussed above in color-neutral triplets, held together by gluons. This is called a _bound state_. In the confined phase, assuming the quark masses are infinite, the potential energy of a quark-antiquark pair interacting via the strong force is given by

$V_{\bar{q}q}(r)=A-\frac{B}{r}+\sigma r$,

where $r$ is the separation between the quark and antiquark, $A$ and $B>0$ are constants, and $\sigma>0$ is called the _string tension_. From this potential, we see that when $r$ is large, the potential grows linearly, hence the quarks cannot escape each other.

The deconfinement transition is a change of phase, wherein quarks and gluons can escape these bound states, creating a plasma of freely moving quarks and gluons. This is the _quark-gluon plasma_ (QGP). Physicists believe that the universe was dominated by QGP a fraction of a second after the big bang. The temperature at which quarks and gluons escape these bound states is called the _deconfinement temperature_, which we denote $T_d$.

## Introduction: lattice

As mentioned above, we are interested in learning about when nucleons such as protons and neutrons "melt", i.e. we want to answer the question: "At what temperature/energy can we separate quarks"? One of the first important discoveries related to this question was that of _asymptotic freedom_ in 1973, which is the theoretical observation that as one increases the energy, the interaction strength between quarks and gluons weakens [[3]](#3), [[4]](#4). In 1974, Ken Wilson put forward a new framework for understanding QCD, _lattice field theory_, and within that framework, he argued that in a system with infinitely heavy quarks[<sup>a</sup>](#a), one can expect a phase with confined quarks when $g$ is large, and a phase of free quarks when $g$ is small [[5]](#5).

### How is the lattice defined?

The lattice is a discretized version of a chunk of space-time, which is one way to allow QCD computations to be done. Like space-time, the lattice is made up of four dimensions: three are spatial and one is time. Inside the lattice, there is a finite number of points in a grid pattern separated by a finite spacing $a$. Measurements made on the lattice become more accurate as the box gets larger and $a$ gets smaller. A heuristic way to see this for pure SU(3) is as follows: the wavelength of a particle cannot be smaller than $a$ and cannot be larger than the size of the lattice. 

A property unique to gluons is their ability to stick together and form particles called "glueballs". These glueballs sometimes interact with measurable quantities and can therefore affect data measured on the lattice. Higher mass/energy glueballs associated with a wavelength smaller than the lattice spacing cannot exist on the lattice and are therefore missed by it. This is also true for low mass/energy glueballs, which have wavelengths larger than the entire lattice and cannot be measured. The fact that some glueballs cannot be accommodated by the lattice but still affect observables in the continuum limit introduces systematic error that we have to account for in our calculations. The limit $a\to0$ while keeping the size of the chunk fixed is called the _continuum limit_, which eliminates the first kind of systematic error and brings our measurements closer to reality.

Lattices have periodic boundary conditions, meaning that if you get to the edge of the lattice, you loop back around to the beginning of the direction you came from. This is described by the equation

$x+aN_\mu\hat{\mu}＝x,$

where $\hat{\mu}$ is the unit vector and $\mu$ is the direction. $N_\mu$ is the number of sites in the $\mu$ direction. Limiting space-time into a box and making it discrete changes math in multiple ways, including turning all integrals into sums and derivatives into finite differences. One recovers the definitions of derivatives and integrals by taking the limit as $a\to0$.

Links are what connect points on the lattice. Two neighboring sites $x$ and $x+a\hat{\mu}$ are connected
by the link $U_\mu(x)\in$ SU(3). Any path $\mathcal{C}$ on the lattice can be associated with the product of 
all the links along that path. If this is a closed path, i.e. if it's a path that ends where it began,
then by taking the trace of this product, you get what's called a _Wilson loop_. 
All observables are determined using Wilson loops. The simplest Wilson loop is called a _plaquette_, which is an
oriented square of side length $a$.

One can interpret our box as either a 4-$d$ space-time box at zero temperature, or a 3-$d$ box with temperature

$T = 1/aN_\tau.$

We will use this latter interpretation for this project.



### How will we diagnose confinement?

The Polyakov loop is given on the lattice by

$P_{\vec{x}}\equiv\frac{1}{3}{\rm tr}\displaystyle\prod_{t=0}^{N_\tau-1} U_4(\vec{x},t),$

i.e. the Polyakov loop at a spatial site $\vec{x}$ is the product over all links starting at $\vec{x}$ pointing in the time direction. Since, as discussed above, the lattice has periodic BCs, this product closes on itself at the boundary, and hence is a loop. Heuristically, the Polyakov loop represents an infinitely heavy quark at the spatial site $\vec{x}$.
For the purpose of probing confinement, it
is convenient to define the spatial average of the Polyakov loop,

$P\equiv\frac{1}{N_s^3}\displaystyle\sum_{\vec{x}}P_{\vec{x}}.$

The summation is understood to run over all $N_s^3$ spatial sites in the spatial volume.
The Polyakov loop relates to $F_{q\bar{q}}$,
the free energy of an infinitely heavy quark-antiquark pair in
at temperature $T$ by [[6]](#6), [[7]](#7)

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
Another way of looking at this is that it takes an infinite amount of free energy to add an isolated quark to the 
system when the expectation of the Polyakov loop vanishes, and therefore color is confined.
This argument shows that $\langle P\rangle$ is the order parameter of the deconfinement transition when the quark masses are infinite. In particular we find

$\langle P\rangle=0$  means confined

$\langle P\rangle>0$ means deconfined



## Introduction: statistics of correlated data

### How do I calculate a mean and error bar?

Consider $n$ measurements of the measurable quantity $x$. From this size $n$ sample, we would like to estimate the true value of $x$, which we will denote $\hat{x}$. The mean $\bar{x}$ is an _estimator_ for this true value $\hat{x}$, and it can be interpreted as the average of the sample. Essentially, estimators estimate their respective true values. We can estimate the mean of our sample using

$\bar{x}=\frac{1}{n}\displaystyle\sum_{i=1}^{n} x_i$,

where $x_i$ is the $i^{th}$ measurement of $x$.

Now that we have the mean, we can compute the standard deviation. The standard deviation, often denoted as $\hat\sigma$, is a measure of variability, or a measure of how spread out the data is. A higher standard deviation represents a higher spread of data. An unbiased estimator for the standard deviation is:

$\bar{\sigma} = \sqrt{\frac{1}{n-1}\displaystyle\sum_{i=1} ^{n} (x_i - \bar{x})^2}.$

Finally, we can estimate the error $SE$ by using the following:

$SE = \frac{\bar{\sigma}}{\sqrt{n}}.$

The standard error estimates the error in the mean $\bar{x}$. As long as the measurements $x_i$ are drawn from a distribution with finite variance, i.e. as long as $\hat\sigma<\infty$, then for sufficiently many measurements, we are guaranteed by the Central Limit Theorem that $\hat{x}\in[\bar{x}-SE,\bar{x}+SE]$ about 68% of the time.
Another way of stating the Central Limit Theorem is that $\bar{x}$ is drawn from a normal distribution with mean $\hat{x}$ and standard deviation $\frac{\hat{\sigma}}{\sqrt{n}}$.


### What is Markov Chain Monte Carlo?

Let's say we have picked an SU(3) matrix for every site and direction in our space-time box. We call such a choice a
_configuration_. A configuration represents one of the possible physical manifestations of the gluon field in that space-time box.
Once we have a configuration $C_i$, we can measure some observable $X_i$ on that configuration. Hence to do the statistics
of the above section, we need a collection of configurations.

The goal of Monte Carlo simulation in physics is generally to randomly generate new configurations, which we will sometimes refer to
as states in this section. The Markov chain is just a tool used to recreate the relevant probability distribution since computing the expectation value using the probability distribution itself may be computationally costly. The configurations are generated by following a Markov chain that goes to some equilibrium distribution. Thus, a _Markov chain Monte Carlo_ (MCMC) algorithm is a process which will move from some arbitrary state to an equilibrium position governed by the probability distribution one is trying to study. 

A Markov chain fulfills the _Markov property_ for all times $n$

$P(C_{n+1}=j|C_n=i_n,...,C_0=i_0)=P(C_{n+1}=j,C_n=i_n),$

i.e. the probability[<sup>c</sup>](#c) to go from one state to the next is independent of previous states. 
If the transition probabilities are independent of time
 
$P(C_{n+1}=j,C_n=i_n)=P(j|i)$

then the Markov chain is a _homogeneous_ Markov chain (HMC). For a HMC with a countable _state space_ $E$, which is the set of all states a random variable $X_{n}$ in a Markov chain can be in, one can construct a transition matrix (aka a stochastic matrix) $P:p_{ji}=P(j|i)$ that encodes the transition probabilities from one state $i$ to the next $j$. Because the probability one state goes to any other state (including itself) is 1, the sum of the columns of the transition matrix must equal 1. The Markov chain itself is the series of configurations evolving through time 

$C_0 \to C_1 \to ... \to C_{n-1} \to C_n$.

The probability that a Markov chain is in a given state $i$ after a long time is given by the $i^{th}$ entry of the eigenvector $\vec{v}$ satisfying

$P\vec{v}=\vec{v}.$

In other words, $\vec{v}$ is the vector representing a probability distribution that is not changed by the transition matrix $P$.
It is a fixed point of the Markov chain. This eigenvector is called the _stationary distribution_ of the Markov chain, and it is guaranteed to exist if the chain is _ergodic_, i.e. if it is possible to reach any state $j$ from any state $i$.

### How does Markov chain Monte Carlo apply to lattice calculations?

A special property of quantum physics is that _no measurements can be predicted_. This manifests in pure SU(3) theory
in the following way: Before making a measurement, it is not possible to say exactly what the gluon field will be inside 
the space-time box, and consequently, it is not possible to say what e.g. the total gluon kinetic energy $S$ will be.
What one does know is the _probability_ of finding a particular space-time configuration. This allows one to predict the 
_expected value_ of the energy $\langle S\rangle$ via

$\langle S\rangle = \int dP(C) S(C),$

i.e. we add up all the possible energies $S(C)$ weighted by the probability $dP(C)$ that one finds the configuration $C$.

It turns out that the above integral is too hard to do by hand and also too hard to do numerically in a direct fashion.
Instead, we estimate $\langle S\rangle$ as follows:
We randomly produce a large number of SU(3) configurations. The configurations should be drawn according to the probability
distribution $dP$. Then

$\langle S\rangle \approx \bar{S} = \frac{1}{n} \displaystyle\sum_{i=1}^{n} S_i.$

This is why MCMC is important: It gives us a way to make a collection of SU(3) configurations that were drawn according to $dP$.


### How do we make a new SU(3) configuration?


A Markov chain allows one to start from some arbitrary configuration (commonly employed is a cold start where $U_{\mu}(\vec{x},t)={\mathbf 1}$ at every site and in every direction and get to an equilibrium configuration where the probability to hop into the configuration is equal to the probability to hop out of the configuration. The transition probability can be decomposed into a _selection_ probability and an _acceptance_ probability $P=T_{0}T_{A}$. Once we select a candidate $K$, the acceptance probability is

$T_{A}(K|C)=\min\biggr(1,e^{-\Delta S}\biggr)$

where $\Delta S\equiv S(K)-S(C)$. Given a configuration $C_i$, a standard strategy to generate a new configuration $C_{i+1}$ 
is the _Metropolis_ algorithm, which when applied to SU(3), goes something like

1. Pick a site $(\vec{x},t)$ and direction $\mu$ to update $U_{\mu}(\vec{x},t)$
2. Symmetrically select a candidate $V_{\mu}(\vec{x},t)=XU_{\mu}(\vec{x},t)$ where $X$ is close to ${\mathbf 1}$
3. Compute $\Delta S$ associated with $U_{\mu}(\vec{x},t) \to V_{\mu}(\vec{x},t))$
4. Randomly generate a number $\xi\in[0,1)$ with a uniform distribution
5. If the randomly generated number is less than the Boltzmann factor associated with the change of link variable $\xi < e^{-\Delta S(C)}$ then accept the candidate. Else keep the link variable in its current state.
6. Repeat for all sites and directions.

It turns out that $S$ is related to the sum of plaquettes. Furthermore, the change of one link variable will only affect the plaquettes it helps to form. Hence the change in action can be computed _locally_, i.e. in the vicinity of the to-be-updated link, using the local contribution

$S(C)^{\rm loc} = \frac{\beta}{3}{\rm Re~tr}(6{\mathbf 1}-U_\mu(\vec{x},t)A)$ 

where $A$ is the sum of staples, which are the remnants of the plaquettes after factoring out a single link variable. In order to symmetrically select a candidate $V_{\mu}(\vec{x},t) = XU_{\mu}(\vec{x},t)$, $X$ should be randomly selected from a list of many matrices close to ${\mathbf 1}$ that also contains their inverses $\{X_1,X_2,...,X_{1}^{\dagger},X_{2}^{\dagger},...\}$.

A more efficient ergodic algorithm for pure SU(3) is the _heat bath_ (HB) algorithm. It combines steps 2 through 5 of the Metropolis algorithm. Thus instead of selecting a matrix as a candidate according to some symmetric selection probability $T_0$ and accepting it according to an acceptance probability $T_A=\min(1,e^{-\Delta S(C)})$ where the full transition probability is the product of the two probabilities $T=T_0T_A$, an SU(3) matrix $X$ is computed such that it will always be accepted.

Also employed is the _over-relaxation_ (OR) algorithm where a new link variable is selected such that the action remains constant. Since this selection of link variables forces them to remain in a subset of the state space where the corresponding actions are equal, a Markov chain produced by OR only is not ergodic and will not produce the desired equilibrium position. OR is instead used to reduce the number of configurations that have to be generated before they are significantly uncorrelated and is combined with the HB algorithm to keep ergodicity.

### What is autocorrelation?

Once the Markov chain Monte Carlo process is at an equilibrium position after a long time, the current configuration $U_1$ only gives one instance of an observable random variable $O_1$. In order to estimate the expectation value, more instances of the random variable must be generated, and this is done through advancement of the Markov chain. However, if the the Markov chain is only advanced by one step, then only one link variable has changed, and the next instance of an observable random variable $O_2$ is highly correlated with the previous instance. Given that two random variables ($X$ and $Y$) are _uncorrelated_ if 

$\langle XY\rangle -\langle X\rangle\langle Y\rangle=0,$ 

correlation can quantified with the normalized _autocorrelation function_

$\Gamma_O(t)=\frac{\langle O_iO_{i+t}\rangle-\langle O_i\rangle\langle O_{i+t}\rangle}{\langle O_i^2\rangle-\langle O_i\rangle^2},$

where $t$ is the separation time between instances of observable random variables. An estimator for the normalized 
autocorrelation function is 

$\Gamma_O(t)=\frac{1}{(N-t)\sigma_O^2}\displaystyle\sum_{i=1}^{N-t}(O_i-\bar{O})(O_{i+t}-\bar{O})$.

The _integrated autocorrelation time_ for the observable $O$ is

$\tau_{O,{\rm int}}=\frac{1}{2}+\displaystyle\sum_{t=1}^{N}\Gamma_O(t)$

The standard error for the correlated case is given by $\sigma_{\hat{O}}=\sigma_O\sqrt{\frac{2\tau_{O,{\rm int}}}{N}}$. 
For the uncorrelated case $\tau_{O,{\rm int}}=\frac{1}{2}$ as the normalized correlation function vanishes, and the 
uncorrelated standard error is recovered.

## Introduction: computer implementation

### How to store space-time on a computer?

Effectively all computers use the binary system for storage of information (a handful of ternary computers have existed historically). In essence, binary numbers can be represented as a 1 or a 0, and different structures created by arrangements of either of those states can represent different information. The transistor is the modern method for storing these states physically and is therefore a fundamental component of modern computing. 


_Pointers_ are a means of connecting software and hardware. Pointers store a reference to a piece of information located within a computer's memory. This reference is called an _address_.


An array is a data type, stored on a computer, that is usually a representation of a vector or matrix, where each element is of some other data types. These elements are stored at different indices (which are pointers), or positions, in the array, which can be referenced to access those elements in memory. 


As an example, lists serve the purpose of arrays in Python. A one-dimensional list `values` might be declared in the following way:

`values = [14, 7, 9]`

The index of a value corresponds to its position in the array, where 0 is the first value. Therefore, 

`values[0]`

represents the value at the zeroth index (first position), or 14. The index of a value in a 4-Dimensional array of dimensions x, y, x, and t can  be represented as 

${\rm index} = x + N_s * y + N_s^{2} * z + N_s^{3} * t$

where $N_s$ is the number of values in a spatial direction and its largest value is raised to the (number of dimensions) - 1 power. 


Arrays can be of one or more dimension, where an index consists of multiple values corresponding to its position with respect to any dimension. There is no hard limit (at least in theory) to how many dimensions an array might have, but adding more dimensions to an array will substantially increase its size in memory and will significantly slow any operations done to it.
Python supports multi-dimensional lists. A two-dimensional list `values2D` is declared as such:

`values2D = [[14, 7, 9], [56, 18, 4]]`

To access a value from this array, both its position in the first and second dimension must be referenced. For example,

`values2D[1][2]`

returns 4.
In general, when using Python, the `numpy` library is essential when working with lists, as it significantly speeds up operations on arrays.

An $(n+1)^{th}$-dimensional array can store matrices _n_-dimensional matrices as individual data points. For the purposes of this project, we used an array where individual elements are SU(3) matrices, which are 2-D 3x3 structures. Therefore, we can organize these SU(3) matrices into a 3-dimensional array of matrices.

Space-time coordinates can be represented as a value in a four-dimensional array; three dimensions are dedicated to space and one to time.

### How to speed things up?

We can speed up computational implementations by using parallel computing. The essence of this concept is taking a calculation or process on a computer, and running portions of it simultaneously. For example, if we want to add the numbers 1 through 10, we can have one process add 1 through 5, and another add 6 through 10. This reduces our calculation from completing 10 operations per process to 5, plus a final operation to add the partial sums. With this example, we can in principle speed it up even further by having more processes occurring at the same time.

We can picture this in reality with CPU cores/threads. If we have a CPU with multiple cores, we can have each core do a portion of the work, having them all work in parallel. Otherwise, we can have an array of connected computers, and accomplish the same thing with that. This is how most supercomputers function. 

In our SU(3) calculations, we will be using a cluster of GPUs to speed up our code. GPUs (Graphics Processing Unit) are used in many cases over traditional CPUS, as GPUs are inherently built for computing workloads in a parallel fashion within their processing cores. What makes GPUs particularly fast is the number of cores they have. While a typical CPU may have $\mathcal{O}(10)$ cores, a typical GPU will have $\mathcal{O}(1000)$. Therefore, having workloads done by GPUs can be many orders of magnitude faster. In our case, we will be using Nvidia 2080ti GPUs, which utilize the CUDA (Compute Unified Device Architecture) architecture within their processing cores.

Of course, how much we can speed things up by, $S$, is limited to what fraction of the code benefits from parallelization, $P \in [0,1]$. It can be represented by using Amdahl's Law:

$S=\frac{T_s}{T_p}\leq\frac{1}{1-P}$

where $T_s$ and $T_p$ represent the time required for a task done by a computer running code sequentially and in parallelization respectively. Effectively, $S$ is the ratio of time saved through parallelization.

## Results: computational setup

### What software did we use?

To generate configurations and measure Polyakov loops, we used [SIMULATeQCD](https://github.com/LatticeQCD/SIMULATeQCD).
Each student computed averages and unbiased error bars using self-written Python scripts.
Spline interpolations and bootstrapping were done using the [AnalysisToolbox](https://github.com/LatticeQCD/AnalysisToolbox).
In particular, we implemented there an option for natural spline fitting for this project.

### How many configurations were made?

The following table gives all configurations used in our study. Each author took charge of one $N_\tau$ value and tried
to generate 1000 configurations on University of Utah's Center for High Performance Computing. The $N_\tau=14$ data hit
a one day time limit. Results for this $N_\tau$ were found to be statistically robust enough not to require further generation.
For each $N_\tau$ and $T$ combination far away $T_d$, we computed $\tau_{\rm int}$ for $|P|$ and find it to be statistically
compatible with $1/2$. Results for $N_\tau=14$ and near $T_d$ were found to have $\tau_{\rm int}\approx 3/2$. Hence we treat
our data as effectively independent, with the understanding that this data point has a slightly incorrect error bar.
Temperatures are obtained from $\beta=6/g^2$ and $N_\tau$ by using the Sommer scale $r_0$ to set the scale [[8]](#8)[[9]](#9).

| $N_\tau$  | $\beta$  |$T$ [MeV] | $N_{\rm conf}$ |
|---        |---       |---       |---             |
| 6         | 5.687    | 198      | 1000           |
|           | 5.778    | 246      | 1000           |
|           | 6.818    | 268      | 1000           |
|           | 5.859    | 291      | 1000           |
|           | 5.89425  | 311      | 1000           |
|           | 5.921    | 327      | 1000           |
|           | 5.960    | 349      | 1000           |
|           | 6.150    | 478      | 1000           |
| 8         | 5.811    | 198      | 1000           |
|           | 5.923    | 246      | 1000           |
|           | 5.971    | 268      | 1000           |
|           | 6.019    | 291      | 1000           |
|           | 6.06239  | 312      | 1000           |
|           | 6.091    | 327      | 1000           |
|           | 6.133    | 349      | 1000           |
|           | 6.348    | 478      | 1000           |
| 10        | 5.926    | 198      | 1000           |
|           | 6.053    | 246      | 1000           |
|           | 6.106    | 268      | 1000           |
|           | 6.160    | 291      | 1000           |
|           | 6.20873  | 313      | 1000           |
|           | 6.238    | 327      | 1000           |
|           | 6.283    | 349      | 1000           |
|           | 6.512    | 478      | 1000           |
| 12        | 6.031    | 198      | 1000           |
|           | 6.169    | 246      | 1000           |
|           | 6.227    | 268      | 1000           |
|           | 6.284    | 291      | 1000           |
|           | 6.33514  | 313      | 1000           |
|           | 6.367    | 327      | 1000           |
|           | 6.414    | 349      | 1000           |
|           | 6.652    | 478      | 1000           |
| 14        | 6.128    | 198      | 862            |
|           | 6.274    | 246      | 856            |
|           | 6.334    | 268      | 855            |
|           | 6.394    | 291      | 862            |
|           | 6.4473   | 313      | 869            |
|           | 6.480    | 327      | 868            |
|           | 6.529    | 349      | 719            |
|           | 6.773    | 478      | 701            |
                                                       
### How do we compute errors?

As discussed above, we compute the error in $\langle |P|\rangle$ at each temperature using the standard error.
Errors in $\langle |P|\rangle$ propagate into estimates for $T_c(N_\tau)$ in a highly nontrivial way, which
makes error propagation not viable. To compute an error on $T_c(N_\tau)$, we therefore employ bootstrap resampling.
In our strategy, we resample by drawing values for $\langle |P|\rangle$ from a normal distribution with mean 
and error given by their corresponding estimators. We use 300 bootstrap samples per $N_\tau$.


## Results: deconfinement temperature

![](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/allPloop.png)

In the above figure we show $\langle |P|\rangle$ as a function of $T$. Since we work in a finite volume, there will be no sharp jump in
$\langle |P|\rangle$. Instead, we estimate $T_d(N_\tau)$ by the inflection point. The inflection point is found by doing a natural cubic spline fit,
then calculating the first $T$-derivative. The location of the maximum of the $T$-derivative yields the inflection point. Vertical bands
indicate the estimated inflection point location along with its statistical error. The results are summarized in the table below. Errors are in the least significant digit, given in parentheses.

| $N_\tau$  | $T_d(N_\tau)$ [MeV] |
|---        |---       |  
| 6  | 312.9(1.7)  |
| 8  | 314.8(1.3)  |   
| 10 | 315.6(1.6)  | 
| 12 | 316.9(2.3)  |  
| 14 | 318.50(54) |


![](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/contExtrap.png)

Next we attempt to find the continuum-limit value of $T_d\equiv T_d(N_\tau=\infty)$. We use a two-parameter fit of the form

$T_d(N_\tau) = T_d + \frac{A}{N_\tau^2}$

with fit parameters $T_d$ and $A$. Such a fit yields $T_d=319.61(74)$ [MeV] with $\chi^2/{\rm d.o.f.}=0.458$. This corresponds
to $T_c r_0=0.7592(18)$, which is to be compared with $T_c r_0=0.7457(45)$ from Ref. [[10]](#10). We find a statistically
significantly larger value by about 2%.

In this study, we were not able to carry out a systematic analysis of error due to the finite box size, which was mentioned in the
introduction. Most likely, the shift is due to our choice of $N_\tau$, which is not very deep into the continuum limit. By contrast,
The authors in Ref. [[10]](#10) reach up to $N_\tau=22$. It may happen that roughly linear slope we see in our continuum limit extrapolation
softens deeper into the continuum, bringing down our estimate slightly. Further calculations by us over the summer at higher
$N_\tau$ may be desirable to clarify that point.

## Summary

A group of undergraduates learned enough basic software development, code management, and statistics to generate pure SU(3) configurations.
The Polyakov loop was measured on these configurations, and using the AnalysisToolbox along with software we designed, we were able
to estimate the pure SU(3) deconfinement temperature $T_d$. After a continuum limit extrapolation, we find a value that is about 
2% away from the literature result--not bad for our first try! Over the summer, we may try to extract other observables, design new 
data analysis tools, or push our results closer to the continuum limit.

## Acknowledgements

We would like to thank the folks organizing the Science Research Initiative (SRI) for managing that framework, without which this project would not exist. DAC is especially grateful for their support, patience, and encouragement.
DAC would also like to thank his buddy [Grant Curell](https://github.com/grantcurell) for delivering an informative and fun lecture about ChatGPT, and [Carleton DeTar](https://github.com/detar) for letting DAC know about the SRI opportunity and for being a knowledgeable and empathetic mentor and friend.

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

<a id="c">[c]</a>
The notation $P(A|B)$ means "the probability of $A$ given $B$".

## References

<a id="1">[1]</a>
R. Solè, _Phase Transitions_, Princeton University Press, 2011.

<a id="2">[2]</a>
M. Fukugita, M. Okawa, and A. Ukawa. "Order of the deconfining phase transition in SU(3) lattice gauge theory",
Phys. Rev. Lett., 63(17):1768-1771, 1989.

<a id="3">[3]</a> 
D. J. Gross and F. Wilczek. "Ultraviolet behavior of non-abelian gauge
theories", Phys. Rev. Lett., 30(26):1343–1346, 1973.

<a id="4">[4]</a> 
H. D. Politzer. "Reliable perturbative results for strong interactions?",
Phys. Rev. Lett., 30(26):1346–1349, 1973.

<a id="5">[5]</a> 
Wilson, K. G., "Confinement of quarks", Phys. Rev. D, 10(8):
2445–2459, 1974.

<a id="6">[6]</a> 
L. D. McLerran and B. Svetitsky. "A Monte Carlo study of SU(2) Yang-
Mills theory at finite temperature", Phys. Lett. B, 98(3):195–198, 1981.

<a id="7">[7]</a> 
L. D. McLerran and B. Svetitsky. "Quark liberation at high temperature:
A Monte Carlo study of SU(2) gauge theory", Phys. Rev. D, 24(2):450–460,
1981.

<a id="8">[8]</a> 
R. Sommer. "A new way to set the energy scale in lattice gauge theories and its 
application to the static force and $\alpha_s$ in SU(2) Yang—Mills theory",
Nucl. Phys. B 411:839-854, 1994.

<a id="9">[9]</a> 
HotQCD Collaboration. "Equation of state in (2+1)-flavor QCD",
Phys. Rev. D 90:094503, 2014.

<a id="10">[10]</a> 
A. Francis et al. "Critical point and scale setting in SU(3) plasma: An update", Phys. Rev. D, 91(9):096002,
2015.

## Author contributions

DAC led the project and is an author of the SIMULATeQCD code. He generated and analyzed $N_\tau=14$ data and produced the figures. He also wrote the abstract, the first paragraph of the "Introduction: lattice" section, the "How will we diagnose deconfinement" subsection, and the "Results" and "Summary" sections. Finally he edited this report.

KE wrote the "How to speed things up?" and "How to calculate a mean and error bar" subsections. He generated and analyzed $N_\tau=12$ data.

DM wrote the "What is QCD", "What is SU(3)", and the "How is the lattice defined?" subsections. He generated and analyzed $N_\tau=6$ data.

CR wrote the "What are phase transitions", "What is Markov Chain Monte Carlo", "What is autocorrelation?", and "How to make new configurations" subsections. He also contributed to the "How will we diagnose deconfinement" subsection. He generated and analyzed $N_\tau=10$ data. Finally he helped design and implement a Python method to find inflection points using splines.

EW wrote the "How to store space-time on a computer" and "What is deconfinement" subsections. He generated and analyzed $N_\tau=8$ data.

All authors contributed to planning the Markov chains.