# Undergraduate project: Reducing systematic error in our pure SU(3) $T_d$ determination

**Authors:** [D. A. Clarke](https://github.com/clarkedavida), [Kai Ebira](https://github.com/kaiebira), [Daeton McClure](https://github.com/DaetonM), [Coleman Rohde](https://github.com/rohdog2003).

**Institution:** University of Utah

**Abstract:** In a previous study, we found the deconfinement temperature $T_d$ for pure SU(3) to be 319.61(74) [MeV], which is about 2% higher than the known literature value. Here we attempt to settle this discrepancy through a more careful calculation with greatly attenuated systematic errors. In particular we increase statistics and go deeper into the continuum limit to improve our continuum-limit extrapolation; study finite-size scaling in more detail; and cross check our results by determining $T_d$ using the Polyakov loop susceptibility $\chi_P$ along with reweighting.

## Introduction: general

This SRI stream has focused on using lattice field theory to learn about the phase change that nuclear matter
experiences when it is subjected to sufficiently high temperatures. In our [original study](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/wiki/Final-Report-(2023-spring)), we looked at a simplified model
of QCD matter, the pure SU(3) system. In pure SU(3) one imagines a system where quarks are infinitely heavy, and
hence all dynamics are due to the gluons, which bind strongly-interacting particles like quarks into hadrons like protons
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

In this study, we look for this origin of this discrepancy. In order to investigate its origin, we simulated at finer lattice spacings, cross-checked our finite size effects, and most importantly, implemented reweighting. We find XXX


## Introduction: Splines

### What is a spline?

A spline is a piecewise polynomial function used for approximation and interpolation of data. The term refers to a computational tool that smooths and connects data points with polynomial segments. Each segment is defined by "knots", data values at which the spline ensures that the function produced is continuous by having the derivative of each segment equal to each other at the knots. The degree or order of the polynomial at each segment determines the spline's smoothness and flexibility. Splines are valued for their ability to create smooth, continuous curves from discrete data points. This attribute makes them useful in various fields, ranging from computer graphics to statistical data analysis, which was the context in our case. 

### What was the application to our study?

The most common form of a spline is a cubic spline, where the spline is composed of piecewise polynomials of order three. The general form of a cubic spline between knots $x_i$ and $x_{i+1}$ is:

$s_i(x) = A + B(x - x_i) + C(x - x_i)^2 + D(x - x_i)^3$ where $A, B, C, D$ $\in \mathbb{R}$.

In our interpolations, we used natural splines of order three. A natural spline is one in which the knots are evenly spaced across the dataset. Below you can find a small [code](https://github.com/LatticeQCD/AnalysisToolbox/blob/main/latqcdtools/math/spline.py) snippet where we used splines in our study as well as a visual example:

```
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



![](https://github.com/clarkedavida/Computational-Methods-for-Hot-Nuclear-Matter/blob/main/spline_ex.png)

This graph depicts a spline interpolation of data from our 


## Results: computational setup

### How many configurations were made?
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
| 14        | 6.128    | 198      | 862            |
|           | 6.274    | 246      | 856            |
|           | 6.334    | 268      | 855            |
|           | 6.394    | 291      | 862            |
|           | 6.4473   | 313      | 869            |
|           | 6.480    | 327      | 868            |
|           | 6.529    | 349      | 719            |
|           | 6.773    | 478      | 701            |
| 12        | 6.031    | 198      | 2.1e4            |
|           | 6.169    | 246      | 2.1e4            |
|           | 6.227    | 268      | 2.1e4            |
|           | 6.284    | 291      | 2.1e4            |
|           | 6.33514  | 313      | 2.1e4            |
|           | 6.367    | 327      | 2.1e4            |
|           | 6.414    | 349      | 2.1e4            |
|           | 6.652    | 478      | 2.1e4            |
| 16        | 6.217  | 198      | 3.948e3           |
|           | 6.369  | 246      | 3.861e3           |
|           | 6.431  | 268      | 3.418e3           |
|           | 6.492  | 291      | 3.482e3           |  
|           | 6.5457  | 311      | 4.019e3           |      
|           | 6.581  | 327      | 3.895e3           |
|           | 6.631  | 349      | 3.928e3           |
|           | 6.880  | 478      | 3.876e3           |
| 18        | 6.298  | 198      | 4.518e3           |
|           | 6.455  | 246      | 4.48e3           |
|           | 6.519  | 268      | 4.372e3           |      
|           | 6.582  | 291      | 4.398e3           |      
|           | 6.6331  | 312      | 4.424e3           |
|           | 6.672  | 327      | 4.391e3           |
|           | 6.723  | 349      | 4.384e3           |
|           | 6.976  | 478      | 4.772e3           |
| 20        | 6.373  | 198      |            |      
|           | 6.534  | 246      |            |      
|           | 6.600  | 268      |            |
|           | 6.663  | 291      |            |
|           | 6.7132  | 313      |            |
|           | 6.755  | 327      |            |
|           | 6.807  | 349      |            |   
|           | 7.062  | 478      |            |  

## Results: Improved continuum-limit extrapolation

## Results: Finite size scaling

### How many configurations were made?

For our configurations, a $N_\tau$ of 12 was used, with varying $N_s$ :
| $N_s$  | $\beta$  |$T$ [MeV] | $N_{\rm conf}$ |
|---        |---       |---       |---             |
| 18        | 6.031    |       | 1e4            |
|           | 6.169    |       | 1e4            |
|           | 6.227    |       | 1e4            |
|           | 6.284    |       | 1e4            |
|           | 6.33514   |       | 1e4            |
|           | 6.367    |       | 1e4            |
|           | 6.414    |       | 1e4            |
|           | 6.652    |       | 1e4            |
| 24        | 6.031    |       | 1.4e4            |
|           | 6.169    |       | 1.4e4            |
|           | 6.227    |       | 1.4e4            |
|           | 6.284    |       | 1.4e4            |
|           | 6.33514   |       |1.4e4            |
|           | 6.367    |       | 1.4e4            |
|           | 6.414    |       | 1.4e4            |
|           | 6.652    |       | 1.4e4            |
| 36        | 6.031    |       | 2.1e4            |
|           | 6.169    |       | 2.1e4            |
|           | 6.227    |       | 2.1e4            |
|           | 6.284    |       | 2.1e4            |
|           | 6.33514   |       | 2.1e4            |
|           | 6.367    |       | 2.1e4            |
|           | 6.414    |       | 2.1e4            |
|           | 6.652    |       | 2.1e4            |
| 48        | 6.031    |       | 6.533e3            |
|           | 6.169    |       | 6.115e3            |
|           | 6.227    |       | 6.127e3            |
|           | 6.284    |       | 6.429e3            |
|           | 6.33514   |       | 6.22e3            |
|           | 6.367    |       | 5.708e3            |
|           | 6.414    |       | 6.483e3            |
|           | 6.652    |       | 6.487e3            |

Someone enterprising should upload a picture of the A+B*Ns^3 fit along with
the chi2/dof to show how first-order this is. Cite literature that shows this
already.