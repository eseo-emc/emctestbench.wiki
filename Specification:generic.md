The software shall be able to perform EMC related experiments, be it immunity or emissions, radiated or conducted. The software may perform simple simulations (for example, the calculation of Ptrans in a DPI test).
Platform
The software shall run on the versions of Windows released in the past 3 years. The software may partially run on Mac OS and Linuxes.

== File formats ==
The software shall be able to export all experiment data in tab separated value format (.csv), should be able to export in XML (.xml) and may export in Excel format (.xls). The XML format, when used for near-field scan data, should comply with <ref>John Shepherd et al. Developing a universal exchange format for near-field scan data, pp. 177–182, EMC 2009 IEEE International Symposium on Electromagnetic Compatibility.</ref>.

The software shall be able to export graphs in PNG (.png) and PDF (.pdf) format. The software may provide a black-and-white graph style that is more suited for conference papers.

The software should be able to export measured S-parameters in Touchstone format (.snp). The software may export measured X-parameters in ADS format.

== Re-interpreting Measurements ==
The software should allow to re-interpret raw measurement data afterwards. For example, to calculate the transmitted power Ptrans in a DPI test, models of the directional coupler, cables and switches are used. If after a measurement campaign with strangely differing results, it turns out that a particular cable in the switch platform has a high loss, it should be possible to correct the DPI data with a better model of this particular cable (and not having to repeat all of the measurement campaign).

== Measurement Meta-data ==
The software should provide a way of tagging and retrieving comparable measurement results with the experiment factors. These factors need not be known in advance, so factors should have default values. A list of measurement results could, thus, look like this (factor defaults in italic):

{|
!|DUT type
!|DUT number
!|Powered
!|PCB
!|Calibration
!|Date ↓
|-
|''LM7805''
|''1''
|''No''
|''1''
|1
|Yesterday, 13:37:00
|-
|''LM7805''
|''1''
|Yes
|''1''
|1
|Yesterday, 13:58:25
|-
|''LM7805''
|''1''
|Yes
|''1''
|1
|Yesterday, 15:32:05
|-
|''LM7805''
|2
|Yes
|''1''
|1
|Today, 10:18:23
|-
|''LM7805''
|1
|Yes
|''1''
|2
|Today, 10:40:01
|-
|''LM7805''
|2
|Yes
|2
|2
|Today, 10:51:20
|-
|}

For a reproducibility plot, we could perform a selection with Powered=Yes, which should automatically generate a plot titled ‘LM7805, Powered’ and with the following legend entries:
* DUT number 1, PCB 1, Calibration 1
* DUT number 1, PCB 1, Calibration 1
* DUT number 2, PCB 1, Calibration 1
* DUT number 1, PCB 1, Calibration 2
* DUT number 2, PCB 2, Calibration 2

The software may support documenting measurements with photos, automatically transferred from a mobile phone.