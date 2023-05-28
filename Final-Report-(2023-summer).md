# Undergraduate project: Reducing systematic error in our pure SU(3) $T_d$ determination

**Authors:** [D. A. Clarke](https://github.com/clarkedavida), [Kai Ebira](https://github.com/kaiebira), [Daeton McClure](https://github.com/DaetonM), [Coleman Rohde](https://github.com/rohdog2003).

**Institution:** University of Utah

**Abstract:** In a previous study, we found the deconfinement temperature $T_d$ for pure SU(3) to be 319.61(74) [MeV], which is about 2% higher than the known literature value. Here we attempt to settle this discrepancy through a more careful calculation with greatly attenuated systematic errors. In particular we increase statistics and go deeper into the continuum limit to improve our continuum-limit extrapolation; study finite-size scaling in more detail; and cross check our results by determining $T_d$ using the Polyakov loop susceptibility $\chi_P$ along with reweighting.

## Introduction: general

## Planning:

### Reweighting
1. write code to measure polyakov loop susceptibility
2. apply code to all existing data
3. read up on reweighting
4. try to understand Berg's fortran code
5. implement in AnalysisToolbox? SIMULATeQCD?
6. check that it passes some analytic and physics checks. can you compare with some other trusted code?
7. run on all existing data to get cross-check of $T_d$

### SU(2) in SIMULATeQCD
0. learn about C++ coding and object-oriented programming
1. set up so you can use IDE to edit files on a cluster
2. `jake everything` on the cluster, learn to run all the tests
3. create your own forks from SIMULATeQCD main
4. what will it take to make $N_c$ a template parameter of `Gaugefield`?
5. implement, check that nothing breaks
6. learn how to profile
7. check no performance loss
8. implement $N_c=2$ `Gaugefield` object
9. extend all simple tests like read/write, polyakov loop, plaquette tests to check $N_c=2$
10. extend HB/OR tests to run with SU(2).
11. think of some ways to check the SU(2). can you do a link-by-link comparison with old Bielefeld code? can you reproduce some simple literature results, e.g. the historic Creutz paper? do things like topological charge and gradient flow work out of the box?
12. once we trust SU(2) results: what would it take to generalize to $N_c>3$?
13. refactor code to support $N_c>3$
14. repeat all the tests above
15. check that there is no performance hit on SU(3) or SU(2)

## Results: computational setup

### How many configurations were made?
| $N_\tau$  | $\beta$  |$T$ [MeV] | $N_{\rm conf}$ |
|---        |---       |---       |---             |
| 16        | 6.217  | 198      |            |
|           | 6.369  | 246      |            |
|           | 6.431  | 268      |            |
|           | 6.492  | 291      |            |  
|           | 6.5457  | 311      |            |      
|           | 6.581  | 327      |            |
|           | 6.631  | 349      |            |
|           | 6.880  | 478      |            |
| 18        | 6.298  | 198      |            |
|           | 6.455  | 246      |            |
|           | 6.519  | 268      |            |      
|           | 6.582  | 291      |            |      
|           | 6.6331  | 312      |            |
|           | 6.672  | 327      |            |
|           | 6.723  | 349      |            |
|           | 6.976  | 478      |            |
| 20        | 6.373  | 198      |            |      
|           | 6.534  | 246      |            |      
|           | 6.600  | 268      |            |
|           | 6.663  | 291      |            |
|           | 6.7132  | 313      |            |
|           | 6.755  | 327      |            |
|           | 6.807  | 349      |            |   
|           | 7.062  | 478      |            |  
