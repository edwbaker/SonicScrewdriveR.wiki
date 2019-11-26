# Implementing windowing functions

The windowing function allows the same function to be applied to sequential sections of a waveform, and sections can be set to overlap. To be compatible with this process functions must have appropriate input parameters. For existing functions to be compatible it might be necessary to write a wrapper function. There is an [example](https://github.com/edwbaker/TDSC/blob/master/R/tdsc.w.R) of a  wrapper function in the TDSC package for time Domain Signal Coding.

## Declaring windowing functions
If you are writing a package you can advertise functions that are compatible with SonicScrewdriveR windowing by implementing the function ssRwindows, this function does not need to be exported. This allows users to find your windowing compatible functions by running windowing.functions(). An example can be found [here](https://github.com/edwbaker/TDSC/blob/master/R/ssRwindows.R).