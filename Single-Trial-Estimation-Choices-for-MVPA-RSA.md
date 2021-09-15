We can apply MVPA/RSA analysis on diverse types of data, roughly, TR based data and GLM based data (T-map or beta-map data). 

1. TR based data, we can just select the 3rd ~ 4th TRs (if TR=2s) from the minimally preprocessed data which has been denoised (motion corrected, detrend, without or minimal spatial smoothing, 2mm kernel has been suggested by some people for a 3mm isotropic voxel, also dependent on the location of ROI) since the signal reaches its peak at 4~8s after the stimulus onset. I would like to apply minimal spatial smoothing when data resolution is high while the signal-to-noise ratio is low. 


2. Optimized TR based data, the preprocessed data from 1) could be further modelled with the motion parameters, then we select the TRs from the residual data time series.

Note, if you want to use the TR based data, your design should not be so fast if it is not a typical slow event design.

![](https://academic.oup.com/view-large/figure/117775280/bhx130f01.tif)

How to construct a Least Squares Single (LSS) or Least Squares All (LSA) model for single trial in a slow-even design.

1.1 LSS, the classical approach: in order to get the trial X's estimation map (t or beta map), we would create one EV which only includes one event for the trial X, and a second EV which includes all other trials in that run, and a last EV including some nuance events. In the above example (photo), if the model was constructed for the Rep1 of the female face, then this event must be the first EV, then a second EV included all other pictures (face, object and scene), and the third EV included some events which was difficult to explain or different from the implicit baseline, here, the third EV could be the wrong chevron task trials.

1.2 LSS updated version. In order to better explain the variance of the neuroimaging data, we can optimize the model by dividing the second EV into more fine-grained EVs, for example, we can create three EVs for three distinct categories instead of one EV (2nd EV in the above example): one for face (all other faces, except the target face trial), another EV for all objects and a third EV included all scene trials, which definitely could explain much more variance . 

2.1 LSA model. For LSS, we need create one model for each trial, this might be time and space consuming to run. So, if you take a slow-event design, there is one easy way to go, you can create one EV for each trial, then included all those EVs into one GLM. Then, with one model, you can get t or beta map for each trial.


Notes:

The beta or t-map could be found in the stats directory from your first-level analysis if you use FSL, t-map usually is better than beta map as its variance is much smaller. 

LSS is better than LSA if your design is not so slow. LSS has also been used for fast event design.

You can also estimate condition-based t or beta map, when you want to conduct decoding analysis using SVM, and only for SVM/SVR, as it does not require too many samples to be able to produce a stable model. For example, in each run, you can create one model for each category, instead of creating model for each trial/event.

Short run/session is a better choice than longer run if you don't have other considerations as it allows you to calculate cross-run pattern similarity without the burden to control the lags between trials (no autocorrelation problem) within the same run for RSA. And it also allows you do the cross-validation in the decoding analysis much better.

with or without spatial smoothing, both are ok, I would like to do it if the ROI I am interested in have a relatively lower tSNR. But bear in mind, if the ROI is quite heterogenous, maybe no smoothing is safer.

There are many more considerations about how trials were spaced, how to clean the brain data, how the data was modelled, and how to choose the method (MVPA/RSA), if you want to read more, the below papers are highly recommended. This is no one best approach, but if you understand your data and design deeper, you definitely could pick up the one suits to your aim.


References

Dimsdale-Zucker, H. R., & Ranganath, C. (2018). Representational similarity analyses: A practical guide for functional MRI applications. In Handbook of behavioral neuroscience (Vol. 28, pp. 509-525). Elsevier.

Mumford, J. A., Davis, T., & Poldrack, R. A. (2014). The impact of study design on pattern estimation for single-trial multivariate pattern analysis. Neuroimage, 103, 130-138.

Zeithamova, D., de Araujo Sanchez, M. A., & Adke, A. (2017). Trial timing and pattern-information analyses of fMRI data. Neuroimage, 153, 221-231.

Walther, A., Nili, H., Ejaz, N., Alink, A., Kriegeskorte, N., Diedrichsen, J., 2015. Reliability of dissimilarity measures for multi-voxel pattern analysis. NeuroImage.

Davis, T., & Poldrack, R. A. (2013). Measuring neural representations with fMRI: practices and pitfalls. Annals of the New York Academy of Sciences, 1296(1), 108-134.