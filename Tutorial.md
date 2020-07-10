## 1. Introduction

* We are going to start with one minimally preprocessed dataset
  * Test dataset: single eyes closed resting state dataset from 1 young adult (randomly chosen)
* Apply some extended preprocessing (optional)
* Explain parameters and choices
* Practical guide on example output, including sanity checks
* Look at resulting outputs and discuss its characterisation

## 2. Input parameters

### General parameters

Parameter | Description
------------ | -------------
cfg.eBOSC.F | to-be-sampled frequencies
cfg.eBOSC.wavenumber | wavelet family parameter
cfg.eBOSC.fsample | sampling frequency of input data


### Threshold parameters

The following entries concern the power and duration thresholds that are applied to detect the presence of a rhythm in time.

Parameter | Description
------------ | -------------
cfg.eBOSC.threshold.excludePeak | lower and upper bound of frequencies to be excluded during background fit (Hz)
cfg.eBOSC.threshold.duration | vector of duration thresholds at each frequency
cfg.eBOSC.threshold.percentile | percentile of background fit for power threshold


### Padding parameters

The following entries concern signal padding to exclude edge artifacts and allow for the duration threshold.
All padding is applied prior and after the signal of interest.
Note that this is important for the calculation. Input data should be exactly padded according to the entries below such that after padding removal, only signal of interest remains.

Parameter | Description
------------ | -------------
cfg.eBOSC.pad.tfr_s | padding following wavelet transform to avoid edge artifacts in seconds
cfg.eBOSC.pad.detection_s | padding following rhythm detection in seconds
cfg.eBOSC.pad.total_s | complete padding (WL + shoulder)
cfg.eBOSC.pad.background_s = | padding of segments for background; default: same as used for TFR


### Post-processing parameters

The following entries describe options for post-processing.  If cfg.eBOSC.postproc.use is set to no, all other entries are irrelevant.
These options mainly attempt to reduce temporal smearing due to the wavelet, although they should be used with care and with sanity checks (e.g., visual inspection of detection results).

Parameter | Description
------------ | -------------
cfg.eBOSC.postproc.use | Post-processing of rhythmic eBOSC.episodes, i.e., wavelet 'deconvolution' (default = 'no')
cfg.eBOSC.postproc.method | Deconvolution method (default = 'MaxBias', FWHM: 'FWHM')
cfg.eBOSC.postproc.edgeOnly | Deconvolution only at on- and offsets of eBOSC.episodes? (default = 'yes')
cfg.eBOSC.postproc.effSignal | Amplitude deconvolution on whole signal or signal above power threshold? (default = 'PT')


## 3. Top-down walkthrough

The code roughly entails 5 steps:

1. Time-to-frequency domain transform (wavelet-based)
2. Define static background, derive power threshold and (optional) duration threshold
3. Apply thresholds on continuous signals --> binary 'detected' matrix
4. (Optional) continuous episode creation via post-processing of detected matrix
5. (Optional) refinement of continuous episodes

Step 4 is required to produce a table of individual rhythmic episodes.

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