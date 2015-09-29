# Transmitted Power Corrections
In every frequency range, the Transmitted Power experiment uses images of the forward and reflected power at the bench output. When amplifiers with directional couplers are used, the images are supplied by wattmeters A (forward) and B (reflected). When a simple bridge is used, the image of the forward power is supplied by the generator output power, whereas the reflected power is measured by wattmeter B.

There is a certain offset between the images and the actual powers. This offset must be corrected for in order to report actual forward, reflected and (consequently) transmitted powers. The correction is defined like so:

*P*actual(dBm) = *P*image(dBm) + correction(dB)

## Analytic Corrections
The correction can be calculated from a first-order model of the bench. That is, from coupler coefficients, nominal cable and -switch losses. These are the so called `AnalyticBenchCorrections`. Their definition is ported from the existing 'Mixity' software, in order to report comparably.

## Measured Corrections
Alternatively, and potentially more precisely, the offset between the imaged and actual powers can be measured.