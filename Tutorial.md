## 1. Introduction

* We are going to start with one minimally preprocessed dataset
  * Test dataset: single eyes closed resting state dataset from 1 young adult (randomly chosen)
* Apply some extended preprocessing (optional)
* Explain parameters and choices
* Practical guide on example output, including sanity checks
* Look at resulting outputs and discuss its characterisation

## 2. Input parameters

cfg.eBOSC.F
cfg.eBOSC.wavenumber
cfg.eBOSC.ncyc
cfg.eBOSC.percentile
cfg.eBOSC.fsample
cfg.eBOSC.WLpadding
cfg.eBOSC.detectedPad
cfg.eBOSC.trialPad
cfg.eBOSC.BGpad
cfg.eBOSC.fstp
cfg.eBOSC.freqRemoval
cfg.eBOSC.BiasVersion
cfg.eBOSC.BiasCorrection
cfg.eBOSC.method
cfg.eBOSC.edgeOnly
cfg.eBOSC.effSignal
cfg.eBOSC.LowFreqExcludeBG
cfg.eBOSC.HighFreqExcludeBG
cfg.eBOSC.waveseg


## 3. What is the ideal implementation for my goals:

eBOSC allows for multiple implementation streams, depending on the required fidelity of output and efficiency. Here is a quick overview on common use cases.

**Extended BOSC, no episodes:**

* Closely related to original BOSC implementation (Caplan et al.), but with reduced bias of the initial background fit if spectral peak is excluded
* Pepisode index
* Fast to compute, requires a priori duration threshold

**Extended BOSC, episodes**

* Additional post-processing of original detection matrix
* ‘abundance’ index
* Creates individual episodes with table of characteristics
* Necessary for on- and offset identification
* Powerful w.r.t. indices, but time-consuming
* Different parameter variants and choices for optimization:
  * FWHM
    * Faster, but potentially less empirical benefit
  * MaxBias
    * Slow, simulation-based, better performance in simulations
  * In general, these post-processing choices should be sanity-checked and should be considered as in-development. 
