## 1. Introduction

* We are going to start with one minimally preprocessed dataset
  * Test dataset: single eyes closed resting state dataset from 1 young adult (randomly chosen)
* Apply some extended preprocessing (optional)
* Explain parameters and choices
* Practical guide on example output, including sanity checks
* Look at resulting outputs and discuss its characterisation

## 2. Input parameters

First Header | Second Header
------------ | -------------
cfg.eBOSC.F | description
cfg.eBOSC.wavenumber | description
cfg.eBOSC.ncyc | description
cfg.eBOSC.percentile | description
cfg.eBOSC.fsample | description
cfg.eBOSC.WLpadding | description
cfg.eBOSC.detectedPad | description
cfg.eBOSC.trialPad | description
cfg.eBOSC.BGpad | description
cfg.eBOSC.fstp | description
cfg.eBOSC.freqRemoval | description
cfg.eBOSC.BiasVersion | description
cfg.eBOSC.BiasCorrection | description
cfg.eBOSC.method | description
cfg.eBOSC.edgeOnly | description
cfg.eBOSC.effSignal | description
cfg.eBOSC.LowFreqExcludeBG | description
cfg.eBOSC.HighFreqExcludeBG | description
cfg.eBOSC.waveseg | description


## 3. Top-down walkthrough

The code roughly entails XX steps:

1. Define static background, derive power threshold and (optional) duration threshold
2. Apply thresholds on continuous signals --> binary 'detected' matrix
3. (Optional) continuous episode creation via post-processing of detected matrix
4. (Optional) refinement of continuous episodes

Step 3 is required to produce a table of individual rhythmic episodes.

## 4. What is the ideal implementation for my goals:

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

## 5. Detailed walkthrough

```
% get rhythmic episodes
eBOSC.episodes = [];
[detected_ep,eBOSC.episodes] = eBOSC_episode_create(TFR_,eBOSC, cfg);
```