# Planned CI development targets by 6/2016 capstone meeting

## Model Adapters and Web Implementation:

* _DFLOW_ – V1 (see note below for definition of V1 and V2 adapters) adapter
* _CASIMIR_ – V1 adapter (V2 adapter if open source version of model code is released in a timely manner)
* _ISNOBAL_ – V2 adapter
* _PRMS_ – V2 adapter
* _Gridding Tool_ – V2 adapter

In all of these cases there are preliminary adapters developed, but development of production versions of the adapters (as aligned with the V1 and V2 descriptions) requires the development of tests and continued development of the adapters and underlying VWP driven by the results of the tests (see below for more specific testing objectives)

The following models do not have clearly defined linkages with the core watershed science activities and are not currently prioritized for adapter development:

* _Hydrogeosphere_ – it remains unclear what the role or use of Hydrogeosphere is in the research activities within the project. No V1 adapter is currently planned for hydrogeospahere but delivery of gridding tool generated grids for the Valles Caldera study area are planned for delivery for use in Hydrogeosphere
* _PARFLOW_
* _GSFLOW_

## Web Components

* Model configuration and execution for the following models:
    * ISNOBAL
    * PRMS
    * Gridding Tool
    * CASIMIR (depends upon the availability of the open source release of the model)
* Unified Science and Data web site based on the existing Drupal instance that has been developed in ID

## Virtual Watershed Platform

* Implementation of support for expanded metadata in support of use requirements defined by the VIS and watershed science/adapter development activities (hybrid of ISO 19115, FGDC, Dublin Core, and internal system metadata)
* Performance development based on results of system-scale testing and performance profiling

## Development of component and system tests

* Regression tests
* Profiling of individual components
* System profiling

## Visualization

* Interface for data search and integration within the visualization environment

## Usability Testing

* Develop and implement a usability testing plan for adapters, the web-model interface and the visualization client(s)
    * Pilot usability testing using webinar/screen sharing Feb 2016-May 2016
    * Dedicated usability testing session(s) at the June meeting

## No Cost Extension work plan

* Develop and extend the CI roadmap into the NCE year


## Notes on adapter version definitions
* V1 = locally running adapter that can be used by researchers in their local model execution environment to streamline data acquisition, model execution and ingest of model outputs and associated metadata into the VWP. V1 adapters are a prerequisite for the development of V2 adapters. Designation of an adapter as being V1 means that it is ready for V2 implementation if needed/required.
* V2 = V1 adapter that has been integrated in to the web configuration and execution environment for (semi-) automated execution of single model workflow. Not all V1 adapters are planned for development into V2 (web-enabled) models. 
