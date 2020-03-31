---------------------------
Case Study: Weir Experiment
---------------------------
:Authors:
    Sebastiano Rusca <sebastiano.rusca@gmail.com>

.. contents:: Table of Contents


Introduction
++++++++++++
Scope of the *Weir Experiment* is to build an emulator computing the water height [:math:`h_w`] over a broad-crested weir for a given discharge :math:`Q_{in}` over the weir. Before running the simulations needed in order to generate the dataset from which the emulator will be build, we have to make sure that obtained results are not biased by a too coarse grid, and therefore run a mesh convergence study. The finer the grid, the more precise the results will be, but the longer the computation will take. Objective of the mesh convergence study is then to find the minimum amount of cells *Nx* and *Ny* which assure that the solution has converged towards a stable value. The emulator developed in this experiment is actually a toy emulator, since an empirical formula to compute the water height over a weir as a function of the discharge already exist: *the weir equation*, which reads:

.. math::
   Q = \frac{2}{3} \cdot \mu \cdot W_w \sqrt{2g} \cdot {h_w}^{a} \ \ \ \ \ usu.\ a = 3/2
   
   
.. figure:: img/weir_coefficients.png
   :scale: 30%
   :align: center
   
   :math:`\mu` coefficients for different shapes of weirs |br|\
   source: Boes, Robert. "Wasserbau - Vorlesungsmanuskript." ETH Zürich - VAW, 2016.

.. |br| raw:: html

   <br />

Within the experiment we will try to fit the weir equation to the simulated data by performing a regression on the parameters minimizing the mean square errors. The regression will be performed on the parameter :math:`\mu` alone by keeping :math:`a = 3/2` and also on both parameters at the same time and the performance of both methods will be evaluated.


.. _Mesh-Convergence-Study:

Mesh Convergence Study
++++++++++++++++++++++

Method
######
Since a maximum discharge of 10 m\ :sup:`3`/s was chosen for the *Weir Experiment*, this is the critical value to perform the study. If results for this discharge converge, then the convergence for lower discharges is guaranteed. 6 successive refinements were carried out in order to accomplish this study. The parameters used for the study are summarized in the following table.

======= =======  ========= ======== ======== ======== ======= ==================================== =======================
Exp. N. Nx [-]    Ny [-]    Lx [m]   Ly [m]   dx [m]   dy [m]  :math:`\boldsymbol{Q_{in} [m^3/s]}`          runtime [min]
======= =======  ========= ======== ======== ======== ======= ==================================== =======================
1         2        20        4       40       2.00      2.00   10                                    0.00
2         4        40        4       40       1.00      1.00   10                                    0.07
3         8        80        4       40       0.50      0.50   10                                    0.60
4         20       200       4       40       0.20      0.20   10                                    9.00
5         40       400       4       40       0.10      0.10   10                                    69.60
6         80       800       4       40       0.05      0.05   10                                    537.72
7         100      1'0000    4       40       0.04      0.04   10                                    1'048.40
======= =======  ========= ======== ======== ======== ======= ==================================== =======================

The figure here below shows a longitudinal cut through the weir. Characteristics of the weir (height, slopes, crest length) can be read from the figure. The weir width correspond to the channel width, that is 4 m. The channel measures 40 m in length and has no slope (horizontal channel). The weir is located in the middle of the channel.

.. _label: weir_setup
.. figure:: img/weir.png
   :scale: 30 % 
   :align: center
   :alt: longitudinal weir cut
   
   Weir experiment set-up and dimensions


Results
#######
The figure here below shows the free surface profiles for the different refinements of the mesh listed in the table above. It can be noticed that for Ny = 20, 40, 80 the water depth is higher than for further refinements, meaning that the solution has not converged yet. By visual inspection it can be observed that the results for Ny = 400, 800, 1'000 are very close, since the lines seem to be overlapping. Ny = 200 shows a decent free surface profile, but is still diverging quite a bit from the successive refinements.

.. figure:: img/meshstudy_profiles.png
   :scale: 25 % 
   :align: center
   :alt: free surfaces for different mesh sizes
   
   Water free surface profile for varying mesh size

In order to better analyze solution convergence the maximal water depth after having reached steady state conditions (time mean maximal water depth from t = 100 s to t = 200 s) was extracted from the data. The figure here below shows the plot of the maximal water depth convergence analysis. From the figure it can be better observed that the variation of :math:`h_{max}` for the first refinements is very important, while it gets smaller for decreasing mesh size dy.

.. figure:: img/conv_hmax.png
   :scale: 25 %
   :align: center
   :alt: Hmax convergence
   
   Plot of :math:`h_{max}` as a function of dy

We can assert that we have reached convergence when the difference between two successive refinements is smaller than a given threshold. For studying this an additional plot was produced, where the percent difference is represented:

.. math::
      \Delta h_i [\%] = \frac{|h_{i+1} - h_{i}|}{h_{i+i}} \cdot 100


The figure here below shows the log-log plot of the variable :math:`\Delta h [\%]`. Between the refinement Ny = 200 and Ny = 400 this is already lower than 1% (0.5%), whereas between the refinement Ny = 400 and Ny = 800 is 0.2%. Those variations are already very small, moreover the runtime for Nx = 40, Ny = 400 is still very acceptable (~1h 10min). 

.. figure:: img/percdiff_hmax.png
   :scale: 25 %
   :align: center
   :alt: Hmax percent difference
   
   Plot of :math:`\Delta h_{max}`  as a function of dy

For the reasons mentioned above the chosen mesh has **Nx = 40** and **Ny = 400**. This corresponds to **dx = 0.10 m** and **dy = 0.10 m**.

The Weir Experiment
+++++++++++++++++++

Method
######
The channel used to carry out the weir experiment has exactly the same characteristics as the one used for the Mesh-Convergence-Study_. For this study 25 different discharges :math:`Q_{in}` were used as inflow from the upper boundary. The lower boundary condition was set to a *Neumann boundary condition*, whereas the two lateral to *walls boundary conditions*. The water height over the weir (:math:`h_w`) was measured 1.2 m before the weir base, to be sure no to be measuring it in the acceleration zone, happening in proximity of the weir crest. The system showed to have reached steady-state conditions after 50 s from the beginning of the simulation, while the total simulation time was set to 200 s. For the height value over the weir a double average value was taken, a time average from 100 s to 200 s and a space average over the channel width. The code here below shows how the 25 inflow discharges were generated, the *minus sign* indicating an *inflow* in *FullSWOF_2D v.1.07.00*

.. code:: octave
   
   nQ   = 25;
   Qin  = linspace (-0.1, -10, nQ);

Results
#######
The figure here below shows a cut along the middle of the channel with the free water surfaces for the 25 experiments. It can be observed that two lowest water surfaces lines, corresponding to the two experiments with the lowest discharges, do not reach the weir crest, while the third lowest line just does it. As initial condition the channel section upstream of the weir was set to "completely filled with water", meaning that the water level in the upper section of the channel was set to the weir height. The fact that the water level in this region after the simulation is lower than the initial one can only mean that water is lost through the inflow boundary. This is an unexpected behavior which adds difficulty in setting-up and interpret experiments results and therefore ought to be looked at and fixed in future releases of *FullSWOF_2D*.  

.. figure:: img/free_surfaces.png
   :scale: 25 %
   :align: center
   
   Free surfaces for the 25 experiments with :math:`Q_{in}` in range 0.1 - 25 m :sup:`3`/s

In order to analyze the results of the experiment the discharges not reaching the downstream part of the channel were ignored. The third lowest discharge, just reaching the downstream section, shows quite an unphysical behavior: the slope of the free surface before reaching the weir is opposite to the flow direction, giving a negative :math:`h_w`. This value was also ignored in order to perform the regression.

The results of the regression are shown in the figure here below:

.. figure:: img/points_interpolations.png
   :scale: 25%
   :align: center
   
   Observed simulated values and three types of fits of the weir equation to the data

The first fit was done by trial-error, trying to visually fit the curve to the data, while the second and the third by regression technique, by minimizing the least square errors. The three results look very similar, since they all represent the fit of the same equation, *the weir equation*. The final parameters values and the performance of every fit (mean square error (MSE)) are summarized in the table here below:

==================================== ==========================  ==== ==========
fitting method                        :math:`\boldsymbol{\mu}`    a    MSE
==================================== ==========================  ==== ==========
1: trial-error                             0.570                 1.50  4.34E-04
2: regression on :math:`\mu`               0.561                 1.50  3.50E-04
3: regression on :math:`\mu` and a         0.561                 1.54  3.02E-04
==================================== ==========================  ==== ==========

The obtained value for :math:`\mu` is around 0.56. This result is encouraging, since as shown in figure 1, :math:`\mu` values for a broad crested weir with rounded edges vary between 0.50 and 0.55. For the weir analyzed in the experiment, one with sloping faces, one could expect to have similar :math:`\mu` values.














