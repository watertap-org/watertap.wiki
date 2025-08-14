# WaterTAP Resources for the IDAES+ Summit 2025

This landing page provides links to WaterTAP resources regarding flowsheet development and analysis, including detailed documentation, tutorials showcasing WaterTAP's capabilities, and a graphical user interface for simulating and visualizing flowsheet results.

## Documentation
WaterTAP has extensive [documentation](https://watertap.readthedocs.io/en/latest/) that contains a Getting Started page describing how to install and use WaterTAP, how-to guides teaching users how to use specific tools, tutorials describing how to utilize certain capabilities of WaterTAP to achieve an end-goal or result, technical references describing the background and methodology behind WaterTAP models. 

### Benchmark Simulation Model No. 2 (BSM2) Documentation
* [Conventional BSM2](https://watertap.readthedocs.io/en/latest/technical_reference/flowsheets/BSM2.html)
* [Extended BSM2](https://watertap.readthedocs.io/en/latest/technical_reference/flowsheets/extended_BSM2.html)

## Tutorials
WaterTAP tutorials are step-by-step guides on how to use WaterTAP's capabilities to achieve certain objectives, including creating custom models, setting up detailed flowsheets and analyses, and incorporating detailed chemistry.

### BSM2 Tutorial
The [BSM2 tutorial](https://github.com/watertap-org/watertap/blob/main/tutorials/BSM2.ipynb) is broken up into two parts. In the first half, you will learn how to build, initialize, and simulate the BSM2 flowsheet. In the latter half, you will learn how to include cost optimization as well as conduct sensitivity analyses over specific parameters.

## Graphical User Interface
The [IDAES Flowsheet Processor](https://prommis.github.io/idaes-flowsheet-processor-ui/) is a graphical user interface (GUI) that provides a code-free way of simulating pre-loaded flowsheets, conducting simple sensitivity analyses, and comparing flowsheet runs with different conditions. The BSM2, dye desalination, Modular Encapsulated Two-Stage Anaerobic Bioreactor (METAB), and ElectroN-P flowsheets are all included in the GUI in addition to many others. For a full list of flowsheets supported in the GUI, see the entry points shown [here](https://github.com/watertap-org/watertap/blob/424249691594bf23a7f67d570260c2dba6b2ae94/setup.py#L110).

