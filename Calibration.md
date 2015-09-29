# Transmitted Power Corrections
For every injection path (each coupler and each amplifier), the Transmitted Power experiment estimates the forward and reflected power at the bench output by means of their respective images. When amplifiers with directional couplers are used, the images are supplied by wattmeters A (forward) and B (reflected). When a simple bridge is used, the image of the forward power is supplied by the generator output power, whereas the reflected power is measured by wattmeter B.

There is a certain offset between the images and the actual powers. This offset must be corrected for in order to report actual forward, reflected and (consequently) transmitted powers. The correction is defined like so:

*P*actual(dBm) = *P*image(dBm) + correction(dB)

## Analytic Corrections
The correction can be calculated from a first-order model of the bench. That is, from coupler coefficients, nominal cable and -switch losses. These are the so called `AnalyticBenchCorrections`. Their definition is ported from the existing 'Mixity' software, in order to report comparably.

## Measured Corrections
Alternatively, and potentially more precisely, the offset between the imaged and actual powers can be measured.

To find the forward- and reflected corrections, two measurements are required:

1. To find the forward correction, the actual forward power at the bench output should be measured. For low-power paths (without amplifier), wattmeter B is connected to the bench output. For paths that include an amplifier, wattmeter B is connected to the bench output through a MiniCircuits 30dB precision attenuator. Then, a Frequency Sweep containing a Transmitted Power Calcalation experiment is performed.
2. To find the reflected correction, wattmeter B is put back to its original place. A reflective standard is connected to the bench output. To avoid damaging amplifiers with a DC-coupled output, an open standard should be used. Again, a Frequency Sweep containing a Transmitted Power Calcalation experiment is performed.

Both measurements should be checked to be reasonable by looking at the power images, because the corrected powers still use the old corrections. If so, they can be used in production by naming them literally after the injection path, followed by ` output` (measurement 1) and ` reflect` (measurement 2). They should then be put in `My Documents/EmcTestbench/Calibration/Bench/`. For example, the path of the second measurment on the 86205A coupler should read `My Documents/EmcTestbench/Calibration/Bench/None (86205A) reflect.xml`.