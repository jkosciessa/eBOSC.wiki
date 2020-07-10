## Legacy Considerations

The new version of the code features some changes from the previous release (v0.6).

The previous episode output contained a subset of the information now contained in the tables. 

```
episodes{1,1}(:,1) RowID
episodes{1,1}(:,2) ColID
episodes{1,2}(:,1) Frequency
episodes{1,2}(:,2) Amplitude
episodes{1,3} FrequencyMean
episodes{1,4} DurationS
```

The terminology and construction of the cfg has changed, although the required information is largely identical. 

```
% WLpadding = pad.tfr_sample
% detectedPad = pad.detection_s
% trialPad = pad.total_s
% BGpad = pad.background_s

cfg.eBOSC.threshold.excludePeak:
* combines previous fields LowFreqExcludeBG and HighFreqExcludeBG
* previously required a single frequency range
* now allows for encoding of no peak ranges, 1 or more
```
