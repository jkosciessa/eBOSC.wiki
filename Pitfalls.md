# Exemplary problems

## Traditional spectral power estimates ambiguate rhythmic amplitude and duration

If rhythms are not constantly present, average power (or amplitude) estimates reflect both the amplitude of the rhythm and the duration that the rhythm was present (i.e., a 'low' amplitude when no rhythm was present). As such, average power/amplitude estimates ambiguate both the magnitude and the duration of a rhythm. Despite noted in some of the first full-spectrum frequency decompositions by Walter (1943), this problem still requires a principled solution. A time-resolved estimation of power/amplitude during rhythm-specific periods, alongside a characterization of episode duration in principle allows for a disambiguation of these parameters.

[[/images/Pitfall_1.png]]

See also Fransen et al. (2015), van Ede et al. (2018), Quinn et al. (2019), van Ede]. Reproduced with permission from Kosciessa et al. (2020).

## Sustained and transient representations in average data

Time-resolved spectral estimation approaches (Short-Time Fourier Transform, Wavelet Transform) are often used to alleviate stationarity assumptions. However, resulting estimates are often averaged post-hoc to increase rhythmic signal-to-noise ratios (under the assumption that the rhythmic signal occurs systematically in time, with randomly superimposed noise). However, given that power estimates are mathematically exclusively positive, trial averaging can lead to a stationary appearance also in the case of transient narrowband events with temporal jitter in their occurence. 

[[/images/Pitfall_2.png]]

For a similar schematic see Jones (2016). Reproduced with permission from Kosciessa et al. (2020).

## The appearance of time-varying rhythmic episodes in average spectra depends on single-trial characteristics. 

Similarly, frequency-specific power peaks in temporal averages are often used to infer the presence of rhythms. However, if stationarity cannot be assumed, average spectra can be ambiguous w.r.t. time-varying rhythmic events. Top traces depict three example trials with trial-varying frequency. Bottom left: Rhythmic single-trial events with systematic frequency (here 10 Hz) induce a peak both in single trials (grey, 3 synthetic example trials shown in red) and in the average spectrum (albeit at reduced amplitude). Bottom right: Non-stationary rhythms with variable frequency (e.g., quasi-periodic rhythms) across trials exhibit clear peaks in single trials but not in the average spectrum. All data are based on simulated sine waves superimposed on a 1/f^1 background signal. 

[[/images/Pitfall_3.png]]

For a similar schematic, see Palva and Palva (2018). Reproduced with permission from Kosciessa et al. (2020).

## References

Fransen, A. M. M., van Ede, F., & Maris, E. (2015). Identifying neuronal oscillations using rhythmicity. NeuroImage, 118, 256-267. doi:10.1016/j.neuroimage.2015.06.003

Jones, S. R. (2016). When brain rhythms aren't 'rhythmic': implication for their mechanisms and meaning. Current Opinion in Neurobiology, 40, 72-80. doi:10.1016/j.conb.2016.06.010

Kosciessa, J.Q. (2020). Measurement and relevance of rhythmic and aperiodic human brain dynamics (Unpublished doctoral dissertation). Humboldt Universität zu Berlin, Berlin, Germany

Palva, S., & Palva, J. M. (2018). Roles of Brain Criticality and Multiscale Oscillations in Temporal Predictions for Sensorimotor Processing. Trends in Neurosciences, 41(10), 729-743. doi:10.1016/j.tins.2018.08.008

Quinn, A. J., van Ede, F., Brookes, M. J., Heideman, S. G., Nowak, M., Seedat, Z. A., . . . Woolrich, M. W. (2019). Unpacking Transient Event Dynamics in Electrophysiological Power Spectra. Brain Topography, 32(6), 1020-1034. doi:10.1007/s10548-019-00745-5

van Ede, F., Quinn, A. J., Woolrich, M. W., & Nobre, A. C. (2018). Neural Oscillations: Sustained Rhythms or Transient Burst-Events? Trends in Neurosciences, 41(7), 415-417. doi:10.1016/j.tins.2018.04.004

Walter, W. G. (1943). An improved low frequency analyser. Electronic Engineering, 16, 236–238. 