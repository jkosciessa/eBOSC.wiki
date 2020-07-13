[[/images/RhythmDetectionLogo.jpeg]]

## Description

eBOSC is a toolbox (or rather a set of scripts) that can be used to detect the occurrence of rhythms in continuous signals (i.e., at the single trial level). It uses a static aperiodic ‘background’ spectrum as the basis to define a ‘power threshold’ that continuous signals have to exceed in order to qualify as ‘rhythmic’. An additional ‘duration threshold’ can be set up in advance, or rhythmic episodes can be filtered by duration following detection.

[[/images/F1.png]]

## Tutorial

You can find an introductory [tutorial here!](./Tutorial.md)

## Tutorial

If you have been using a previous version, check some [legacy information] (Legacy.md) on what has changed.

## References

The principles are described in more detail in [Kosciessa et al. (2020)](https://www.sciencedirect.com/science/article/pii/S105381191930922X), where the eBOSC code is also benchmarked.

Kosciessa, J. Q., Grandy, T. H., Garrett, D. D., & Werkle-Bergner, M. (2020). Single-trial characterization of neural rhythms: Potential and challenges. NeuroImage, 206, 116331. doi:10.1016/j.neuroimage.2019.116331

The eBOSC code extends the codebase of BOSC, developed by Caplan et al. (see below).

Whitten, T. A., Hughes, A. M., Dickson, C. T., & Caplan, J. B. (2011). A better oscillation detection method robustly extracts EEG rhythms across brain state changes: The human alpha rhythm as a test case. NeuroImage, 54(2), 860–874. http://doi.org/10.1016/j.neuroimage.2010.08.064


