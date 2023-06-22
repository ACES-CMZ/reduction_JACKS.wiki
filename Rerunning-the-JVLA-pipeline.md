# How to find the pipeline script?
You may download the 'cals' package from [the NRAO data archive](https://data.nrao.edu/portal/#/) (the green icon below), which is about 1 GB for each JACKS SB. Unpacking it, you will find a CASA script called 'casa_pipescript.py'. This is the script we need. 
(Other files in the unpacked tarball include the weblog, calibration tables, and things needed for restoring the calibrated MS.)
![image](https://github.com/ACES-CMZ/reduction_JACKS/assets/3944252/818a7e15-63a9-48e4-a704-437c87204ebe)

Alternatively, you may create your own script from scratch, see [this](https://science.nrao.edu/facilities/vla/data-processing/pipeline#section-15). The same script should work for any VLA data, with a correct definition of the 'mySDM' variable.

# Which CASA version to use

The proper CASA version to use can be found in the weblog (either through corresponding github issues, or within the 'cals' tarball you download). In the example below, the version is CASA 6.4.1.12 with pipeline version 2022.2.0.64.
![image](https://github.com/ACES-CMZ/reduction_JACKS/assets/3944252/5408144d-9763-4653-9035-2cfcf5af5510)


# Adjusting the pipelie to skip unnecessary stages
![image](https://github.com/ACES-CMZ/reduction_JACKS/assets/3944252/55b3f18d-b320-4baa-baec-245adedebc9f)

In the example above, we have:
- skipped Hanning smoothing (hifv_hanning), because we do not want to sacrifice spectral resolution. Later we may bin the channels if necessary.
- skipped RFI flagging (hifv_checkflag), because we do not want to unintentionally flag out lines (e.g., H2O masers).
- skipped adjusting data weights (hifv_statwt), because we do not give lower weights to spectral line data that have higher rms.

# Adding imaging tasks to the pipeline
TBD... Current VLA imaging pipeline only produces continuum images.

# References
- [VLA calibration pipeline](https://science.nrao.edu/facilities/vla/data-processing/pipeline)
- [VLA imaging pipeline](https://science.nrao.edu/facilities/vla/data-processing/pipeline/VIPL)
- [The ALMA Interferometric Pipeline Heuristics](https://arxiv.org/abs/2306.07420)