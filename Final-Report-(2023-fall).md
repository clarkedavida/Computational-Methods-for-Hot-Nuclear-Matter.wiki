# Undergraduate project: Reducing systematic error in our pure SU(3) $T_d$ determination

**Authors:** [D. A. Clarke](https://github.com/clarkedavida), [Kai Ebira](https://github.com/kaiebira), [Daeton McClure](https://github.com/DaetonM), [Coleman Rohde](https://github.com/rohdog2003).

**Institution:** University of Utah

**Abstract:** In a previous study, we found the deconfinement temperature $T_d$ for pure SU(3) to be 319.61(74) [MeV], which is about 2% higher than the known literature value. Here we attempt to settle this discrepancy through a more careful calculation with greatly attenuated systematic errors. In particular we increase statistics and go deeper into the continuum limit to improve our continuum-limit extrapolation; study finite-size scaling in more detail; and cross check our results by determining $T_d$ using the Polyakov loop susceptibility $\chi_P$ along with reweighting.

## Introduction: general

This SRI stream has focused on using lattice field theory to learn about the phase change that nuclear matter
experiences when it is subjected to sufficiently high temperatures. In our [original study](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/wiki/Final-Report-(2023-spring)), we looked at a simplified model
of QCD matter, the pure SU(3) system. In pure SU(3) one imagines a system where quarks are infinitely heavy, and
hence all dynamics are due to the gluons, particles that bind strongly-interacting particles like quarks into hadrons like protons
and neutrons. Simulating pure SU(3) instead of including dynamical quarks decreases the computational cost substantially.
Moreover the nature of the phase change is different: The phase change for dynamical quarks is known to be a smooth
crossover, while pure SU(3) exhibits a sharp, first-order transition.

The order parameter of this transition is the absolute value of the Polyakov loop, $|P|$. 
In the infinite-volume limit, since this is a first-order transition, the Polyakov loop
as a function of temperature $T$ changes sharply
at the deconfinement temperature $T_d$.  At finite volume where we simulate, this sharp change softens,
and an estimator for $T_d$ is its inflection point. Historically, this inflection point has been
estimated by looking out for a maximum in the Polyakov loop susceptibility, $\chi_{|P|}$, which
can be thought of as a temperature derivative of $|P|$. Finding this peak usually involves a technique
called _reweighting_. Since we lacked reweighting software for our last study, we opted to find
this inflection point using splines. Ultimately we found a result that disagrees with the literature
result by roughly 2%.

In this study, we look for this origin of this discrepancy. In order to investigate its origin, we simulated at finer lattice spacings, cross-checked our finite size effects, and most importantly, implemented reweighting. We find that these improvements bring our $T_d$ determination into agreement with the literature within uncertainties; see **Results & comparison**.

## Introduction: Fitting data

In our previous report, we did not go over the topic of fitting our data to a function. In this section, we aim to introduce the problem of fitting data, and to emphasize the importance of minimizing the chi-squared ($\chi^2$) statistic.

Fitting curves to data is a fundamental problem in data analysis and is crucial for deriving meaningful insights from our experimental results. In the context of our study on the deconfinement temperature in pure SU(3), fitting allows us to extract key information from our lattice QCD simulations, such as the critical temperature and its associated uncertainties.

There are two primary approaches to curve fitting: one where the form of the fit function is known a priori and another where no such assumption is made.

When the fit function is predetermined, such as when we have theoretical expectations for how the Polyakov loop should behave near the critical temperature, our goal is to estimate the parameters that minimize the discrepancy between the data points and the model. This discrepancy is quantified using $\chi^2$, under the assumption that the data points are independent Gaussian measurements with known standard deviations. Minimizing $\chi^2$ aligns with the maximum likelihood method, providing a robust framework for parameter estimation and error analysis.

In cases where the functional form of the fit is unknown, such as when we're trying to locate the inflection point in the Polyakov loop data without making strong assumptions about its behavior, spline fitting offers a flexible alternative. We will discuss this approach in more detail in the next section.

By carefully applying these fitting techniques to our lattice QCD data, we can more accurately determine the deconfinement temperature and assess the systematic errors in our calculations, addressing the discrepancies we found in our previous study.


## Introduction: Splines

### What is a spline?

A spline is a piecewise polynomial function used for approximation and interpolation of data. The term refers to a computational tool that smooths and connects data points with polynomial segments. Each segment is defined by "knots," data values at which the spline ensures that the function produced is continuous by having the derivative of each segment equal to each other at the knots. The degree or order of the polynomial at each segment determines the spline's smoothness and flexibility. Splines are valued for their ability to create smooth, continuous curves from discrete data points. This attribute makes them useful in various fields, ranging from computer graphics to statistical data analysis, which was the context in our case. 

### What was the application to our study?

As mentioned in the previous section, splines provide a flexible alternative when the functional form of the fit is unknown. In our case, we used splines to interpolate our Polyakov loop data and locate the inflection point, which serves as an estimator for the deconfinement temperature.

The most common form of a spline is a cubic spline, where the spline is composed of piecewise polynomials of order three. The general form of a cubic spline between knots $x_i$ and $x_{i+1}$ is:

$s_i(x) = A + B(x - x_i) + C(x - x_i)^2 + D(x - x_i)^3$ where $A, B, C, D$ $\in \mathbb{R}$.

In our interpolations, we used natural splines of order three. A natural spline is one in which the knots are evenly spaced across the dataset. We chose this type of spline because it provides a good balance between flexibility and smoothness, which is crucial for accurately locating the inflection point in our Polyakov loop data.

Below you can find a small [code](https://github.com/LatticeQCD/AnalysisToolbox/blob/main/latqcdtools/math/spline.py) snippet where we used splines in our study as well as a visual example:

```python
for Nt in Nts:
    T = []
    Ns = Nt**3

    # Read in Polyakov loop measurements,
    beta, PM, PE = readTable('ploop/Nt'+str(Nt)+'.txt', usecols=(0,1,2))

    # Create array of temperatures in physical units
    for b in beta:
        lp = latticeParams(Ns, Nt, b, scaleType='r0')
        T.append(lp.getT())
    t = np.linspace(T[0], T[-1], 1001)

    # Extract Td from inflection point of <P> vs T using natural spline
    def getTd(pm):
        spl = getSpline(T, pm, natural=True)
        dpdT = diff_deriv(t, spl)
        maxIndex = np.argmax(dpdT)
        return t[maxIndex]

    # Error in Td estimate comes from 1000 Gaussian bootstrap samples
    Td, Tde = bootstrap_from_gauss(getTd, PM, PE, 1000)
    Tds.append(Td)
    Tderrs.append(Tde)
```

This code snippet demonstrates how we used natural cubic splines to interpolate our Polyakov loop data and extract the deconfinement temperature $T_d$. We first read in the data, convert it to physical units, create a spline interpolation, and then find the inflection point of this spline. The error on $T_d$ is estimated using a bootstrap method.

![](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/otherFigures/spline_ex.svg)

This plot depicts a spline interpolation of data from our higher statistic $N_\tau = 12$, $N_s = 36$ data plotting $\langle |P| \rangle$ against $T$.

## Methods — spline extraction of $T_d$

We interpolate $\langle|P|\rangle(T)$ with a **natural cubic spline** and locate $T_d$ at the **inflection point**; uncertainties come from a **Gaussian bootstrap** over input points.

## Introduction: reweighting

As discussed above, the critical temperature at finite volume
$T_c(N_s)$ can be found by location in the peak of the
plot of $\chi$ vs. $T$, or equivalently,
$\chi$ vs. $\beta$. In practice, the peak falls between
two measurements $\chi(\beta_0)$ and $\chi(\beta_1)$ that
fall at statistically compatible heights. Obvious strategies
to increase the precision of the peak height location include
(1) increasing the statistics, which gives you a clearer picture
whether one $\chi$ measurement is larger than the other,
and (2) simulating at a point in between. Unfortunately both
of these ideas are computationally expensive, as they
typically require a doubling or quadrupling of statistics
at the known $\beta_0$, $\beta_1$ or creating a whole new
Markov chain somewhere between the points.

_Reweighting_ is a strategy to avoid this [[1]](#1).
The idea is to use
some information that you already know about the system
(in this case the action/Hamiltonian) to estimate what the
result $\chi(\beta')$ would be at some new value $\beta'$.
We choose one of the two $\beta_0$, $\beta_1$, which we
from now on call $\beta$, which is our _simulation point_.
We use results at the simulation point along with
the action to infer results at the _reweight point_ $\beta'$.
Let us explain the strategy.

Consider the expectation value of an observable $X$ calculated
at $\beta'$. We have

$\langle X\rangle_{\beta'}=Z_{\beta'}^{-1}\int dU e^{-\beta'E(\phi)}X(U)e^{(\beta-\beta)E(U)}=Z_{\beta'}^{-1}\int dU e^{(\beta-\beta')E(U)}X(U)e^{-\beta E(U)}=Z_{\beta'}^{-1}Z_{\beta}\langle e^{(\beta-\beta')E}X\rangle_\beta=\langle\frac{Z_\beta}{Z_{\beta'}}e^{(\beta-\beta')E}X\rangle_\beta.$

We can calculate the expectation value in the last line
using data from a time series generated at $\beta$,
and this gives us an estimate for $\langle X\rangle_{\beta'}$.
Reweighting is only useful when
$E\Delta\beta=\mathcal{O}(1)$. Since $E$ is extensive, this leads to the
expectation that the range of $\beta$ where reweighting
gives reliable information is suppressed for large volumes.

## Introduction: finite size scaling

An alternative method to study the behavior near the critical point in pure SU(3) is to study the effects of *finite size scaling*. Generally speaking, critical phenomena are characterized by scaling laws, which describe how physical observables change with control parameters like system size and temperature. Finite size scaling theory claims that near a phase transition, physical quantities such as susceptibility, specific heat, or order parameters (like the Polyakov loop) scale with system size according to specific scaling laws. These scaling laws can be expressed in terms of the ratio $\frac{L}{\xi}$, where $L$ is the extension of the lattice and $\xi$ is the correlation length. For a second-order transition, this ratio diverges at the critical point.

Specifically, for first order phase transitions, where there exists a latent heat, the susceptibility scales with the spatial volume $\chi_{max} \sim L^3$. For second order phase transitions, which have no latent heat, the susceptibility scales with the extension of the lattice to a power of the critical exponents $\gamma$ and $\nu$, which are associated with the behavior near the critical point for the susceptibility and correlation length respectively, as $\chi_{max} \sim L^{\frac{\gamma}{\nu}}$. Taking the mean field theory critical exponents, where $\gamma = 1$ and $\nu = \frac{1}{2}$, then $\chi_{max} \sim L^2$. A crossover transition will have a susceptibility that scales as constant.

For this study, we took a look at the scaling of Polyakov loop susceptibility $\chi_{|P|}$ with increasing lattice extension in the spatial direction $N_s$. In pure SU(3), the deconfinement phase transition is of first order [[2]](#2) [[3]](#3). Thus, we aim to find that

$\chi_{max} \sim N_s^3$

where $\chi_{max}$ is the maximum of the Polyakov loop susceptibility as a function of temperature. (If the transition had been of second order, $\chi_{max}$ would have scaled with a different power of $N_s$, controlled by universal critical exponents.)

## Results: computational setup


### What software did we use?

As with our last study, we generated configurations and measure Polyakov loops using [SIMULATeQCD](https://github.com/LatticeQCD/SIMULATeQCD).
Each student computed averages and unbiased error bars using self-written Python scripts.
Spline interpolations and bootstrapping were done using the [AnalysisToolbox](https://github.com/LatticeQCD/AnalysisToolbox).
We implemented a reweighting module in the AnalysisToolbox for this part of the study.

### How many configurations were made?

The following table gives the statistics of configurations in our study that had an *aspect ratio* of 3, i.e.
for these configurations $N_s/N_\tau=3$. This aspect ratio was originally chosen because the transition
temperature location has been found in previous studies to depend only very mildly on $N_s$
starting around 3 [[4]](#4). We took over measurements from our previous study and supplemented many
ensembles with increased statistics. In addition, we have ensembles on finer lattices
with $N_\tau=16$, 18, and 20. As in the last study, we set the scale with the Sommer scale $r_0$.

| $N_\tau$  | $\beta$  |$T$ [MeV] | $N_{\rm conf}$ |
|---        |---       |---       |---             |
| 6         | 5.687    | 198      | 1.0e4           |
|           | 5.778    | 246      | 1.0e4           |
|           | 6.818    | 268      | 1.0e4           |
|           | 5.859    | 291      | 1.0e4           |
|           | 5.89425  | 311      | 1.0e4           |
|           | 5.921    | 327      | 1.0e4           |
|           | 5.960    | 350      | 1.0e4           |
|           | 6.150    | 478      | 1.0e4           |
| 8         | 5.811    | 198      | 1.0e4           |
|           | 5.923    | 246      | 1.0e4           |
|           | 5.971    | 268      | 1.0e4           |
|           | 6.019    | 291      | 1.0e4           |
|           | 6.06239  | 312      | 1.0e4           |
|           | 6.091    | 327      | 1.0e4           |
|           | 6.133    | 349      | 1.0e4           |
|           | 6.348    | 478      | 1.0e4           |
| 10        | 5.926    | 198      | 1000           |
|           | 6.053    | 246      | 1000           |
|           | 6.106    | 268      | 1000           |
|           | 6.160    | 291      | 1000           |
|           | 6.20873  | 313      | 1000           |
|           | 6.238    | 327      | 1000           |
|           | 6.283    | 349      | 1000           |
|           | 6.512    | 478      | 1000           |
| 12        | 6.031    | 198      | 1.0e4            |
|           | 6.169    | 246      | 1.0e4            |
|           | 6.227    | 268      | 1.0e4            |
|           | 6.284    | 291      | 1.0e4            |
|           | 6.33514  | 313      | 1.0e4            |
|           | 6.367    | 327      | 1.0e4            |
|           | 6.414    | 349      | 1.0e4            |
|           | 6.652    | 478      | 1.0e4            |
| 14        | 6.128    | 198      | 862            |
|           | 6.274    | 246      | 856            |
|           | 6.334    | 268      | 855            |
|           | 6.394    | 291      | 862            |
|           | 6.4473   | 313      | 869            |
|           | 6.480    | 327      | 868            |
|           | 6.529    | 349      | 719            |
|           | 6.773    | 478      | 701            |
| 16        | 6.217  | 198      | 8000           |
|           | 6.369  | 246      | 8000           |
|           | 6.431  | 268      | 8000           |
|           | 6.492  | 291      | 8000           |  
|           | 6.5457  | 312     | 6400           |      
|           | 6.581  | 327      | 8000           |
|           | 6.631  | 349      | 8000           |
|           | 6.880  | 478      | 8000           |
| 18        | 6.298  | 198      | 4000           |
|           | 6.455  | 246      | 4000           |
|           | 6.519  | 268      | 4000           |      
|           | 6.582  | 291      | 4000          |      
|           | 6.6331  | 311      | 4000          |
|           | 6.672  | 327      | 4000          |
|           | 6.723  | 349      | 4000          |
|           | 6.976  | 478      | 4000          |
| 20        | 6.373  | 198      |  1300          |      
|           | 6.534  | 246      |     1300       |      
|           | 6.600  | 268      |   1300  |
|           | 6.663  | 291      |  1300          |
|           | 6.7132  | 310      |    1400        |
|           | 6.755  | 327      |    1300        |
|           | 6.807  | 349      |     1300       |   
|           | 7.062  | 478      |      1300      |  

We were further interested in this study by how $\chi_{max}$ scales with lattice size.
While $T_d$ should not depend strongly on $N_s$ at these aspect ratios, we wanted
to see whether our (also small) discrepancy with the literature value
could be explained by finite-size effects. To this end, we produced for some
$N_\tau$ lattices of several aspect ratios. These ensembles along with their
statistics are summarized in the table below.


| $N_s$  | $\beta$  |$T$ [MeV] | $N_{\rm conf}$ |
|-----|---------|---------|---------|
| 18  | 6.031   |  198       | 1.0e4   |
|   | 6.169   |   246      | 1.0e4   |
|   | 6.227   |   268      | 1.0e4   |
|   | 6.284   |   291      | 1.0e4   |
|   | 6.33514 |   313      | 1.0e4   |
|   | 6.367   |   327      | 1.0e4   |
|   | 6.414   |   349      | 1.0e4   |
|   | 6.652   |   478      | 1.0e4   |
| 24  | 6.031   |  198       | 1.0e4   |
|   | 6.169   |  246       | 1.0e4   |
|   | 6.227   |   268      | 1.0e4   |
|   | 6.284   |   291      | 1.0e4   |
|   | 6.33514 |   313      | 1.0e4   |
|   | 6.367   |   327      | 1.0e4   |
|   | 6.414   |   349      | 1.0e4   |
|   | 6.652   |   478      | 1.0e4   |
| 36  | 6.031   |   198      | 1.0e4   |
|   | 6.169   |   246      | 1.0e4   |
|   | 6.227   |   268      | 1.0e4   |
|   | 6.284   |  291       | 1.0e4   |
|   | 6.33514 |   313      | 1.0e4   |
|   | 6.367   |   327      | 1.0e4   |
|   | 6.414   |   349      | 1.0e4   |
|   | 6.652   |   478      | 1.0e4   |
| 48  | 6.031   |  198       | 1.0e4   |
|   | 6.169   |  246      | 1.0e4   |
|   | 6.227   |    268     | 1.0e4   |
|   | 6.284   |   291      | 1.0e4   |
|   | 6.33514 |    313     | 1.0e4   |
|   | 6.367   |   327      | 1.0e4   |
|   | 6.414   |   349      | 1.0e4   |
|   | 6.652   |   478      | 1.0e4   |
| 60  | 6.031   |  198       | 1000   |
|   | 6.169   |  246      | 1000   |
|   | 6.227   |    268     | 1000   |
|   | 6.284   |   291      | 1000   |
|   | 6.33514 |    313     | 1000   |
|   | 6.367   |   327      | 1000   |
|   | 6.414   |   349      | 1000   |
|   | 6.652   |   478      | 1000   |
| 72  | 6.031   |  198       | 1000   |
|   | 6.169   |  246      | 1000   |
|   | 6.227   |    268     | 1000   |
|   | 6.284   |   291      | 1000   |
|   | 6.33514 |    313     | 1000   |
|   | 6.367   |   327      | 1000   |
|   | 6.414   |   349      | 1000   |
|   | 6.652   |   478      | 1000   |
| 84  | 6.031   |  198       | 1000   |
|   | 6.169   |  246      | 1000   |
|   | 6.227   |    268     | 1000   |
|   | 6.284   |   291      | 1000   |
|   | 6.33514 |    313     | 1000   |
|   | 6.367   |   327      | 1000   |
|   | 6.414   |   349      | 1000   |
|   | 6.652   |   478      | 1000   |

## Results: Improved continuum-limit extrapolation

## Continuum-limit extrapolation (BMA)

We account for fit-model uncertainty in the $a\to0$ extrapolation with **Bayesian Model Averaging (BMA)** [[5]](#5), which combines multiple plausible fit forms weighted by their evidence. Within our statistics, the BMA-weighted continuum estimate aligns with the literature continuum, and BMA suggests the canonical literature error may be mildly underestimated.

## Results & comparison

Using the spline-inflection method with bootstrap errors we obtain **$T_d = 0.7429(50)$**, while Ferrenberg–Swendsen reweighting gives **$T_d = 0.724(15)$**. Both are consistent with literature values **0.7457(45)** (and literature with BMA **0.7420(54)**); the spline result tracks the BMA/literature central value more closely in our statistics regime.


## Results: Finite size scaling

As discussed earlier, critical phenomena are characterized by scaling laws, which describe how physical observables change with control parameters like system size and temperature. For a first-order phase transition, which is expected in pure SU(3), we anticipate that the maximum of the Polyakov loop susceptibility, $\chi_{max}$, should scale with the spatial lattice size $N_s$ as:

$\chi_{max}$ ∼ $N_s^3$

To test this scaling behavior, we performed simulations at various spatial lattice sizes while keeping the temporal extent $N_\tau$ fixed.

![Chi_overT](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/otherFigures/Chi_overT.svg)

This figure shows the Polyakov loop susceptibility $\chi$ over temperature $T$ as a function of temperature for different spatial lattice sizes $N_s$. As $N_s$ increases, we observe that the peak in $\chi$ becomes more pronounced and narrower. This behavior is consistent with what we expect near a first-order phase transition, where the susceptibility diverges in the thermodynamic limit as we take the spatial extent to infinity. It is important to acknowledge the limitations inherent in our discrete sampling method. The true maximum of the susceptibility may lie between our measured data points, so our observed peak might not precisely represent the actual maximum, which could occur at a temperature slightly above or below our measured values.

The location of these peaks corresponds closely to the deconfinement temperatures we reported in our previous study, providing further evidence that we are indeed observing the deconfinement phase transition.

![Chi_max_fit](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/otherFigures/Chi_max_fit.svg)

In this next figure, we plot $\chi_{max}$ as a function of $N_s^3$, using our $N_s = 36,\ 48,\ 60$ data points. The linear relationship observed in this plot strongly supports the expected scaling behavior for a first-order phase transition. We performed a linear fit to this data, which yielded a $\chi^2$/d.o.f of 0.022, indicating an excellent fit to the $N_s^3$ scaling law.

![Chi_max_log_fit](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/Chi_max_log_fit_high.svg)

As a further investigation, we performed a fit of the form ```log(y) = A + B * log(x)``` to our data. This was intended to serve as a sanity check for our linear fits and to rule out the possibility of a second-order phase transition. The fit yielded an exponent of 2.61(23) with a $\chi^2$/d.o.f of 0.06. While this exponent deviates from the expected value of 3 for a first-order transition, it's important to note the limitations of this fit. Our analysis required at least 3 data points with a two-parameter fit, which forced the inclusion of lower $N_s$ data points. These lower $N_s$ points are more susceptible to finite size effects as they are "too far away" from the thermodynamic limit, potentially affecting our fit results. We generated larger $N_s = 72,\ 84$ configurations which were able to get closer to our expected value of 3, showing again how these smaller $N_s$ lattices deviate from the expected scaling behavior.

### Finite-size note

A dedicated check indicates finite-size effects shift the central value by **~0.1%**, well below our quoted statistical uncertainty. 


### Finite size scaling: Reweighting
![finiteSizeNt12Ns18](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/finiteSize_RW/finiteSizeNt12Ns18.svg)
![finiteSizeNt12Ns24](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/finiteSize_RW/finiteSizeNt12Ns24.svg)
![finiteSizeNt12Ns36](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/finiteSize_RW/finiteSizeNt12Ns36.svg)
![finiteSizeNt12Ns48](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/finiteSize_RW/finiteSizeNt12Ns48.svg)
![finiteSizeNt12Ns60](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/finiteSize_RW/finiteSizeNt12Ns60.svg)

![Chi_max_fit_RW](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/otherFigures/Chi_max_fit_RW.svg)

We also plotted $\chi_{max}$ as a function of $N_s^3$ for our reweighted data, again using $N_s = 36,\ 48,\ 60$ data points. Here, we find a $\chi^2$/d.o.f of 0.063.

## Acknowledgements

We would like to thank the folks organizing the Science Research Initiative (SRI) for managing that framework, without which this project would not exist. DAC is especially grateful for their support, patience, and encouragement.
DAC would also like to thank [Carleton DeTar](https://github.com/detar) for letting DAC know about the SRI opportunity and for being a knowledgeable and empathetic mentor and friend.
We acknowledge the computing resources of the CHPC.

## References

<a id="1">[1]</a>
A. M. Ferrenberg and R. H. Swensden, "New Monte Carlo technique for studying phase transitions", Phys. Rev. Lett. 63, 1989.

<a id="2">[2]</a>
M. Fukugita, M. Okawa, and A. Ukawa, "Order of the deconfining phase transition in pure SU(3) lattice gauge theory", Phys. Rev. Lett. 63, 1989.

<a id="3">[3]</a>
M. Fukugita, M. Okawa, and A. Ukawa, "Finite-size scaling study of the deconfining phase transition in pure SU(3) lattice gauge theory", Nucl. Phys. B 337, 1990.

<a id="4">[4]</a> 
A. Francis et al. "Critical point and scale setting in SU(3) plasma: An update", Phys. Rev. D, 91(9):096002,
2015.


<a id="5">[5]</a>
W. I. Jay and E. T. Neil, "Bayesian model averaging for analysis of lattice field theory results", Phys. Rev. D 103, 114502 (2021).

## Author contributions

DAC led the project, is an author of the SIMULATeQCD code, and
the lead developer for the AnalysisToolbox. He also wrote the abstract, the "Introduction: general" section, and the "Introduction: reweighting" section. Finally he edited this report.
