
This Wiki page contains documentation, supporting resources, and end-user manuals for the ESPEC Web Controller software used with ESPEC chambers featuring GL, P300, SCP220, ES102, Qualmark T-Series and Watlow F4/T controllers. It also includes a setup guide for non-ESPEC chambers equipped with Watlow F4T. 

# ESPEC Web Controller: Version 4.1

The ESPEC Web Controller, HMI Software Version 4.1.0 (EWC V4.1), is ESPEC’s next-generation Web Controller software platform designed to provide a unified interface for the following controller families:

* ESPEC GL, P300, SCP220, and ES102
* Qualmark T-Series with an Allen-Bradley CompactLogix 5370 L3 controller (1769-L30ER)
* Watlow F4 and F4T

The following link provides the EWC V4.1 operation manual:

* [GWC Operation Manual](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/GWC-User-Manual)

## EWC V4.1 Development History 

ESPEC Web Controller Version 4.1 (EWC V4.1) is an expanded software platform built upon the software implementation originally developed for the GL Controller System. The original GL Controller System used HMI Software Version 4.0.0, ran the GL control software, and communicated directly with the GL I/O boards. It supported only the GL Controller in the Platinous series chambers.

EWC V4.1 uses HMI Software Version 4.1.0 and expands the original GL Controller System implementation into a unified, multi-controller Web Controller platform. Its development includes substantial software improvements and updated implementations of the controller interfaces previously supported by EWC V3.3. As a result, EWC V4.1 retains the integrated GL Controller functionality while extending support to the P300, SCP220, ES102, T/EXT (T-series) models, and Watlow F4/F4T controller families. 

The development of the EWC V4.1 represents the following milestones:

1. EWC V4.0 release: Introduced as the GL Web Controller for the GL Controller System, with support for the GL Controller and GL I/O boards.

2. EWC V4.1 release: Expanded EWC V4.0 support to include the controller systems previously supported by EWC and replaced EWC Version 3.3 for those systems.

3. Security update: Incorporated an updated GNU/Linux kernel to support ongoing security and system-maintenance -requirements.

References to the EWC V4.1 in this manual may therefore describe either the GL Controller System or legacy Controller Systems for the controller families list above.

# ESPEC Web Controller: Version 3.3

The following list contains ESPEC Web Controller (EWC) operation manuals for ESPEC P300, SCP220, ES102, Qualmark T-series and Watlow F4/T controllers. Select a link below or on the right to view the corresponding manual.

* [EWC v3.3 Manual for P300](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Manual-for-P300) 
* [EWC v3.3 Manual for SCP220](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Manual-for-SCP220) 
* [EWC v3.3 Manual for ES102](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Manual-for-ES102) 
* [EWC v3.3 Manual for F4T](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Manual-for-F4T) 
* [EWC v3.3 Manual for F4T with MIMO Monitor](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Manual-for-F4T-with-MIMO-Monitor) 
* [EWC v3.3 Manual for F4](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Manual-for-F4) 
* [EWC v3.3 Firmware Upgrade Procedure](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Firmware-Upgrade-Procedure) 
* [EWC v3.3 Universal Web Kit](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Universal-Web-Kit) 
* [EWC v3.3 Non-ESPEC F4T Setup Guide](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Non%E2%80%90ESPEC-F4T-Setup-Guide) 
* [EWC v3.3 Manual for T-series](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Manual-for-T%E2%80%90series)
* [EWC v3.3 Initial Setup for T-series](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Initial-Setup-for-T%E2%80%90series)
* [EWC v3.3 T-series Upgrade Procedrue](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-T%E2%80%90series-Upgrade-Procedure)

# ESPEC Web Controller: Version 3.2

The following list contains ESPEC Web Controller, Version 3.2 operation manuals for ESPEC P300, SCP220, ES102, Qualmark T-series and Watlow F4/T controllers. Select a link below or on the right to view the corresponding manual.

* [EWC v3.2 Manual for P300](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.2-Manual-for-P300) 
* [EWC v3.2 Manual for SCP220](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.2-Manual-for-SCP220) 
* [EWC v3.2 Manual for F4T](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.2-Manual-for-F4T) 
* [EWC v3.2 Manual for F4T with MIMO Monitor](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.2-Manual-for-F4T-with-MIMO-Monitor)
* [EWC v3.2 Manual for F4](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.2-Manual-for-F4) 
* [EWC v3.2 Manual for T-series](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.2-Manual-for-T%E2%80%90series)

# Release Notes: Web Controller Software

The following is a list of release notes of ESPEC Web Controller from Version 1.0 to Version 3.2.5. Click the following link (or on the right) to view the release notes. 

* [Release Notes](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/Release-Notes)

# Remote Communication via EWC v3

Your chamber can be controlled remotely via serial interface using Termite (a simple RS232 terminal) or TCP/IP using PuTTY SSH or Telnet communication protocol. Select a link below to view the corresponding setup manual.

* [Termite RS232](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/Termite-RS232-User-Guide)
* [PuTTY TCP/IP](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/PuTTY-TCP-User-Guide)

# Factory Configuration 

The following document provides information to troubleshoot controller interface and communication, such as serial configuration on the P300 or internatl network setting on the F4T. 

* [EWC v3.3 Factory Configuration](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Factory-Configuration-Procedure-V104)

# ChamberConnectLibrary Overview

This library is intended to be used to connect to and control ESPEC North America environmental chambers and controllers that include: ESPEC GL, P300, SCP220, ES102; Watlow F4, F4T. Please refer to the README file on the ChamberConnectLibrary page (at [ChamberConnectLibrary](https://github.com/EspecNorthAmerica/ChamberConnectLibrary/tree/glclib-py3)) for further details. 

The following links provide direct access to the support page at ESPEC for the specified controller and at Watlow for their F4T product. The one without the link has been discontinued but Python library support is still available. 
|                               |                               |
|-------------------------------|-------------------------------|
| [ESPEC GL](https://espec.com/na/products/controllers/gl_controller) | ESPEC SCP220 (discontinued)  |
| [Watlow F4T](http://www.watlow.com/products/Controllers/Integrated-Multi-Function-Controllers/F4T-Integrated-Controller) | Watlow F4 (discontinued) |
| [Espec P300](http://www.espec.com/na/chamber_faq/answer/p-300/) | ESPEC ES102 (discontinued) |


