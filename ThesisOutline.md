# Fast early flood warning systems exploiting catchment specific behavior

## Abstract
Brief description of the thesis. Capture the reader's interest.

## Acknowledgements
Eawag, supervisors, supervising professor, FullSWOF_2D community, Octave community, Inkscape community

## Chapter 1 - Introduction
* 2 - 3 pages
Explain interest of the thesis. Importance of predicting flooding, role and problems of numerical simulations. Clearly state why and how emulation can bridge numerical simulation's gaps.

### Background
* the problem: inundations and climate change
* the solution with its deficiencies: simulation
    - calibration of models
* from emulation to simulation
* simulation and problems related
* Canton Lucern and overland flow maps


* quick and dirty review of interpolation and regression: when to use which one?
* document structure

### Emulation

### Objectives and questions

## Chapter 2 - Related work

### Regression and Interpolation

### Development tools FullSWOF_2D
Explain the work done to develop the *fswof2d* package, which can be used to easily interact with the simulator *FullSWOF_2D* 

### Mechanistic emulator
check [CS_WeirExperiment](https://bitbucket.org/binello7/master_thesis/wiki/CS_WeirExperiment.rst)

check [project board - Ideas](https://bitbucket.org/binello7/master_thesis/overview) to see one possibility of extending this experiment

Explain weir equation, its use, its components. Explain idea of comparing results obtained with numerical simulations with results from the [paper](https://pubs.usgs.gov/circ/1957/0397/report.pdf)

* Don't forget to discuss the weird points and give an explanation, if you have it

Which software, what was done, which settings were used in order to make the experiment reproducible

Results obtained. Can we design a weir which has the desired \mu with the help of the emulator, just by adjusting the slope and the length of the weir? How good are these results?

Conclude on the results obtained. Is this emulator applicable to reality?

## Chapter 3 - Early flood warning system

* what are they?
* how do current ones work?
* introduce what we are trying to do

Introduce the subject. Explain the problematic. Explain what can be achieved with numerical simulators, but also what cannot be achieved. State the intentions behind my emulator

check [CS_HydrologicalEmulator](https://bitbucket.org/binello7/master_thesis/wiki/CS_HydrologicalEmulator.rst)

Extend this case study with one or more of the possibilities discussed during the 2nd meeting.

* Uncertainty quantification?
* Test on a real domain (but a small one)?
* Sensitivity analysis?
* ????

* Detection of discontinuity


### Methodology
Explain how the experiment was carried out. Which tools were used, which settings, what type of topography, cell resolution, ... (cf. [CS_HydrologicalEmulator](https://bitbucket.org/binello7/master_thesis/wiki/CS_HydrologicalEmulator.rst))

### Results
* classification emulator
* time to threshold emulator

Present the results. 

* how good do my emulators?
* compute some statistics
* further results from the list of possible improvements

## Chapter 4 - Discussion
* can my emulator be used for early flood warning?

Based on the obtained results state what can be concluded. Clearly present the series of advantages resulting from the emulator, in particular the **speed-up**. Sensitivity analysis or other studies couldn't have been carried out without emulation, because the required simulations are too time consuming.

## Chapter 5 - Conclusion
Global discussion about emulation applied to urban water (SWW) in general. Water management, catchment management, risk management etc. Possibilities, potential and outlook.
Discuss in particular the results obtained with the two case studies.

### Outlook

### Future work

## Bibliography
List of all my references.

## Appendix
* table with combinations rain intensities - soil saturations generating training, test and validation datasets
* Mesh studies
* My ``codes``?
   Sharing printed codes is a waste of paper. Organize your repositories (this is why I suggested one repo per project) to make it easy to share. You could have a repo per chapter or if fully clean up a repo for the whole thesis. Check also ORF, you could organize several repos in a single project (and share data).

   You nevertheless need to prepare a CD with all your codes and data.