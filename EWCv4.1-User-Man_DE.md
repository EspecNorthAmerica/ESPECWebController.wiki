[TOC]

# 1 Introduction

This manual provides instructions for using the ESPEC Web Controller, HMI Software Version 4.1 (EWC V4.1), to monitor, configure, and operate environmental test chambers equipped with the GL Controller or other supported chamber controllers. EWC V4.1 provides a common user interface for local and remote chamber operation. The user interface can be accessed locally through the EWC V4.1 dedicated HMI, where provided, or through a monitor connected directly to an EWC V4.1 video port. It can be accessed remotely through the Web-based UI using a Web browser.

In this manual, the term **chamber** refers to the complete environmental test chamber, including its enclosure, sensors, actuators, conditioning equipment, I/O hardware, and installed controller, as defined in Section 1.6. This manual is intended primarily for trained technicians and engineers.

EWC V4.1 supports the following controller families:

* ESPEC GL, P300, SCP220, and ES102
* Allen-Bradley CompactLogix 5370 L3 (1769-L30ER), used in T/EXT (T-series) chambers
* Watlow F4 and F4T

In a GL Controller System (GL Chamber), as described in Section 1.6, the GL control software runs on the EWC V4.1 embedded computer and communicates with the GL I/O board through the EWC V4.1 hardware I/O ports. Communication between EWC V4.1 and the GL Controller is therefore internal. In systems equipped with other supported chamber controllers, EWC V4.1 communicates with the installed controller through a serial or Ethernet TCP/IP connection, using communication methods similar to those of EWC V3.3.

## 1.1 For restricted use

The chamber should be operated only by experienced engineers or by personnel who have received proper operating training from an experienced engineer.

**Definition of an experienced engineer:**
An experienced engineer is a person who understands the purpose of chamber operation and control; has been trained in operating procedures, daily maintenance, inspections, and related tasks; and is capable of identifying, anticipating, and preventing risks associated with common hazards, including electrical hazards.

## 1.2 Safety Indications

The following safety indications are used throughout this manual. The following table lists different signs that represent the degrees of danger to users. 

|  Symbol | Meaning                 |
|---------|-------------------------|
| DANGER | Indicates an imminently hazardous situation that, if the chamber is handled improperly, could result in death or serious injury.  |
| WARNING| Indicates a potentially hazardous situation that, if the chamber is handled improperly, could result in death or serious injury.  |
| CAUTION| Indicates a potentially hazardous situation that, if the chamber is handled improperly, could result in minor or moderate injury, or damage to the chamber or surrounding equipment. |

The following labels instruct users to take note and to avoid danger.

|  Symbol | Meaning                 |
|---------|-------------------------|
| PROHIBIT | Indicates an action that must not be performed. Failure to observe this instruction may result in injury, equipment damage, or unsafe chamber operation. |
| REQUIRED ACTION  | Indicates an action that must be performed to ensure safe and proper operation of the chamber. Failure to follow this instruction may result in injury, equipment damage, or unsafe chamber operation. |

The following labels indicate information on physical damage and environmental contamination.

|  Symbol | Meaning                 |
|---------|-------------------------|
| NOTICE | Indicates a situation that, if the equipment is handled incorrectly, may result in equipment or facility damage, or environmental pollution. |

## 1.3 Keywords

The following keywords are used throughout this manual.

|  Symbol    | Meaning                 |
|---------|-------------------------|
| **Note**   | Provides information needed to obtain full performance from the chamber or to help prevent equipment damage. |
| **Procedure** | Provides step-by-step instructions for operating the chamber.    |
| **Reference** | Provides additional information related to the topic.    |

| CAUTION |
|---------|
| **This equipment can be operated remotely.** When operating this equipment in or near the test area, verify that it is not being operated remotely through a LAN or other communication interface. If remote operation is possible, take appropriate precautions to ensure that all local and remote operators are aware of the equipment status. Testing may start suddenly during operation, which could result in injury to personnel. <br><br> Clearly indicate when the equipment is being operated remotely, and properly notify all affected operators. | 

## 1.4 Display used in this Manual

Unless otherwise specified, the screen examples in this manual show the EWC V4.1 user interface for a GL chamber, as defined in Section 1.6, configured for temperature and humidity control. The displayed menus, settings, status information, and available functions may differ depending on the controller type, chamber model, and chamber configuration.

Controller-specific examples are identified where applicable. Chambers without humidity control do not display humidity-related items.

### 1.4.1 EWC V4.1 User Interface (EWC V4.1 UI)

The following figure shows the EWC V4.1 User Interface (EWC V4.1 UI) displayed on the 10-inch touchscreen mounted on a GL chamber configured for temperature and humidity control. The 10-inch touchscreen is called the EWC V4.1 HMI, as defined in Section 1.6.

![GL Chamber display with temperature and humidity](https://espec.com/ewcimg/german/figures/S1_4_1-gl-hmi-de001.png)

The same EWC V4.1 UI can also be accessed remotely as the Web-based UI through a Web browser or displayed locally on a touchscreen or conventional monitor connected directly to the EWC V4.1 HDMI or video display port. On a non-GL chamber without an EWC V4.1 HMI, a Web browser is the usual method of access.

The following figure shows the EWC V4.1 UI for a chamber equipped with an SCP220 controller, accessed remotely through a Web browser as the Web-based UI.

![EWC V4.1 UI of SCP220 controller system](https://espec.com/ewcimg/german/figures/S1_4_1-scp220-web-ui-de001.png)

The EWC V4.1 UI has the same general layout and method of operation regardless of how it is displayed or accessed. However, the displayed information, controls, and available functions may differ according to the connected controller, chamber model, and chamber configuration.

## 1.5 Related Manuals

The documentation package supplied with each chamber includes additional reference materials applicable to its chamber model, installed controller, and configuration options. Consult the appropriate manual for detailed information about the chamber or controller.

The following list provides examples of reference materials that may be included. The documentation supplied with a chamber may vary depending on its model, controller, and configuration.

### 1.5.1 Reference Manuals for Chambers with GL Controllers

| Manual | Description |
|---|---|
| **GL Chamber Manual** | Describes the operation, features, and specifications of an environmental-test chamber equipped with a GL Controller. |
| **ESPEC Web Controller: HMI Software, Version 4.1** | Describes how to use the EWC V4.1 to monitor, configure, and operate the chamber. This is the manual you are currently reading. |
| **GL Controller Communications Manual** | Describes the GL Controller communication commands, protocols, and available communication interfaces. |
| **GL Chamber Options Manual** | Describes the optional equipment and features available for an environmental-test chamber equipped with a GL Controller. |

### 1.5.2 Reference Manuals for Chambers with P300 Controllers 
| Manual | Description |
|---|---|
| **P300 Chamber Manual** | Describes the operation, features, and specifications of an environmental-test chamber equipped with a P300 Controller. |
| **ESPEC Web Controller: HMI Software, Version 4.1** | Describes how to use the EWC V4.1 to monitor, configure, and operate the chamber. This is the manual you are currently reading. |
| **P300 Controller Communications Manual** |  Describes the P300 Controller communication commands, protocols, and available communication interfaces. |
| **P300 Chamber Options Manual** | Describes the optional equipment and features available for an environmental-test chamber equipped with a P300 Controller.  |

### 1.5.3 Reference Manuals for Chambers with Other Supported Controllers

Documentation packages for chambers equipped with other supported controllers—including Allen-Bradley CompactLogix controllers used in T/EXT  chambers, Watlow F4/F4T controllers, and ESPEC SCP220 and ES102 controllers—contain reference materials similar to those listed above.

## 1.6 Terminology

The following table defines the terminology used throughout this manual.

| **Term** | **Definition** |
|----------|----------------------|
| **Environmental test chamber (chamber)** | An enclosed system used to expose a test specimen to controlled environmental conditions. It includes the chamber enclosure and associated components, such as sensors, actuators, conditioning equipment, I/O hardware, and the installed chamber controller. The shortened term *chamber* is used throughout this manual. |
| **T/EXT Controller System (T/EXT chamber)** | A T/EXT chamber equipped with a EWC V4.1 and a dedicated EWC V4.1 HMI mounted on the chamber. The EWC V4.1 communicates with the T/EXT chamber controller via TCP/IP (internal network) and displays the EWC V4.1 UI on the EWC V4.1 HMI for local chamber operation. The EWC V4.1 UI can also be accessed remotely through a Web browser when the chamber is connected to a network. T/EXT is the current designation for the chamber models formerly known as Qualmark T-Series chambers.  |
| **Qualmark T-series chamber** |The former designation for the chamber models originally manufactured by Qualmark. After ESPEC acquired Qualmark and its products, the Qualmark T-Series name was retained during the product transition. These chamber models are now designated T/EXT models or T/EXT chambers. |
| **ESPEC Web Controller Version 3 (EWC V3.3)** | ESPEC’s third-generation embedded chamber monitoring and operation system, consisting of x86 embedded computer hardware, a GNU/Linux operating system, and Web Controller software. It supports chambers equipped with P300, SCP220, ES102, Watlow F4 or F4T, and Qualmark T-Series controllers. The last release of this version was V3.3.17. The terms EWC V3.3 or V3 will be used in this manual. | 
| **ESPEC Web Controller Version 4.1 (EWC V4.1)** | ESPEC’s next-generation Web Controller platform, developed from EWC V3.3 with user-interface improvements and expanded system capabilities to support the software-based GL  Controller. It provides local chamber operation through the EWC V4.1 HMI, where provided, and remote operation through the Web-based UI. EWC V4.1 was later expanded to accommodate the legacy controllers supported by EWC V3.3. In a GL Controller System, the GL control software runs on the EWC V4.1 and communicates with the GL I/O board through the EWC V4.1 hardware’s I/O ports. With a non-GL controller, the EWC V4.1 operates as a separate system and communicates with the controller through an external serial or Ethernet TCP/IP connection. |
| **GL Controller** |ESPEC’s flagship chamber controller, consisting of GL control software and separate physical GL I/O board. GL is a software-based programmable logic controller (PLC) implemented using the CODESYS runtime. The software runs on the EWC V4.1 and controls the chamber through the GL I/O board, which communicate with the software through the EWC V4.1 hardware’s I/O ports. In short, GL Controller is GL software and GL I/O board. | 
| **GL Controller System** (**GL Chamber**) | Complete environmental test chamber with a GL Controller, EWC V4.1, and a dedicated HMI for local operation; remote access is provided through the Web-based UI when the chamber is connected to a network. |
| **X Controller System (X Chamber)** | A naming convention used in this manual for a P300, SCP220, ES102, Watlow F4, or Watlow F4T chamber equipped with EWC V4.1. The letter X is replaced with the controller name; for example, P300 Controller System, SCP220 Controller System, or Watlow F4T Controller System. These systems do not include a EWC V4.1 HMI mounted on the chamber. The chamber may instead have the controller’s own HMI, where provided. The EWC V4.1 UI is normally accessed remotely through a Web browser, although it can be displayed locally on a monitor connected directly to the EWC V4.1's HDMI port. In this manual, X Controller System does not refer to a GL or T/EXT Controller System. |
| **EWC V4.1 User Interface (EWC V4.1 UI)** | The software interface provided by the EWC V4.1 for monitoring, configuring, and operating the chamber. On a GL or T/EXT chamber, the EWC V4.1 UI is displayed locally on the EWC V4.1 HMI and can also be accessed remotely through a Web browser as the Web-based UI. On a chamber without a EWC V4.1 HMI, the EWC V4.1 UI can be accessed through a Web browser or displayed locally on a touchscreen or conventional monitor connected directly to the EWC V4.1's HDMI port. An example of the EWC V4.1 UI is shown in Section 1.4.1. |
| **EWC V4.1 HMI (HMI)**   | The dedicated 10-inch touchscreen mounted on a GL or T/EXT chamber. It displays the EWC V4.1 UI for local chamber monitoring, configuration, and operation. The EWC V4.1 HMI is distinct from the controller-specific HMI mounted on other chambers, such as the HMI supplied with the P300 controller. In short, EWC V4.1 HMI displays the EWC V4.1 UI. Unless otherwise specified, HMI refers to the EWC V4.1 HMI. |
| **Web-based UI (Web display)**  | EWC V4.1 allows authorized users to access its user interface remotely through a Web browser using the system’s IP address or hostname. This browser-accessed interface is referred to as the Web-based UI. |
| **Controller HMI**  |The controller-specific touchscreen mounted on a non-GL chamber, such as the touchscreen provided with the P300 controller. It displays the controller’s own user interface for local monitoring, configuration, and operation of the chamber. Unlike the EWC V4.1 HMI, which displays the EWC V4.1 UI, the Controller HMI displays the user interface of the chamber controller. In short, Controller HMI displays the chamber controller’s own UI. |
| **Standalone system** | A configuration in which the chamber is operated locally through the EWC V4.1 HMI without a network connection. |
| **Networked system** | A configuration in which the chamber is connected to a network and can be accessed through a Web browser. |
| **Setup** | The Setup button on the Menu Bar opens the Setup menu and provides access to its submenus for system-wide configuration. |
| **System Menu button** | The button in the Status Bar represented by an icon with three horizontal lines. Selecting it opens the System Menu. |
| **System Menu** | The drop-down menu opened by the System Menu button. It provides access to system menus and submenus, including additional items not available through the Setup menu. | 
| **admin** | The username for the EWC V4.1 administrator account. |
| **localhost account** | A special user account for operating the EWC V4.1 locally through the EWC V4.1 HMI or another display connected directly to the EWC V4.1's HDMI port. |
| **TCP/IP** | Transmission Control Protocol/Internet Protocol is a set of communication protocols used to transmit data between devices over a network, including a local network or the Internet.  | 
| **DHCP (Dynamic Host Configuration Protocol)** | A network service that automatically assigns the GL controller an IP address and other network settings, eliminating the need for manual network configuration. |
| **Fallback IP** | A preconfigured IP address used by the EWC V4.1 when an address cannot be obtained through DHCP. The default fallback IP address is 192.168.0.83. |
| **LAN (Local Area Network)** | A computer network that connects devices within a limited geographical area, such as a home, office, school, or building, allowing them to communicate and share resources. | 
| **WAN (Wide Area Network)** | A computer network that connects devices or smaller networks across a large geographical area, such as cities, countries, or the entire world. The internet is the largest example of a WAN.  | 
| **Profile (Program)** | A stored sequence of steps that defines chamber operation during a test. Each step specifies operating parameters such as duration, temperature, humidity, ramp rate, and control actions. The terms profile and program are used interchangeably in this manual. | 
| **Home page (Overview page)** | The main overview screen of the EWC V4.1 UI. It is displayed on the HMI after the EWC V4.1 completes startup and is the initial screen presented when the EWC V4.1 UI is accessed through a Web browser. It is also called the Overview page in this manual. |
| **SMB (Server Message Block)** | A network file-sharing protocol that allows computers and other devices to access shared files and folders on a network. The EWC V4.1 uses SMB as a client to copy logged data automatically to a shared folder hosted by a Microsoft Windows computer or Samba server. |
| **Samba** | A software implementation of the SMB protocol commonly used on GNU/Linux and other Unix-like systems. A Samba server can provide a shared network folder to which the EWC V4.1 copies logged data. |
| **RS-232C (RS-232)** | A standard for point-to-point serial communication between devices. RS-232C designates revision C of the RS-232 standard published by the Electronic Industries Association (EIA). In this manual, **RS-232C**, **RS-232**, and **RS232** refer to the same serial communication interface. |

# 2 Function Overview

This chapter provides an overview of the EWC V4.1 functions and operating options available for the supported chamber controller systems. It describes standalone and networked operation, how the EWC V4.1 interfaces with each supported controller, and how the available functions may vary according to the controller type and chamber configuration.

## 2.1 EWC V4.1 and Chamber Configurations

### 2.1.1 GL Chamber 

The GL chamber (GL Controller System) can operate either independently or as part of a network. The following table lists the advantages of each configuration in separate columns.

| Standalone System | Networked System |
|---|---|
| No network connection is required. | The GL Controller System can connect to a DHCP, static, or private network. |
| The system can operate in complete isolation. | Only authorized users on the network can remotely access and operate the GL chamber. |
| The EWC V4.1 HMI provides complete local control and operation of the GL chamber. | Any supported device on the network running a Web browser can access the Web-based UI. |
| Firmware updates and upgrades can be installed through the external USB port. | Firmware updates can be obtained through the Mender.io cloud service when Internet access is available. |

By default, the GL Controller System operates in standalone mode. The dedicated HMI of the EWC V4.1 (i.e., EWC V4.1 HMI) provides complete control and operation of the instrumentation, as shown in the following diagram.

![GL Controller as a standalone system](https://espec.com/ewcimg/german/figures/S2_1_1-gl-hmi-de002a.png)

When the GL Controller System is connected to a network, the GL chamber can be operated remotely through the Web-based UI (Web display). Authorized users can access the EWC V4.1 UI from a PC running a Web browser to monitor and operate the chamber remotely.

Refer to Section 2.10 for instructions on enabling access to the EWC V4.1 through a Web browser on the local network. Chapter 8 provides additional information about network operation, access, and configuration.

The following figure shows the EWC V4.1 UI accessed through the Google Chrome Web browser using the EWC V4.1’s IP address.

![GL controller as a networked system](https://espec.com/ewcimg/german/figures/S2_1_1-gl-chamber-network-de002a.png)  

### 2.1.2 T/EXT Chamber 

A T/EXT chamber (T/EXT Controller System), as defined in Section 1.6, includes a separate chamber controller and EWC V4.1. The EWC V4.1 communicates with the chamber controller through an Ethernet TCP/IP connection and provides the EWC V4.1 UI for monitoring and operating the chamber.

By default, the T/EXT chamber operates as a standalone system. In this configuration, the chamber is monitored and operated locally through the EWC V4.1 HMI mounted on the chamber, as shown in the following figure.

![T/EXT chamber with EWC V4.1 and its touchscreen](https://espec.com/ewcimg/german/figures/S2_1_2-EXT-chamber-standalone-de001.png)

When connected to a network, the T/EXT chamber can also be monitored and operated remotely through the Web-based UI. Authorized users can access the Web-based UI from a PC or other supported device running a Web browser.

![T/EXT with ESPEC Web Controller as a networked system](https://espec.com/ewcimg/german/figures/S2_1_1-ext-web-mobile-ui-de001a.png)

Refer to Section 2.10 for instructions on accessing the EWC V4.1 through a Web browser on the local network. Refer to the table in Section 2.1.1 for the advantages of standalone and networked operation. Chapter 8 provides additional information about network operation, access, and configuration.

### 2.1.3 Chambers with P300, SCP220, ES102, and Watlow F4/F4T

On chambers equipped with a P300, SCP220, ES102, or Watlow F4/F4T controller, the EWC V4.1 operates as a separate system and communicates with the chamber controller through a supported serial or Ethernet TCP/IP connection. The chamber controller performs the underlying chamber-control functions, while the EWC V4.1 provides a unified user interface for monitoring and operating the chamber.

The supported communication interface and connection method vary by controller, as summarized in the following table.

| Controller | Controller interface | Connection to the EWC V4.1 |
|------|----------|-------------------------|
| P300 | RS-422; RS-232/RS-485 | Direct serial connection or connection through an appropriate USB-to-serial converter |
| SCP220, ES102, Watlow F4 | RS-232 | Direct serial connection or connection through a USB-to-RS-232 converter |
| Watlow F4T | Modbus TCP/IP; Modbus RTU over RS-232 | Ethernet connection, direct serial connection, or conenction through a USB-to-RS-232 converter |

The connection between the EWC V4.1 and the chamber controller is independent of the network connection used to access the EWC V4.1. When the EWC V4.1 is connected to a local network, authorized users can access the Web-based UI from a PC or other supported device running a Web browser, as shown in the following diagram.

![Network connection on a DHCP setup](https://espec.com/ewcimg/german/figures/S2_1_1-chamber-on-network-de001a.png)

Refer to Section 2.10 for instructions on accessing the EWC V4.1 through a Web browser on the local network. Chapter 8 provides additional information about network operation, access, and configuration.

## 2.2 Organization of the EWC V4.1 User Interface

The EWC V4.1 provides multiple methods for accomplishing the same task. This design gives operators the flexibility to choose alternative or shortcut paths, enabling them to move to the next or a different task without completing every intermediate procedural step. The following table summarizes the organization of the instrumentation screens and user interface.

| Menu   | Description                               |
|--------|-------------------------------------------|
| **Home** | Displays the main overview screen (Home page), including the chamber operating status and navigation buttons. |
| **Operation Mode** | **Constant Run:** Start, Stop. <br> **Program Run:** Start, Pause, Step, Stop |
| **Monitor** | Temperature/Humidity, Details, Program, External Output, Trend Graph |
| **Set Mode** | **Constant Setup (Nos. 1, 2, and 3):** Equipment Control Options, Refrigeration, Time Signals, Others. <br> **Program Setup:** New PRGM, Import, Export, Copy, Move/Swap, Rename, Edit, Preview, Delete |
| **Setup** | Set Timers, Set Sampling, Set Protection, Set Defrost, Set Time Meters, Data Download, Firmware History, Alarm/Operation History, ROM/Firmware Information, Configuration, Set Back Trace, Accessory |

Configuration under **Setup** has its own submenu with extensive options as listed below. Details of these features are discussed in Chapter 7 (_Configuration Menu_). 

| Submenu | Description |
|----------|-------------------------------------------|
| **Configuration**  | Set Communication, Operation Process, Control Attainment Range, Time Signal Names, Display Setup, Set Language, Set Sound, Macros, Set Date/Time, Users (Register User Password), Sensor Offset (Calibration), Set Chamber Details, Set Option, Email, Service | 

**_Note:_** The **Macros** submenu under **Configuration** is intentionally disabled on the HMI and therefore appears grayed out. Macro functionality is available only remotely through the Web-based UI. Refer to Section 7.15 for details.

## 2.3 Operating Panel

On a GL Chamber or a T/EXT Chamber, the EWC V4.1 operating panel is the 10-inch touchscreen HMI that provides the user interface (UI) for chamber control and operation.

![EWC V4.1 Operation panel on GL Controller](https://espec.com/ewcimg/german/figures/S2_3-op-panel-001.png)

On chambers equipped with one of the controllers described in Section 2.1.3, the EWC V4.1 operating panel is the Web-based UI accessed over the network through a Web browser using the EWC V4.1’s IP address or hostname. The following figures show the EWC V4.1 Web-based UI for Watlow F4T and SCP220 chambers, respectively.

![EWC V4.1 Web-base UI for Watlow F4T](https://espec.com/ewcimg/german/figures/S2_3-f4t-const-mode-001.png)

![EWC V4.1 Web-base UI for ESPEC SCP220](https://espec.com/ewcimg/german/figures/S2_3-scp220-stdby-mode-002.png)

Whether accessed through a Web browser or on the HMI, the EWC V4.1 UI has the same layout. It consists of three major components: (1) Menu Bar, (2) Status Bar, and (3) Standard Display Area. The Operation Mode page shown in the following figure illustrates these components. On the HMI, users operate the UI by gently touching the available onscreen elements.

![Components of Operation panel](https://espec.com/ewcimg/german/figures/S2_3-panel-std-display-001a.png)

| No.    |Name               | Description             |
|---|------------------|---------------------------------------------------|
| 1 | Menu Bar | Provides access to commonly used system operation menus. |
| 2 | Status Bar | Displays system information, alarms, the current operating mode, date/time, and user login status. It also provides access to the system menu and accessories. |
| 3 | Standard Display | Displays detailed information, controls, and configuration options for the selected menu. |

The UI layout includes the Menu Bar along the left side and the Status Bar across the top, both of which remain fixed during operation. On the HMI, the touchscreen provides interactive control. When text or numeric input is required, a floating keyboard or keypad automatically appears over the lower portion of the screen. On a Web display, users navigate and select items with the mouse and enter text or numeric values using the computer keyboard.

**CAUTION:** When operating the HMI on a GL Controller System or T/EXT chamber, use only your fingers on the touchscreen. Never use hard or sharp objects, as they may damage the screen.

**_Note:_** Throughout the remainder of this chapter, the GL Controller System HMI is used for illustration. Except for controller-specific naming, the information applies equally to the Web-based UI for the controller installed in your chamber.

### 2.3.1 EWC V4.1 Home Page 

The EWC V4.1 Home page is the first screen displayed on the HMI after the system has started and is ready for operation. By default, the EWC V4.1 system automatically logs in using the localhost account, allowing the chamber to be operated locally. When the EWC V4.1 is accessed remotely over a network through a Web browser, the user must log in before operating the chamber.

**_Note:_** The localhost account is available only on the HMI or on a local monitor connected directly to the EWC V4.1 hardware video port.

![Home page of GL Controller](https://espec.com/ewcimg/german/figures/S2_3_1-home-page-001a.png)

| No. |Name               | Description                                   |
|---|------------------|---------------------------------------------------|
| 1 | Menu Bar | Provides access to commonly used operation menus of the EWC V4.1. |
| 2 | Status Bar | Displays system information, alarms, the current operating mode, date/time, and user login status. It also provides access to the system menu and accessories, such as Screenshot, Set Timers, and Network Monitor. |
| 3 | Menu buttons | Provides quick access to commonly used operation menus available in the Menu Bar. These buttons are available only on the Home page. |
| 4 | Operation buttons | Provides controls to start or stop Constant mode and to start, pause, or stop Program mode. |
| 5 | Set buttons | Provides quick access to settings for user login protection, date/time, and language selection. |
| 6 | Secondary buttons | Provides secondary controls for the selected menu. The Edit button (pen icon) allows the user to customize the layout by replacing any of the four Menu buttons with a button from another menu. |
| 7 | Standard Display | Displays detailed information, controls, and settings for the selected menu. |

### 2.3.2 Operation Mode 

The Operation Mode page contains four groups of components in the Standard Display. The following table describes their functions.

![Features of Operation Mode](https://espec.com/ewcimg/german/figures/S2_3_2-op-mode-001a.png)

| No.| Name             | Description  |
|---|------------------|---------------------------------------------------|
| 1 | Operation buttons | Provides controls to start, stop, or pause Constant or Program mode operation. |
| 2 | Constant Run | Allows Constant 1, 2, or 3 to be selected for Constant mode operation. |
| 3 | Program Run | Allows a profile to be selected from the program list for Program mode operation. |
| 4 | Paging buttons | Moves up or down through the program list by row or page, or jumps to the last page. |

### 2.3.3 Monitor 

The Monitor page provides six submenus for monitoring and control: Monitor 1, Monitor 2, Monitor 3, Details, Program, and Trend Graph. For example, refer to Section 4.9 for details on monitoring during Constant operation.

![GL system monitor page](https://espec.com/ewcimg/german/figures/S2_3_3-monitor-001a.png)

| No.| Name             | Description  |
|---|------------------|---------------------------------------------------|
| 1 | Monitor Submenus | Provides access to separate submenus for monitoring, control, and operation. |
| 2 | Display Area | Displays the temperature and humidity set points and process values. When equipment control is stopped or set to OFF, “OFF” is displayed. If a temperature or humidity process value is abnormal, or humidity control is set to OFF,``---'' is displayed. |

### 2.3.4 Set Mode 

The Set Mode page allows the operator to configure constant mode options and to manage programming profiles. Refer to Chapters 4 and 5 for further details. 

![Set Mode page](https://espec.com/ewcimg/german/figures/S2_3_4-set-mode-001a.png)

| No. | Name         | Description |
|---|------------------|---------------------------------------------------|
| 1 | Constant Set Mode | Displays the available Constant mode options. Constant 1, 2, or 3 can be selected for configuration. |
| 2 | Program Set Mode | Displays the profiles in the program list and provides tools to import, export, edit, copy, move or relocate, view, rename, and delete profiles. |
| 3 | Paging buttons | Moves up or down through the program list by row or page, or jumps to the last page. |

### 2.3.5 Setup 

The Setup page provides access to twelve submenus for configuring GL Chamber settings and additional functions. To prevent unauthorized changes, the owner or system administrator of the chamber should configure user permissions so that only authorized users can access these submenus and modify their settings. Refer to Chapter 6 for details on user policies and access privileges.

![The Setup page](https://espec.com/ewcimg/german/figures/S2_3_5-setup-001a.png)

| No. | Name         | Description  |
|---|------------------|---------------------------------------------------|
| 1 | Set Timers | Schedules the start or stop of an operation. |
| 2 | Set Sampling | Configures sampling and data-logging settings. |
| 3 | Set Protection | Enables or disables HMI automatic login and remote access options. |
| 4 | Set Defrost | Currently unavailable for this model. |
| 5 | Set Time Meters | Displays operating-time meters for hardware components and devices installed in the chamber. |
| 6 | Data Download | Backs up logged data to remote storage using Samba. |
| 7 | Firmware | Displays the system firmware update history. |
| 8 | Alarm/Operation | Displays alarm and operation history. |
| 9 | ROM/Firmware Info | Displays current ROM and firmware information. |
| 10 | Configuration | Provides access to system-wide configuration settings. |
| 11 | Set Back Trace | Provides downloadable alarm-condition data for analysis. |
| 12 | Accessory | Displays system runtime information and provides options for the HMI screensaver, controller power, system reboot, and service restart. |

The Setup Menu and its submenus can be accessed from the Menu Bar or by selecting the System Menu button in the Status Bar, as shown below.

**_Procedure_**:

1. Select the System Menu button (1) in the Status Bar to open the system menu. Verify that the floating keyboard is enabled. A diagonal bar over the keyboard icon indicates that it is disabled.
2. If the floating keyboard is disabled, select the Keyboard button (2) to enable it.
3. Select Setup (3) to open the list of Setup submenus.

    ![System menu via the Menu button](https://espec.com/ewcimg/german/figures/S2_3_5-system-menu-001a.png)

**_Note:_** The System Menu via the System Menu button lists **Configuration** and **User** as separate menus for their quick access. This option provides a shortcut to administer the system, such as adding new user accounts or performing a system-wide configuration.  

## 2.4 Operating Panel: Elements and Controls

### 2.4.1 Menu and Common Operation Buttons

The Menu Bar, the menu buttons on the Home page, and the System Menu provide access to chamber operating controls and system functions for the GL Controller System and chambers equipped with EWC V4.1 and other supported controllers. To open the System Menu, select the System Menu button on the Status Bar. The numbered callouts in the figure identify the common interface controls described below.

![Menu Bar, Menu buttons and Secondary buttons](https://espec.com/ewcimg/german/figures/S2_4_1-common-menu-ops-de001a.png)

| No.  | Name |  Function |
|----|--------|------------------------|
| 1  | **Menu Bar** | Provides access to the main operation and configuration menus. **Home** opens the main overview page of the EWC V4.1 UI. **Operation Mode** provides controls for starting or stopping Constant or Program mode operation. **Monitor** displays detailed information about chamber operating conditions. **Set Mode** allows the operator to configure Constant mode settings and create or modify program profiles. **Setup** provides access to system-wide configuration settings. |
| 2  | **Menu buttons** | Displayed only on the Home page, these four buttons provide quick access to menus also available through the Menu Bar. |
| 3  | **Secondary buttons** | Provide navigation and task-specific actions, such as Back, Cancel, Create, Import, and Edit. The Edit button allows the operator to customize the components displayed on the Home page and Monitor pages 1 and 2. |
| 4  | **Operation buttons** | Provide quick access to controls for starting or stopping Constant mode operation and starting, pausing, or stopping a program profile in Program mode. |
| 5  | **Setting buttons** | Provide quick access to date/time, language, and user settings. | 
| 6  | **System Menu button** | Opens the System Menu, which provides access to additional functions and submenus not available through the other interface menus. | 

### 2.4.2 Status Bar

The UI includes a Menu Bar along the left side and a Status Bar across the top. The following figures show these interface elements on the HMI and Web display. The accompanying table describes the numbered items called out in the figures.

![Task bar showing common operation buttons and components](https://espec.com/ewcimg/german/figures/S2_4_2-hmi-web-status-bar-de001.png)

| No.| Name        | Description   |
|---|--------------|---------------------------------------------------|
| 1  | Home        | Opens the Home page, which provides an overview of EWC V4.1 and the current chamber operating status. This page appears on the HMI after system startup and serves as the landing page when EWC V4.1 is accessed through a Web browser.  |
| 2  | Alarm       | Alarm notifications and a list of alarm issues |
| 3  | Information    | Displays information of chamber operation history |
| 4  | Operating Mode |  Displays the current operating mode. Select to open the Operation Mode page. On the HMI: Select and hold for 2 seconds to capture a screenshot of the current display. A USB storage device must be connected to save the screenshot.   |
| 5  | Date/Time      | Displays current date and time; select and hold to access **Set Timers**  | 
| 6  | Login Status   | Displays the current login status. A diagonal bar across the person icon indicates that no user is logged in. Refer to Section 2.6 for login instructions. |
| 7  | System Menu button  | Opens the complete list of system menus and submenus for system operation.  |
| 8  | Hostname | Displays the EWC V4.1 hostname. On the Web-based UI only: Select to open the Network Display page, which lists EWC V4.1 systems and their associated chambers connected to the local network. | 

### 2.4.3 Standard Display 

Contents associated with each menu in the Menu Bar are displayed in the standard display area. The selected menu is highlighted and marked by the left vertical bar to indicate its active status. Each menu has different display contents associated with their features and control options.  Two menus (**Home** and **Monitor**) are selected for illustration as follows. 

**Home** page and Standard Display: 

![Home: Display area and activate menu](https://espec.com/ewcimg/german/figures/S2_4_3-standard-dsiplay-de001.png )

Refer to Section 2.3.1 for details on the separate elements in the standard display area of the **Home** page. 

**Monitor** page and Standard Display: 

![Monitor: Display area and activate menu](https://espec.com/ewcimg/german/figures/S2_4_3-monitor-page-de001.png)

Refer to Section 2.3.3 for details on the separate elements in the standard display area of the **Monitor** page. 

### 2.4.4 Floating Keyboard

***Note:*** This section applies only to the GL and T/EXT controller systems, where operation is performed through the HMI.

The floating keyboard is an on-screen input tool used to enter login credentials, create or edit user accounts, and configure system settings. It can be enabled or disabled from the system menu opened by the Menu button in the Status Bar. By default, the floating keyboard and keypad are disabled when the chamber is powered on. They must be enabled before users can enter login credentials or other text and numeric values.

  
![Floating keyboard](https://espec.com/ewcimg/german/figures/S2_4_4-keyboard-de001.png)


| No. | Name         | Description  |
|---|------------------|---------------------------------------------------|
| 1   | Input Field  | Use this input field to enter alpha-numeric values  |
| 2   | Apply button | Apply input values                |
| 3   | Close button | Close keyboard after submission or cancel input   |
| 4   | Backspace    | Deletes one character to its left each time the key is selected |
| 5   | CLR          | Clears all characters in the input field |

The following procedure illustrates how to enable (or disable) the floating keyboard, which in turn also enables (or disables) the keypad for chamber operation. 

**_Procedure_**:

* Select the Menu button(1) on the status bar. Under the system menu, verify that the floating keyboard is enabled. A diagonal bar over the keyboard icon indicates that it is disabled. Select the keyboard icon (2) to enable it, then select the right-angle icon (3) to close the system menu. 

    ![Enable the floating keyboard and keypad](https://espec.com/ewcimg/german/figures/S2_4_4-status-bar-sys-meu-de001.png)


### 2.4.5 Floating Keypad

***Note:*** This section applies only to the GL and T/EXT controller systems, where operation is performed through the HMI.

The floating keypad is a numeric input device used to enter parameter values. It is enabled or disabled together with the floating keyboard (see Section 2.4.4). When the floating keyboard is disabled, the keypad is also disabled. To use the keypad, first enable the floating keyboard.

![Floating keypad](https://espec.com/ewcimg/german/figures/S2_4_5-keypad-de001a.png)

| No.  | Name          | Description |
|---|------------------|---------------------------------------------------|
| 1    | Input Field   | Use this input field to enter numerical values for the input parameter |
| 2    | Value Range   | Displays available and permissible range of input values                |
| 3    | Apply button  | Apply input values                       |
| 4    | Close button  | Close keypad after submission or cancel input     |
| 5    | Backspace | Deletes one character to its left each time the key is selected | 
| 6    | CLR           | Clears all numerical values in the input field   |

## 2.5 Turning the Power ON/OFF 

The main power switch supplies power to the GL Controller System, including the GL Controller, EWC V4.1, HMI, and chamber hardware. The same arrangement applies to chambers equipped with EWC V4.1 and other supported controllers.

### 2.5.1 Turning On the Power 

Turn on the GL Controller System by performing the following procedure. 

**_Procedure_**:

1. Turn on the circuit breaker of the instrumentation by setting the main power breaker in the ON position. 
2. The GL Controller System starts. Within in a minute, the HMI display comes on. The GL Controller System automatically logs the default user in for operation. 

    ![GL Controller System touch-screen display](https://espec.com/ewcimg/german/figures/S2_5_1-home-page-001.png)

3. The system is ready for operation. 

### 2.5.2 Turning Off the Power 

Turning off the GL Controller System requires the opposite procedure of the previous section, namely by setting the main power breaker (on the back of the chamber) in the OFF position.

## 2.6 User Accounts, System Menu and Login Status

After the main power breaker is set to ON, the HMI display turns on within approximately one minute. The EWC V4.1 then logs in automatically with the localhost account (defined in Section 1.6). When the Status Bar appears as shown below, the GL Controller System is ready for operation. To enter parameters during operation, the operator must open the system menu indicated by the arrow and enable the floating keyboard/keypad. 

![Login status on HMI; GL system is ready for operation.](https://espec.com/ewcimg/german/figures/S2_6-hmi-login-status-de001.png)

If the EWC V4.1 is accessed remotely through a Web browser, the user must log in before operating the chamber, as shown in the figure. The floating keyboard/keypad can be enabled for on-screen input. Alternatively, the user can operate the chamber with the mouse and keyboard connected to the computer running the Web browser.

![Login status on Web display; GL system is ready for operation.](https://espec.com/ewcimg/german/figures/S2_6-web-login-status-de001.png)

### 2.6.1 System Menu

The system menu provides full access to the system operation and configuration menus. When operating from the HMI, the floating keyboard/keypad can be enabled from this menu for login and data entry.

![System Menu](https://espec.com/ewcimg/german/figures/S2_6_1-system-menu-de001a.png)

| No.| Name             | Description  |
|---|------------------|---------------------------------------------------|
| 1 | Show/Hide button | Closes the system menu when the right-arrow button is selected. |
| 2 | Keyboard | Enables or disables the floating keyboard/keypad. A diagonal bar over the icon indicates that it is disabled. The keyboard/keypad must be enabled to enter information through the HMI. |
| 3 | Home | Opens the EWC V4.1 Home page. When highlighted, it indicates that the Home page is active in the Standard Display. |
| 4 | Notification | Displays system notifications, including alarms, errors, and information messages. |
| 5 | Main Menu | Provides access to the same operation menus available from the Menu Bar or the Menu buttons on the home page |
| 6 | HASS Test Interface | Provides quick access to test operations for HASS T/EXT chambers. **_Note:_** This menu appears in the system menu on all chamber models but is applicable only to HASS T/EXT chambers. Because some screenshots were captured before this feature was added, the menu may not appear in all figures in this manual. |
| 7 | Configuration | Provides quick access to the Configuration submenu under **Setup**, which contains commonly used system configuration options. |
| 8 | User | Opens the user login prompt, which can also be accessed through the user icon in the Status Bar. |
| 9 | About/License Terms | Provides access to EWC V4.1 software information and its version number, terms of service to end-users, online manual, ESPEC software support and download options. |

**_Note:_** The appearance of the system menu depends on the page currently displayed in the EWC V4.1 UI. When the system menu is opened, the button corresponding to the active menu is highlighted. In the figure above, the system menu is opened from the Home page; therefore, the Home button is highlighted. The following figures show the system menu opened from the Monitor and Setup pages, respectively.

**System menu** accessed from within the Monitor page 

![System menu accessed from under the Monitor menu](https://espec.com/ewcimg/german/figures/S2_6_1-system-menu-mon-de001a.png)

**System menu** accessed from within the Setup page

![System menu accessed from under the Settings menu](https://espec.com/ewcimg/german/figures/S2_6_1-system-menu-setup-de001a.png)

### 2.6.2 Login Status and User Accounts

When an operator logs out of the GL Controller System through either the HMI or Web display, all chamber operating controls in the UI are locked. However, the chamber continues operating in its current mode. For example, if the operator starts Constant 2 and then logs out, the chamber continues operating in Constant 2, as shown below. Similarly, if the operator starts Profile 1 and then logs out, the chamber continues running the profile until all programmed steps are completed. During this time, the operating controls remain locked. A diagonal bar over the user icon in the Status Bar indicates that no user is logged in.

![GL Controller UI is locked out](https://espec.com/ewcimg/german/figures/S2_6_2-home-page-nologin-de001a.png)

| No. | Name | Description                |
|---|------------------|---------------------------------------------------|
| 1 | Login Status | A diagonal bar over the user icon indicates that no user is logged in through the current UI. |
| 2 | Home | Displays the EWC V4.1 Home page. Selecting a menu button opens the login dialog. |
| 3 | Operation Mode | When no user is logged in, the Constant and Program operation buttons are locked and grayed out. |
| 4 | Monitor | Displays the current chamber operating status, which remains viewable when no user is logged in. |
| 5 | Set Mode | When no user is logged in, the contents of Constant Setup and Program Setup remain viewable in read-only mode but cannot be modified. |
| 6 | Setup | When no user is logged in, only a limited number of submenus remain accessible; all others are locked. |
| 7 | Operation/Set buttons | These buttons are locked and grayed out when no user is logged in. |

Only authorized users can log in to the system and operate the chamber. Two user accounts, localhost and admin, are configured by default before the chamber is shipped. The following table summarizes these accounts, and the figure shows them in the Users (Register User Password) submenu. Refer to Section 7.4 for instructions on managing user accounts and assigning access privileges.

| User Name | Password | Description                            |
|--------|--------|-----------------------------------|
| localhost | — | Uses a system-managed password that is stored securely and is not accessible or entered by users. This account provides local access through the HMI or a monitor connected directly to the EWC V4.1. |
| admin | admin | An administrative account with full privileges to control the chamber and manage users and system-wide configuration settings. |

![Default User Account page in Web-based UI](https://espec.com/ewcimg/german/figures/S2_6_2-user-reg-page-de001.png)

**_Note:_** To protect the EWC V4.1 and chamber, the default admin password must be changed to a strong, unique password.

The localhost account uses a system-managed password and is logged in automatically; therefore, an em dash appears in the Password column. If an operator logs out of this account on the HMI, refer to Section 2.6.3 for instructions on logging back in.  

### 2.6.3 Logging In Through the HMI

After logging out of the localhost account on the HMI, you can log back in using either of the following options:

1. Select **Auto Login** to return to the localhost account. 

2. Enter the credentials for an existing user account, such as the
   administrator account. The default administrator credentials are provided in the preceding table.

The following procedure describes how to log in to an existing user account on the Home page:

![Home page of GL Controller System](https://espec.com/ewcimg/german/figures/S2_6_3-no-user-login-de001.png)


**_Procedure_**: Logging back in to the localhost account.  

1. Select the User button in the Status Bar (see arrow).

    ![Access the Login Option](https://espec.com/ewcimg/german/figures/S2_6_3-step1-logging-in-de001a.png)

2. Select Auto Login (see arrow) to log back in to the localhost user account. If the Auto Login button is unavailable, the HMI Automatic Login option on the Set Protection page has been disabled. Follow the next procedure to log in to the administrator account. After logging in as the administrator, you can enable the HMI Automatic Login option.

    ![Selecting the Auto Login option](https://espec.com/ewcimg/german/figures/S2_6_3-step2-auto-login-de001a.png)

3. After logging the localhost user back in, the Home page is displayed. 
 
    ![Home page of the GL Controller System](https://espec.com/ewcimg/german/figures/S2_6_3-step3-logged-in-de001.png)


**_Procedure_**: Logging in to the administrator's account. 

1. Select the Menu button in the Status Bar (see arrow).

    ![Access the system menu](https://espec.com/ewcimg/german/figures/S2_6_3-procd2-step1-admin-login-de001a.png)

2. Verify that the floating keyboard/keypad is enabled. If a diagonal bar appears over the keyboard icon, select the Keyboard button to enable it (see arrow). Once the keyboard/keypad is enabled, select **User** to open the login prompt (see arrow).  

    ![Enable the keyboard and log in via the User login prompt](https://espec.com/ewcimg/german/figures/S2_6_3-procd2-step2-admin-login-de001a.png)

3. Select the User Name field under the Please Login prompt (see arrow), the keyboard will appear at the bottom; enter **admin** in the User Name field on the keyboard (see arrow) and select the check-mark button (see arrow). Repeat the process for the password. **_Note:_** To cancel login, select the X button at any time while entering the user name or password. 
 
    ![Log in using the admin user account](https://espec.com/ewcimg/german/figures/S2_6_3-procd2-step3-admin-login-de001a.png)

4. Select **Submit** to log in. **_Note:_** When the admin username is entered, the Admin Account Recovery button appears below the password field. Use this button to reset the admin password if it is forgotten or compromised. Refer to Section 2.11.2 for details.   

    ![Select Submit to log in](https://espec.com/ewcimg/german/figures/S2_6_3-procd2-step4-admin-login-de002a.png)

5. Verify that the admin account is logged in. The system is now ready for operation.

    ![Successful login; system is ready for operation](https://espec.com/ewcimg/german/figures/S2_6_3-procd2-step5-admin-login-de001.png)


**Note:** This procedure applies to all existing user accounts except the localhost account. To return to the localhost account, select **Auto Login**, which is available only through the HMI. Refer to Section 7.4 for information about managing user accounts.

### 2.6.4 Remote Access: How to Log in via Web-based UI 

This section explains how to log in remotely to the EWC V4.1 with the **admin** account through a Web browser. The default **admin** login credentials are provided in Section 2.6.2.

**_Note:_** Logging in via a Web browser (for remote access), the keyboard and mouse of the PC on which the browser was launched can be used to enter the admin credentials. No need to enable the on-screen keyboard as described in Section 2.6.3. 

**_Procedure_**:

1. Select the user icon on the Status Bar (see arrow).

    ![Access the user login dialog](https://espec.com/ewcimg/german/figures/S2_6_4-step1-admin-login-de001a.png)

2. Select the User Name field and enter **admin** (see arrow). Select the Password field and enter the password for **admin** (see arrow), then select Enter or select the Submit button to log in (see arrow).

    ![Entering the admin login credentials](https://espec.com/ewcimg/german/figures/S2_6_4-step2-admin-login-de001a.png)

3. The system is now ready for operation under the admin user account.

    ![Successful login; system is ready for operation](https://espec.com/ewcimg/german/figures/S2_6_4-step3-admin-login-de001.png)
    

## 2.7 Accessing EWC V4.1 Menus

The EWC V4.1 UI provides three ways to access chamber operating controls and system settings: the Menu Bar, the menu buttons on the Home page, and the System Menu. To open the System Menu, select the System Menu button on the Status Bar. The following figure illustrates these navigation methods, which are described in the following sections. Refer to Section 2.6.2 for details of these menus. 

![GL system menu; viewed from within the main Home page](https://espec.com/ewcimg/german/figures/S2_7-access-menus-de001a.png)

### 2.7.1 Menus via Menu Bar 

The Menu Bar remains fixed along the left side of the EWC V4.1 UI and is available from every page. It provides access to the four main operation and configuration menus. The Home button at the top of the Menu Bar returns the user to the Home page.

![System Menu via Menu Bar](https://espec.com/ewcimg/german/figures/S2_7_1-menu-bar-de001a.png)

### 2.7.2 Menus via Menu Buttons 

The four Menu buttons on the Home page provide access to the same main menus available from the Menu Bar. These buttons are available only on the Home page.

After a cold start—-that is, after the main power breaker is set to ON—-the EWC V4.1 displays the Home page when the system is ready for operation.

![System menu via menu buttons](https://espec.com/ewcimg/german/figures/S2_7_2-home-menu-buttons-de001a.png)

### 2.7.3 System Menu via the System Menu Button  

Selecting the System Menu button in the Status Bar opens a drop-down menu whose appearance depends on the page currently displayed in the EWC V4.1 UI, as described in Section 2.6.1. The button for the active page is highlighted.

The figures below show the System Menu as it appears when opened from the Home page and the Setup page.

![System menu via Menu button](https://espec.com/ewcimg/german/figures/S2_7_3-home-system-menu-de001a.png)

![System menu via Menu button](https://espec.com/ewcimg/german/figures/S2_7_3-setup-system-menu-de002a.png)

**_Note:_** The System Menu also provides access to the EWC V4.1 end-user license agreement and the installed firmware version. When accessing the EWC V4.1 UI through a web browser, authorized users can open the embedded operation manual in the browser’s PDF viewer or visit the ESPEC support website.

## 2.8 Setting Alarm Buzzer

The following procedure describes how to adjust the alarm volume and select a beep sound. Refer to Section 7.13 for details.


**_Procedure_**:

1. From the main Home page, select the System Menu button (1) in the Status Bar. Select **Configuration** (2), followed by **Set Sound** (3).

    ![Accessing sound setting options](https://espec.com/ewcimg/german/figures/S2_8-step1-system-menu-de001a.png)

2. Locate the alarm volume slider. By default, the alarm volume is set to the maximum level.

    ![Alarm beep level](https://espec.com/ewcimg/german/figures/S7_13-alarm-volume-options-de001.png)

3. Adjust the alarm volume using the slider (2). To mute the alarm, select the speaker icon (1) or move the slider to its minimum setting. Choose from the three available beep sounds (3). Use the Play button (4) to preview each sound before making your selection.

    ![Volume control and adjustment](https://espec.com/ewcimg/german/figures/S7_13-alarm-volume-setting-de001a.png)

4. Select the Save button (5) to save your changes. To discard your changes, select the Back button (6), then select Yes to confirm.

The following table describes the numbered callouts in the figure above.

| No. | Name | Description |
|---|------------------|---------------------------------------------------|
| 1   | On/Off button | Select the speaker icon to turn Off/On the volume.  |
| 2   | Slider Bar | Use the slider bar to adjust the volume level to a desired setting. |
| 3   | Sound Selection | Three beep sounds are available for selection. | 
| 4   | Play button | Use the Play button to preview each sound, then select the one you prefer. |
| 5   | Save | Select the **Save** button to save the setting. | 
| 6   | Back | Use the Back button to exit the current page.   |

| CAUTION |
|---------|
|**Keep the alarm sound enabled whenever possible to help ensure alarms are noticed promptly.**  <br><br> If the alarm sound is muted, alarms are indicated only by the blinking red operation lamp and the alarm screen. <br><br> **Adjust the alarm volume to suit the ambient noise level.** |

## 2.9 EWC V4.1 and Chamber Date/Time 

The EWC V4.1 and chamber are factory-configured for the Eastern Time (ET) zone (Michigan, U.S.A.), with UTC (Coordinated Universal Time) used as the reference for time-zone conversion. If the chamber is used in the Eastern Time zone, no date/time adjustment is required. For use in another time zone, refer to Section 7.2 for instructions on configuring and using the EWC V4.1 date/time settings.

## 2.10 Remote Access and Set Protection 

The **Set Protection** page allows the operator to enable or disable the HMI autologin to protect the system against unauthorized users. It also offers two remote-operation options when the EWC V4.1 is part of a local network, namely, (1) remote access via a Web browser on a PC or other web-based device on that local network, and (2) remote access via direct communication with GL Controller's native text commands through TCP/IP (Transmission Control Protocol that uses Internet Protocol) or serial interface. 

These two options are configurable on the HMI display, as shown in the following figure. 

![HMI and Remote Options on Set Protection page](https://espec.com/ewcimg/gwc/figures/GWC-Set-Protection-Page-001a.png)

| No. | Description    |
|-----|------------------------------------------------------------|
|   1 | HMI autologin can be enabled or disabled. Disabling autologin provides additional protection by requiring the user to log in.  |
|   2 | When **On** is select, it prevents users from making changes on the settings. |
|   3 | Remote communication through a TCP/IP or serial interface can be set to **Disabled**, **Monitor Only**, or **Monitor and Control**. **Disabled** blocks all remote communication. **Monitor Only** permits monitoring commands, while **Monitor and Control** permits both monitoring and set commands. |
|   4 | The EWC V4.1 can be accessed remotely through its Web-based UI using HTTP on port 80 or HTTPS on port 443. The default setting, HTTP/HTTPS, permits either protocol. HTTPS encrypts communication between the Web browser and the EWC V4.1; HTTP does not. |
|   5 | The EWC V4.1 supports file sharing through Samba and local network name resolution through Multicast DNS (mDNS). Each feature can be enabled or disabled using its Off/On button.  |

**_Note:_** The EWC V4.1 uses a self-signed certificate for HTTPS communication. Although the connection between the client device and the EWC V4.1 is encrypted, the certificate is not issued by a certificate authority (CA) trusted by the client device. Consequently, the Web browser displays a security warning because it cannot verify the certificate’s authenticity. This warning does not mean that the communication is unencrypted.

**_Note:_** Configuration options No. 1, 4 and 5 must be performed directly on the HMI. The following figure depicts the **Set Protection** page when accessed via a Web browser. 

![Set Protection on Web display](https://espec.com/ewcimg/gl/figures/3007255201-S6_5-set-protection-web-002.png)

The following sections describe how to enable or disable:

* Remote communication through a TCP/IP or serial interface
* Remote access to the EWC V4.1 through a Web browser on a PC or handheld device connected to the local network

For complete operation of the **Set Protection** page, refer to Section 6.5.      

### 2.10.1 Remote Communication Option

The remote communication option provides a direct connection between a client device and the controller. This connection allows the client device to communicate with the controller through its command-line interface, bypassing the EWC V4.1. TCP/IP is the default communication method because it offers greater speed and convenience than serial communication. Refer to Section 7.1.6 for instructions on communicating remotely with the controller using PuTTY, a terminal emulator.

**_Procedure_**: 

1. Log in as a user with administrative privileges. The localhost account can be used.
2. From the Home page, select **Set Protection (User Settings)** (see arrow).

    ![Accessing **Set Protection** settings option](https://espec.com/ewcimg/gl/figures/3119455434-SN2_10_1-set-protection-001.png)

    **_Note:_** If this button is unavailable, select **Setup** from the Menu Bar, and then select **Set Protection (User Settings)** (see arrow).

    ![Accessing **Set Protection** page from the Setup menu](https://espec.com/ewcimg/gl/figures/1571179245-SN2_10_1-step3-001a.png)

3. In the Remote TCP/IP Communication field, select **Monitor and Control** (see arrow).

    ![Enabling remote TCP/IP communication](https://espec.com/ewcimg/gl/figures/936457416-SN2_10_1-step4-001a.png)

**_Note:_** To enable a serial communication, select **Monitor and Control** in the Remote Serial Communication field. Communication becomes available immediately after the appropriate option is enabled. 

**_Note:_** Remote TCP/IP communication operates independently of the Web-browser remote access setting described in the next section. Therefore, it can be enabled and used regardless of the Web-browser remote access setting.  

### 2.10.2 Network Remote Access

The following procedure explains how to enable access to the EWC V4.1 over a local network. Once access is enabled, authorized users can remotely monitor and control the chamber from a PC or other compatible device using a Web browser.

**_Procedure_**: 

1. Confirm that the localhost account is active or that an administrator account is logged in.
2. Navigate to the Home page and select **Set Protection (User Settings)** (see arrow).

    ![Accessing **Set Protection** settings option](https://espec.com/ewcimg/gl/figures/3119455434-SN2_10_1-set-protection-001.png)

    **_Note:_** If Set Protection (User Settings) is not available on the Home page, select **Setup** in the Menu Bar, and then select **Set Protection (User Settings)** (see arrow).

    ![Accessing **Set Protection** page from the 
    Setup menu](https://espec.com/ewcimg/gl/figures/1571179245-SN2_10_1-step3-001a.png)

3. Select **HTTP/HTTPS Access** (see arrow), and then select **Yes** to confirm the change.

    ![Enabling local network remote access on GWC](https://espec.com/ewcimg/gl/figures/3200028559-SN2_10_2-step3-001a.png)

4. Allow the EWC V4.1 to reboot and apply the setting.

5. After the EWC V4.1 reboots, repeat Step 2 to confirm that HTTP/HTTPS Access is enabled.

6. To determine the IP address or hostname used by the EWC V4.1, refer to Section 7.1.4.

7. On a PC connected to the local network, open a supported Web browser and enter one of the following addresses in the address bar: 

    http://IP-address/ 

    or 

    http://hostname.local/ 

    Replace IP-address or hostname with the corresponding value obtained in Step 6.

The following figures show the EWC V4.1 UI accessed through Google Chrome using the EWC V4.1 IP address and hostname, respectively.

Access using the IP address:

![GL Controller on a Web browser](https://espec.com/ewcimg/gl/figures/2508351595-SN2_10_2-web-access-example1a.png)

Access using the hostname:

![GL Controller on a Web browser](https://espec.com/ewcimg/gl/figures/1183325582-SN2_10_2-web-access-example2a.png)

## 2.11 Account Recovery E-mail

The administrator account (username admin) provides access to important EWC V4.1 security and operational settings. When multiple user accounts exist, the administrator account must be protected against unauthorized access. If its password is forgotten or the account is compromised, the account recovery option can be used to reset the administrator password.

### 2.11.1 Set Account Recovery E-mail 

This section outlines steps to set up an e-mail account recovery. 

**_Procedure:_** 

**_Note:_** The following procedure outlines steps starting from a cold start of the GL chamber. If the GL system is already turned On, proceed to Step 2. 

1. Turn on the circuit breaker of the instrumentation by setting the main power breaker in the ON position (see Section 2.5.1).  

2. Log out of localhost by selecting the user localhost icon (see arrow) followed by the **Log Out** button (see arrow).

    ![Logging out of the localhost account](https://espec.com/ewcimg/gl/figures/4222829398-S2_11_1-step2-logout-localhost-001a.png)

3. Enable the floating keyboard; see Section 2.4.4. 

4. Log in to the admin account using admin credentials, followed by the **Submit** button (see arrow). Refer to Section 2.6.3 for details.  

    ![Logging in to admin account](https://espec.com/ewcimg/gl/figures/579487506-S2_11_1-step4-logging-into_admin-001a.png)

5. Select the Menu button in the status bar (see callout 1), select **Configuration** (see callout 2), followed by **Email** (see callout 3). _**Note:** Alternatively, select **Setup** in the main Home page or **Setup** in the Menu Bar, then select **Configuration**, followed by **Email**._ Our approach here is more direct.

    ![Accessing the Email setup page](https://espec.com/ewcimg/gl/figures/1911056020-S2_11_1-step5-system-menu-001ab.png)

6. To set up admin account recovery, enter your e-mail address in the **Account Recovery E-Mail** field (see top-right arrow). To set alarm alert via e-mail, enter the recipient e-mail address in the **Alarm Recipients** field (see bottom-right arrow). Additional recipient e-mails may be added using the **Add** button.    

    ![Entering e-mail address for admin account recovery](https://espec.com/ewcimg/gl/figures/3932164582-S2_11_1-step6-email-setting-001a.png)

7. If the GL system is connected the your main network which has access to the Internet, an e-mail test can be done by applying the e-mail button in the bottom of the Menu Bar (see arrow). If e-mail settings are all correct, apply the **Save** button to save the setting. **_Note:_** *To cancel the Email setup procedure, apply the back-arrow button in the Menu Bar.* 

8. Log out of the admin account.  

### 2.11.2 How to Recover Admin Account and Password

This section explains how to recover the admin account by resetting it to its factory-default settings. After the account is reset, assign it a new, secure password. To help prevent unauthorized account recovery, complete the e-mail configuration described in Section 2.11.1 beforehand. Once an e-mail address is configured and stored in the system, account recovery instructions are sent to that address.

**_Procedure:_** 

1. Follow Steps 1 through 3 in Section 2.11.1.
2. Enter the administrator username (admin), and then select Admin Account Recovery (see arrow).

    ![Accessing the account recovery page](https://espec.com/ewcimg/gl/figures/1890319025-S2_11_2-step2-001a.png) 

3. Use one of the following methods: 
   
   a. If you configured a recovery e-mail address as described in Section 2.11.1 and the EWC V4.1 is connected to a network with Internet access, select **Send Recovery E-Mail** (see callout 1). A recovery link is sent to the configured e-mail address. Open the e-mail, select the link, and follow the instructions to reset the admin account and set a new password.
   
   b. If you did not configure a recovery e-mail address, copy the contents of the Message box (see callout 2). Compose an e-mail using the specified recipient and subject, and send it to ESPEC. ESPEC will respond with a link for accessing the EWC V4.1 and recovering the admin account.
   
   c. Alternatively, scan the QR code with a smartphone. 
      
    ![Resetting the admin account based on the three options available to you](https://espec.com/ewcimg/gl/figures/2696323673-S2_11_2-step3-reset-admin-account-002a.png)

## 2.12 Language Selection

The EWC V4.1 supports multiple languages. The following list outlines the different languages currently available: *English*, *Spanish*, *Italian*, *Korean*, *Portuguese*, *Simplified Chinese*, *Traditional Chinese*, *German*, *French*, *Japanese*, *Polish*, *Vietnamese*. 

The default language is English. The list of available and supported languages is under the Set Language submenu, shown below. 

![A list of available and supported language on EWC V4.1](https://espec.com/ewcimg/gl/figures/380079532-S2_12-language-selection-001.png)

The following procedures explain three methods for selecting a language. 

**_Procedure 1:_** Select a language from the Home page. 

1. On the Home page, select Set Language (see arrow).

     ![Accessing the Set Language page](https://espec.com/ewcimg/gl/figures/602983469-S2_12-step1-Set-Language-button-001a.png)

2. Select the desired language from the Set Language page. 

**_Procedure 2:_** Select a language from the Menu Bar. 

1. Select **Setup** in the Menu Bar.

2. Select **Configuration**

3. Select **Set Language**

4. Select the desired language from the list.

**_Procedure 3:_** Select a language using the Menu button. 

1. Select the Menu button (see callout 1), select **Configuration** (see callout 2), and then select **Set Language** (see callout 3)

    ![Accessing Set Language under the system menu](https://espec.com/ewcimg/gl/figures/2719949474-S2_12-procedure3a.png)

2. Select the desired language from the Set Language page.

## 2.13 UI Theme

EWC V4.1 provides seven user interface themes to suit user preferences and viewing conditions. Each theme changes the colors and overall appearance of the interface. The following procedure outlines to the steps to select a UI theme.

**_Procedure:_**

1. Select **Setup**

2. Select **Configuration** 

3. Select **Display Setup**

4. Choose an option under **User Interface Theme**. For detailed information about Display Setup settings, refer to **Section 7.9**. 

The following table shows the seven available themes as displayed on the Display Setup page.

| **Theme Name**  | **Preview**                                |
|--------|-----------------------------------------------------|
| Device | ![Device theme](https://espec.com/ewcimg/gwc/figures/ewcv4-device-theme-001.png) |
| Light  | ![Light theme](https://espec.com/ewcimg/gwc/figures/ewcv4-light-theme-001.png) |
| Dark   | ![Dark theme](https://espec.com/ewcimg/gwc/figures/ewcv4-dark-theme-001.png) |
| Night  | ![Night theme](https://espec.com/ewcimg/gwc/figures/ewcv4-night-theme-001.png) |
| Coporate | ![Coporate theme](https://espec.com/ewcimg/gwc/figures/ewcv4-corporate-theme-001.png) |
| Aqua   | ![Aqua theme](https://espec.com/ewcimg/gwc/figures/ewcv4-aqua-theme-001.png) |
| Retro  | ![Retro theme](https://espec.com/ewcimg/gwc/figures/ewcv4-retro-theme-001.png) |

# 3 Convenient Functions 

This chapter describes additional chamber-control functions available through the EWC V4.1, including refrigeration-capacity control, manual draining and refilling of the humidity pan, and humidification delay control. These functions support stable temperature and humidity operation and provide access to certain chamber-specific controls.

The availability and configuration of these functions depend on the connected chamber controller, chamber model, and installed options. Functions that are not supported by the chamber are not displayed in the EWC V4.1 UI. Where a function requires operation outside the EWC V4.1 UI, refer to the applicable chamber operation manual. 

## 3.1 Automatic/Manual Switching of Refrigeration Capacity 

The refrigeration capacity is controlled automatically so that it is optimally controlled depending on the temperature (humidity) set point. In ordinary operation, always set the refrigeration capacity to Auto. 

| **Notice** |
|--------|
|**When the refrigeration capacity is set manually to the maximum value, it may not be possible to retain the set temperature. Check the setting before conducting a test.** <br><br> There is a possibility that the temperature cannot be maintained and the specimen will be damaged. <br><br> **If the refrigeration capacity setting is changed during operation, control may become unstable, and the temperature and humidity fluctuation of the specification performance may not be guaranteed. (The refrigeration capacity setting cannot be changed during program operation.)**|

**_Note:_** If an issue occurs during testing, set refrigeration capacity to manual control.


### 3.1.1 Automatic Control of Refrigeration Capacity 

This section explains how to set the refrigeration capacity to Auto on a supported chamber.

If the chamber is not operating, set the main power breaker to ON and allow approximately one minute for the EWC V4.1 to start. The method used to access the EWC V4.1 UI depends on the chamber configuration. On a GL or T/EXT chamber equipped with a dedicated EWC V4.1 HMI, the system automatically logs in to the default localhost account and displays the Home page. For other supported chambers, access the EWC V4.1 UI through a Web browser and log in using an authorized account. For instructions on accessing the EWC V4.1 UI through a Web browser, refer to Section 2.10.2.

The following figure shows the EWC V4.1 HMI after startup on a GL chamber.

![Operating Panel at Startup](https://espec.com/ewcimg/gl/figures/3074297625-S6_2_2-p1-step1.PNG)


**_Procedure_**:

1. Select the Menu button (1) in the Status Bar. Confirm that the floating keyboard is enabled. A diagonal line across the keyboard button indicates that the keyboard is disabled. If necessary, select the keyboard button (2) to enable it. Select Set Mode (3) to open the Set Mode page.

    ![Enable the floating keyboard in the system menu](https://espec.com/ewcimg/gl/figures/764530790-S3_2-step2.PNG)

2. Select **Constant 1** in the title bar to open the Constant 1 configuration page. The GL chamber provides three Constant settings: Constant 1, Constant 2, and Constant 3. Although this procedure uses Constant 1, the same procedure applies to the other Constant settings. 

    ![Select and configure Constant 1 Mode](https://espec.com/ewcimg/gl/figures/917521979-S6_2_2-p1-step4a.PNG)

3. The Constant 1 configuration options are shown in the following figure. These options include the temperature and humidity set points, time signals, Product Temperature Control, and High & Low Limits, when available. Scroll down to access the Product Temperature Control and High & Low Limits settings. The figure shows representative values entered for some of the settings.

    ![Constant 1 configuration options](https://espec.com/ewcimg/gwc/figures/S3_1_1-step3-001.png)

4. Select the temperature set-point field (see arrow). Enter the required temperature using the keypad, and then select the checkmark button to apply the value. Alternatively, select an area outside the keypad to close it and apply the value. The new set point takes effect immediately after the keypad closes.    

    ![Adjust temperature set point value](https://espec.com/ewcimg/gl/figures/41414174-S6_3_step6-001b.PNG)

5. If humidity control is available, turn it On or Off as required. When humidity control is off, the Off button is selected and the On button is unlit. To enable humidity control, select On. Select the humidity set-point field (see arrow), enter the required value using the keypad, and then select the checkmark button to apply it. The new set point takes effect immediately after the keypad closes.

    ![Setting humidity set point](https://espec.com/ewcimg/gl/figures/1582714919-S5_8_3-step7b.PNG)

6. Select Auto to enable automatic control of the refrigeration capacity. On a GL chamber, the available refrigeration-capacity settings are Auto, Off, 25%, 50%, 75%, and 100%, as shown in the following figure. Auto is selected by default. The selected setting is highlighted and takes effect immediately.

    ![Set refrigeration to Auto](https://espec.com/ewcimg/gl/figures/2003532222-S6_5_1-step4a.PNG)

7. After completing the settings, select Operation Mode in the Menu Bar (1), or select the operating-mode indicator in the Status Bar (2), to open the Operation Mode page. 

    ![Returning to the Operation Mode page](https://espec.com/ewcimg/gl/figures/1669112367-S6_3-step8-000a.PNG)


## 3.2 Manual Draining/Refill of Humidity Pan 

The procedure for manually draining or refilling the humidity pan depends on the chamber controller. For operating instructions, refer to the applicable Chamber Operation Manual.

## 3.3 Humidification Delay Control 

The following function diagrams explain the behavior and operation of humidity. Humidity control starts after the temperature reaches the set point (within temperature attainment range or longer than temperature attainment time). Humidity control starts in the following timing. 

### 3.3.1 Example 1

The following diagram depicts the behavior of humidity control when the temperature in the test area is higher than the temperature set point.

![Example 1: Humidification delay control.](https://espec.com/ewcimg/german/figures/S3_3_1-fig-ex1-de001.png)

### 3.3.2 Example 2

The following diagram depicts the behavior of humidity control when the temperature in the test area is lower than the temperature set point. 

![Example 2: Humidification delay control.](https://espec.com/ewcimg/german/figures/S3_3_2-fig-ex2-de001.png)

| **Reference**|
|--------------|
| The temperature attainment range of the humidification delay control is set to 1 &deg;C and the temperature attainment time is set to 60 seconds; both settings are fixed and cannot be changed. <br><br> Even if the **attainment judgment criteria** on the maintenance setting screen change, they have no bearing in the operation of this function. | 

For humidification delay control, its ON/OFF option is under the Set Point panel in Page 1 of Constant configuration page. Refer to Section 3.1.1.  

# 4 Constant Value Operation 

The chamber has four operating modes: **Constant**, **Program**, **Alarm** and **Standby**. Alarm mode displays red alerts indicating chamber operating conditions that require immediate attention, while Standby mode indicates that the chamber is not operating. Program mode is discussed in Chapter 5, and Alarm conditions are discussed in Chapter 10.

This chapter focuses on the constant mode operation. It describes how to configure, start, stop, and monitor constant value operation and obtain related information through  **Set Mode**, **Operation Mode** and **Monitor** on the Menu Bar.

## 4.1 Constant Value Operation: Definition

A constant value operation is a method of keeping temperature and humidity in the test area at constant values throughout the operation. Since the operation is performed in constant values for set points, it is called the **_constant value operation_**. The following graph depicts an operation at constant temperature of 30 &deg;C. 

![Graph of constant value operation](https://espec.com/ewcimg/german/figures/S4-const-graph-de001.png)

## 4.2 Constant Temperature (& Humidity) Setting

The number of available constant mode options varies among controllers. The GL and P300 controllers each provide three options: Constant No. 1, Constant No. 2, and Constant No. 3. Other controllers, such as the SCP220 and Watlow F4T, provide only one constant mode option. Constant mode operation is configured by entering the desired temperature and humidity settings in one of the available constant options.

The following figures show the Constant Mode page of GL and SCP220 controllers, respectively.  

![Constant mode page of GL Controller](https://espec.com/ewcimg/gwc/figures/GL-constant-mode-001.png)

![Constant mode page of SCP220 controller](https://espec.com/ewcimg/gwc/figures/scp220-constant-mode-001.png)


The following procedure explains how to configure the temperature and humidity settings for Constant No. 1 on the GL Controller using its HMI. The same general procedure applies to chambers equipped with other controllers, including those without an HMI, by accessing the EWC V4.1 remotely through a Web browser.

**_Procedure_**:

1. Ensure that the chamber is powered on:

   * If the chamber is already on, proceed to Step 2.
   * If the chamber is off, set the main power breaker to ON and allow approximately one minute for startup.

   On a GL Controller, the HMI automatically logs in to the default localhost account and becomes ready for operation. For other supported controllers, access the EWC V4.1 through a Web browser before proceeding to Step 2.

    ![Operating Panel at Startup](https://espec.com/ewcimg/gl/figures/3074297625-S6_2_2-p1-step1.PNG)

2. Select the Menu button (1) in the status bar. Check to confirm the floating keyboard is enabled. A diagonal bar over the keyboard indicates it is disabled. Select the keyboard (2) to enable it. Select **Set Mode** (3) to open the Set Mode menu. 

    ![Enable the floating keyboard in the system menu](https://espec.com/ewcimg/gl/figures/764530790-S3_2-step2.PNG)

3. Select **Constant 1** in the title bar to open its configuration page (see arrow). 

    ![Select and configure Constant 1 Mode](https://espec.com/ewcimg/gl/figures/2344501277-S3_2-step3-002a.PNG)

4. On the configuration page, the Set Point panel provides configuration options for Temperature, Humidity, and Refrigeration, followed by Time Signals, Product Temperature Control (if available), and High & Low Limits. Use the scroll bar to view additional panels.

    ![Constant 1 configuration options](https://espec.com/ewcimg/gl/figures/252542159-S3_2-step4-002.PNG)

5. To set a new temperature set point, select the Set Point field (see arrow). Enter the value using the keypad. Select the checkmark button (or select anywhere outside the keypad) to apply the input. Set the temperature mode by selecting Product or Air (see arrow).

    ![Adjust temperature set point value](https://espec.com/ewcimg/gl/figures/1731941424-S3_2-step5-002-1a.PNG)

6. Humidity control can be turned on or off as needed. The humidity set point can be adjusted only when humidity control is on. When the Off button is black (unlit), humidity control is off. Select **On** (see arrow) to enable humidity control, then select the Set Point field (see arrow) and enter the desired value using the keypad. 

    ![Setting humidity set point](https://espec.com/ewcimg/gl/figures/2996209063-S3_2-step6-002a.PNG)

## 4.3 Refrigeration Setting 

By default, refrigeration operates automatically on controllers that support this feature. On the GL Controller, refrigeration can be turned off or set manually to 25%, 50%, 75%, or 100% capacity. On the SCP220 and P300 controllers, the available settings are Auto, Off, 20%, 50%, and 100% (refer to the figure in Section 4.2). The following procedure explains how to select the desired setting on the GL Controller.

**_Procedure_**: 

1. The **Set Point** panel in the figure (below) shows the refrigeration set in Auto mode. 

    ![Refrigeration settings](https://espec.com/ewcimg/gl/figures/3555960265-S3_3-step1-001a.PNG)

2. To control the refrigeration system manually, select the manual cooling output percentage 25%, 50%, 75% or 100%. Set value takes effect immediately after selection.    

| **Reference** |
|-----------|
| For details on refrigeration setup, see Section 3.1. <br><br> When you want to change the mode from Auto to Manual during operation, manually set the capacity of the refrigerator using one of these options: 25%, 50%, 75% or 100%. When refrigeration is changed from Auto to Manual (with specified capacity), refrigeration stops immediately. This may cause control to become unstable. <br><br> When refrigeration is set to Auto, the manual setting is not reflected in the operation of the refrigeration system.| 

**_Note:_** Proper testing is required to verify the above reference.


## 4.4 High/Low Limit Setting 

The values set with Absolute High and Absolute Low (Abs High and Abs Low) form the range in which temperature and humidity set point can be entered in Constant Setup or Program Setup. These two values set the extreme high and extreme low set points in a chamber operation. Should a temperature in test area rise above the Abs High set point, alarm will be tripped. The same is true if it goes below the Abs Low set point. The following diagram depicts the behavior of these two situations. 

![High/Low limit setup condition](https://espec.com/ewcimg/german/figures/S4_4-high-low-limit-graph-de001.png)

Two different scenarios are described as follows. 

**Abs High and Abs Low**

Criteria used for performing protection in the test area. Set values greater than the temperature set points in the test area by 10 &deg;C or more. If the equipment detects a fault condition, the equipment stops operation after issuing an alarm. 

**Upper Deviation**

Criteria used for performing for specimens. Change the setting depending on the test specimen. If the equipment detects a deviation fault, the equipment stops the header (humidifier) after issuing a warning. When the temperature in the test area decreases to the temperature set point, the equipment returns to the normal control. 

The following procedure outlines the steps to adjust Abs High, Abs Low and Upper Deviation for **Constant 1**. Chapter 5 outlines the steps for Program setup. 


**_Procedure_**: 

1. Confirm that the floating keyboard has been enabled. Refer to Section 2.4.4.
2. From within the main Home page, select the **Set Mode** button and select **Constant 1** title bar to open its configuration page (see arrow). 

    ![Constant 1 configuration page](https://espec.com/ewcimg/gl/figures/1005458508-S3_4a-step2-000a.PNG)

3. Select the **Abs. High** value field to bring up the numeric input keypad.

    ![Adjusting Abs. High, Abs. Low temperature/humidity](https://espec.com/ewcimg/gl/figures/468327071-S3_4-step3-002a.PNG)

4. Enter a new temperature value on the keypad, taking note of the high and low limits. Select the check button to apply the new setting. To cancel the procedure, select the X button. Repeat the same procedure for the upper/lower deviation or humidity setting. 

    ![Enter new temperature setting](https://espec.com/ewcimg/gl/figures/1648987967-S3_4-step4-002a.PNG)

## 4.5 Time Signals 

A contact by which your external device can be turned on and off with the keys on the instrumentation can be installed. Time signals can be used to apply voltage to control external devices. 

Two time signals are offered in the standard model. Additional time signals (3 through 12) are offered in the model with such options. Default names for these time signals are Time Signal 1, Time Signal 2, etc. They can be changed to reflect the description or purpose of the external device(s). The following two figures depict examples of time signal options set as default names and custom names. 

**Example 1:** Time signal options using default names. 

![Chamber with eight (8) time signal options](https://espec.com/ewcimg/gl/figures/1592840808-S3_5-TS-example-001.PNG)

**Example 2:** Time signal options using default and custom names 

![Chamber with ten (10) time signal options](https://espec.com/ewcimg/gl/figures/3237501349-S3_5-TS-example-002.PNG)

Time Signal naming is configured under the **Configuration** page of the **Setup** menu. The following procedure outlines the steps to set time signals and customize their names. 


**_Procedure_**:

1. If the GL Controller System is already on and its touchscreen is in sleep mode, tab your finger on the touchscreen and proceed to Step 2. From a cold start, set the main power breaker in the ON position. Within a minute, the touch-screen display will come on. The system automatically logs in using the default localhost user account to operate the chamber.  

    ![Operating Panel at Startup](https://espec.com/ewcimg/gl/figures/3074297625-S6_2_2-p1-step1.PNG)

2. Select the Menu button (1) in the status bar. Check to confirm the floating keyboard is enabled. A diagonal bar over the keyboard indicates it is disabled. Select the keyboard (2) to enable it. Select **Configuration** (3); then select **Time Signal Names** (4). 

    ![Accessing Time Signal Setting](https://espec.com/ewcimg/gl/figures/1569113829-S3_5-step3-000b.PNG)

3. To customize the name of Time Signal 1, select the Full name field (1). Enter a new name using the pop-up input keyboard (2). *Note: If the input keyboard does not pop up, it has not been enabled; go back to Step 2.* Select the Check button (3) to apply the setting. Select the Save button (4) to save the setting. Or, select the Back button (5) to cancel the setting (and select Yes to confirm the action).     

    ![Customize Time Signal names](https://espec.com/ewcimg/gl/figures/3757672429-S3_5-step3-TS-000b.PNG)

4. Short name (second column) and On/Off buttons (third and fourth columns) can also take descriptive names.

    ![Renaming Time signal 1](https://espec.com/ewcimg/gl/figures/2218355775-S3_5-step4-TS-rename.PNG)

5. Time signal can be operated via the On/Off button. This operation can be set using the On/Off button in the Constant configuration page (Constant 1 setting is depicted in the figure below). In Program mode, time signal is identified by its number (discussed in Chapter 5). As shown below, Time Signal 1 (now called _**Control Ext1**_) is in the OFF position. To turn it on, select the **RUNNING** button. 

    ![Enabling Time Signal operation](https://espec.com/ewcimg/gl/figures/1843822913-S3_5-step5-002a.PNG)

6. The Full name of a time signal will appear in the standard display area during a Constant or Program operating mode as depicted in the figure. 

    ![How time signal is displayed during an chamber operation](https://espec.com/ewcimg/gl/figures/3939821181-S3_5-step6-001a.PNG)


## 4.6 Constant Name 

The default name of Constant 1 is **constant_1**. This name can be changed to something descriptive.  


**_Procedure_**:

1. Select the Menu button (1) in the status bar. Check to confirm the floating keyboard is enabled. A diagonal bar over the keyboard indicates it is disabled. Select the keyboard (2) to enable it. Select **Set Mode** (3) to access the **Set Mode** page. 

    ![Enable the floating keyboard in the system menu](https://espec.com/ewcimg/gl/figures/764530790-S3_2-step2.PNG)

2. Select **Constant 1** in the title bar (see arrow) to access **Constant 1** configuration page. 

    ![Select and configure Constant 1 Mode](https://espec.com/ewcimg/gl/figures/244552609-S3_6-step2-accessing-const1-000a.PNG)

3. Select the constant name field (1), edit the name using the pop-up keyboard (2) and select the check button (3) to apply the setting. The new name takes effect immediately. 

    ![Renaming Constant 1](https://espec.com/ewcimg/gl/figures/136012415-S3_5-step3-002a.PNG)

4. The same procedure applies to **Constant 2** and **Constant 3**.

## 4.7 Product Temperature Control Options

Temperature control options are available as Air and/or Product Temperature Control. Since these functions are all optional, the function that is not installed is not displayed or available for operation. Thus the following feature is available only in a chamber with such optional feature(s) installed.   

The deviation limits are the allowable air temperature deviation from the product temperature set point upper product temperature control mode. The "plus" value will be added to the product temperature set point to create the "upper" air temperature limit. The "minus" value will be subtracted from the product temperature set point to create the "lower" air temperature limit. 

When the product temp. process value is far away from the product temp. set point, the controller will "drive" the air temperature set point to this maximum upper (or lower) deviation limit. As the product temp. process value gets closer to the product temp. set point, the air temp set point will change so that it is less than the maximum upper (or lower) deviation limit. 

**How to determine the upper and lower deviation limits**

If the operator is unsure of what value to set for the upper and lower deviation limits, they can use the following procedure to determine the proper temperature offset. *Note: This method requires the operator to have some way of measuring both product and air temperature process values, such as a recorder or a temperature meter.*

1. Run the chamber with the selected test product to the desired product temp. set point with the product temperature control turned OFF. Run this "test" in constant mode. 

2. When the air temperature has reached the desired set point, record the temperature difference between the product and the air temperature. 

3. Use this temperature difference as the deviation limit setting. Enter the value into the "+" setting for product heat up. Enter the value into the "-" setting for product cool down. 

4. Execute this product for heat up and cooling cycles in order to determine the upper ("+") and lower ("-") deviation limits. 

During product temperature control, the response characteristic of control differs depending on the heat capacity, heat-transfer coefficient, and thermal conductivity of the control target specimen. Since the required control parameters are also changed, set the appropriate values. 

The following procedure outlines the steps to adjust Product Temperature Control for **Constant 1**. Chapter 5 will outline the steps for adjusting Product Temperature Control Program setup.


**_Procedure_**:

1. Confirm that the floating keyboard has been enabled. Refer to Section 2.4.4.
2. From within the main Home page, select the **Set Mode** button and select **Constant 1** title bar to open its configuration page (see arrow). 

    ![Constant 1 configuration page](https://espec.com/ewcimg/gl/figures/382946587-S3_7-step2-002a.PNG)

3. Select the **Product** button to turn on Product Temperature control (see arrow). With the **Product** option set to ON (button lit), the system performs product temperature control. With the **Product** option set to OFF (button unlit), the system does not perform product temperature control.

    ![Enabling product temperature control feature](https://espec.com/ewcimg/gl/figures/21606746-S3_7-step3-002a.PNG)

4. Scroll up the page and select the **Upper Dev.** value field to bring up the numeric input keypad.

    ![Accessing PTCON Upper/Lower  Dev.](https://espec.com/ewcimg/gl/figures/33917969-S3_7-step4-002a.PNG)

5. Enter upper deviation value on the keypad, taking note of the high and low limits. *Note: The system ignores any value higher or lower than the required range.* Select the check button (or anywhere outside of the keypad) to apply the new setting. New value takes effect immediately. 

    ![Enter new temperature setting](https://espec.com/ewcimg/gl/figures/3799326284-S3_7-step5-002a.PNG)

6. Repeat the process for the **Lower Dev.** option. The X button on the keypad can be used to cancel the configuration.

## 4.8 Start/Stop Operation 

Before starting the operation, check to confirm that the settings of the absolute high/low limits of temperature (and humidity) warning on the Product Temp Protector device for protecting specimen, as specified in the chamber User Manual, have been performed properly. 

The start/stop operation is performed in the **Operation Mode** page, accessible via the **Operation** menu or button (in the **Home** page). 


| **Reference**|
|--------------|
| When testing electronic components, ensure condensation has not affected the specimen. <br><br> Condensation occurs when the surface temperature of the specimen is lower than the dew-point temperature of the air in the test area. To avoid condensation of the specimen, it is necessary to perform temperature-only operation in advance and start temperature/humidity control operation after the surface temperature of the specimen reaches equilibrium with the temperature in the test area. <br><br> In addition, condensation can be avoided by using humidification delay control. If the temperature and humidity in the test area is 85 &deg;C and 85% RH, respectively, the dew-point temperature of the air in the test area is 80.9 &deg;C. Therefore, condensation occurs if the surface temperature of the specimen is less than 80.9 &deg;C.  |


The following table lists the dew-point temperature.


|Dry-bulb Temp (C) | Relative Humi (% RH) | Dew-point Temp (C) |
|---------------|-------------------|-------------------|
|60             | 85                | 56.5              |
|70             | 85, 90        | 66.3, 67.7    |
|85             | 85, 90        | 80.9, 82.3    | 


### 4.8.1 Starting Constant Value Operation  

The following procedure outlines the steps to start a constant operation mode for **Constant 1**. This procedure also applies to **Constant 2** and **Constant 3**.  


**_Procedure_**:

1. From within the main Home page, select the **Operation Mode** menu (1) or button (2). Refer to Section 2.3.2 for details.  

    ![Accessing Constant Operation Mode](https://espec.com/ewcimg/gl/figures/4158085756-S3_8_1-step1-main-home-page.PNG)

2. Check the set points (Temperature, Humidity) displayed in the panel of **Constant 1** (see arrow). **_Note:_** To check other options, it may require accessing the **Constant 1** setup page. 

    ![Checking Constant 1 set point values](https://espec.com/ewcimg/gl/figures/1211506617-S3_8_1a-step1-000a.PNG)

3. Select the **Constant 1** panel and select Yes in the Attention box to confirm the action to start the operation. 

### 4.8.2 Stopping Constant Value Operation 

The following procedure outlines the steps to stop a constant operation mode for **Constant 1**. This procedure also applies to **Constant 2** and **Constant 3**.  


**_Procedure_**:

1. From within the main Home page, select the **Operation Mode** menu (1) or button (2). Refer to Section 2.3.2 for details. 

    ![Accessing the Operation Mode page](https://espec.com/ewcimg/gl/figures/4273468635-S3_8_2-step1.PNG)    

2. Select the **Stop** button (1) or **Constant 1** panel (2), then select Yes in the Attention box (3) to confirm the action. 

    ![Stopping Constant 1 Operation Mode](https://espec.com/ewcimg/gl/figures/2158917054-S3_8_2a-step2-stop-0002a.PNG)

3. **Constant 1** mode is terminated and the system returns to a standby mode.  
4. To save energy, turn off the circuit breaker when the equipment will not be used for a long time. If the circuit breaker remains in the ON position, the heater that warms up the refrigerator also remains energized.

| **Notice**|
|---------|
|If the chamber operation is stopped in low temperature operation, depending on the ambient condition, condensation may occur on the equipment surface. In some cases, water puddles may occur in the chamber installation location. <br><br> To avoid condensation effect, return the temperature in the test area to ambient temperature before stopping operation. | 

## 4.9 Monitoring Constant Value Operation 

**Home** and **Monitor** pages display different level of information about the current operating mode or condition of the chamber. This section outlines and explains in detail how to read information on each page.  

### 4.9.1 Home Page Standard Display: Temperature/Humidity 

Chamber operating mode is displayed in the middle of the status bar at all time. As depicted in the following figure, the chamber is in Constant mode, performing  **Constant 2** settings. Temperature and humidity process values are also displayed. 

Detailed information of **Constant 2** (i.e., current operating mode) is displayed in the Standard Display area indicated by labels 1, 2 and 3 (in the figure). Their descriptions are listed in the following table. Refrigeration and time signals can be controlled during operation under the setup page of **Constant 2**.

![Information of Temp/Humi for Constant 2 in Home page](https://espec.com/ewcimg/gl/figures/1758750591-S3_9A-homepage-001a.PNG)

| No. | Description |
|---|----------------------------------------|
| 1   | Displays set point(s) and process value(s) of temperature (Air/Product) and humidity. |
| 2      | Displays temperature/humidity set points and refrigeration capacity. Set points can be used to reference operation progress in Item 1. | 
| 3      | Displays time signals and their statuses. **_Note:_** On/Off manipulation can be controlled in the **Set Mode** page. |

### 4.9.2 Monitor: Page 1 

The most detailed display page for any operating mode is the **Monitor** page. Six different submonitor pages provide details of the chamber operating condition.

Starting with Page 1, the display focuses on the main information of the operating condition, namely, the set points and process values of temperature (Air or Product) and humidity. The following two figures illustrate how information is displayed for Constant and Standby modes. Display information for Program mode is deferred to Chapter 5. 

**Monitor Page 1**: Standby Mode

![Monitor Page 1: Information page of Standby mode](https://espec.com/ewcimg/gl/figures/2518384625-S4_9_2-page1-stdby-001a.PNG)

**Monitor Page 1**: Constant Mode

![Monitor Page 1: Information page of Constant mode](https://espec.com/ewcimg/gl/figures/267390292-S4_9_2-page1-const-001a.PNG)

| No. | Description|
|---|----------------------------------------|
| 1      | Displays set points and process values of temperature (Air/Product). In Standby mode, set points are OFF and process values are indicated by --- for an unavailable option. |
| 2      | Displays set points and process values of humidity. In Standby mode, set points are OFF and process values are indicated by ---. Refer to Item 1. | 

### 4.9.3 Monitor: Page 2 

Page 2 of **Monitor** displays details of Time Signal outputs and operating status of the refrigeration system. The following figures depict Page 2 of **Monitor** for Standby and Constant modes, respectively.    

**Monitor, Page 2:** Standby Mode 

![Monitor Page 2, displaying information of Standby mode](https://espec.com/ewcimg/gl/figures/3369992751-S3_9_3-standby-page2aaa.PNG)

**Monitor, Page 2:** Constant Mode 

![Monitor Page 2, displaying information of Constant mode](https://espec.com/ewcimg/gl/figures/1705672758-S3_9_3-const-page2-001a.PNG)

| No. | Description|
|---|----------------------------------------|
| 1      | Displays set points and process values of temperature (Air/Product) and humidity. In Standby mode, set points are OFF and process values are indicated by ---. |
| 2      | Displays operating status of the available time signals.  | 
| 3      | Displays refrigeration system status controlled by the PLC. A two-stage refrigeration system is shown in the display. Since the PLC controls the refrigeration system and its stages, users have no control over it. The display mainly provides information for the user how the refrigeration is being controlled and operated, in terms of power, discharge or evaporation temperature, gas pressure or temperature. |
| 4      | Edit button: Select to edit the layout of this page. |

### 4.9.4 Monitor: Page 3

Page 3 of **Monitor** displays details of chamber operating mode: Standby, Constant and Program. Details of the display in Program mode will be discussed in Chapter 4. The following figures depict display details for Standby and Constant.

**Monitor (page3):** Standby Mode

![Detailed page of operating mode](https://espec.com/ewcimg/gl/figures/2240131210-S3_9_4-fig-stdby-000aaa.PNG)

| No. | Description|
|---|----------------------------------------|
| 1      | Displays current condition or operating mode |
| 2      | Displays trend graph of recent data and set mode prior to current (operating) mode: Standby. Details of this display will be provided later. | 
| 3      | Edit button: Select to edit the layout of this page. |


**Constant Mode:** The constant mode page.  

![Details page of Constant Mode](https://espec.com/ewcimg/gl/figures/906783355-S3_9_4-fig-const-000aa.PNG)

| No. | Description|
|---|----------------------------------------|
| 1      | Displays detailed parameters of Constant mode. |
| 2      | Displays trend graph of recent data and set mode prior to current (operating) mode: Constant. Details of this display will be provided later. | 
| 3      | Edit button: Select to edit the layout of this page. |

### 4.9.5 Monitor: Detailed Parameters 

Page 4 of **Monitor** displays a summary of the current operating mode. It lists all the parameters associated with the current operating mode, including control types and their status, such as temperature (On/Off), humidity (On/Off), time signals (On/Off), refrigeration system (On/Off), etc.    

![Detailed summary of parameters of current Constant Mode](https://espec.com/ewcimg/gl/figures/1714391146-S3_9_5-fig-detail-const-000.PNG)

### 4.9.6 Monitor: Preview and Program Output

Page 5 of **Monitor** is reserved for displaying details of program output and its operating status. In Standby or Constant mode, this page is blank. Chapter 5 will discuss this page in detail.

### 4.9.7 Monitor: Trend Graph

Page 6 of **Monitor**, called _**Trend Graph**_, displays detailed scatter plot of data collected from the chamber. This trend graph allows the operator to view a scatter plot of data collected during chamber operation. Data collection can occur in two distinct settings: **Always** and  **Running**. Default setting is **Always**, which means data will be collected during any operating mode. Section 6.3 ("Set Sampling") provides details of these settings.  

![Trend graph of collected data](https://espec.com/ewcimg/gl/figures/1180964563-S3_9_7-trend-graph-const-000.PNG)

By default, the trend graph provides a scatter plot of data points collected during the last hour.  Various options of plot range of data accumulated more than one hour can be selected. Data points collected during operation are stored in the internal memory of the EWC V4.1; as a data log, it remains stored in internal memory regardless of a power outage or a system shutdown. Data can be downloaded (in whole or in portion) and stored on an external USB device (if connected) or on the local computer if the EWC V4.1 was accessed remotely. 

Trend graph is made up of different components, as depicted in the following figure. Trend graph in program mode displays similar components (discussed in Chapter 5). 

![Trend graph showing plots of current data from the chamber](https://espec.com/ewcimg/gl/figures/1729650781-S3_9_7-trend-graph-const-001a.PNG)

The nine (9) components called out in the trend graph (above) are described as follows:

1. **Trend Graph**: Data collected from the chamber are rendered as trend graph via scatter plot methodology; data points of temperature, air temperature, product temperature control and humidity are plotted as a function of time. The y-axis represents the scale of these values. The x-axis represents the data logging runtime. 

2. **Trend Graph Manipulation buttons**: Control and management of trend graph are provided by the manipulation buttons. Detailed functionality and operation of these buttons are discussed in a separate section (Section 4.9.8).

3. **Line Graph**: Different styles of graph--solid lines, dashed lines and color--are used to designate each type of data points for visualization. Solid lines represent process values, dashed lines set values, etc.   

4. **Y-axis Label**: The y-axis displays the selected type of data points to be plotted (temperature, product temperature control, humidity). These values are populated based on the selection of the **Graph View** under item 2 (above). 

5. **X-axis Label**: The x-axis displays log time of the data. Default plot range is one hour with grids; each grid sets a 5-minute time-scale. 

6. **Y-axis Title**: The y-axis title provides clarity to the type of graph being represented. 

7. **Legend of Trend Graph**: The legends provide identity of each item on the trend graph designated with color coding. 
 
8. **Status Bar**: Displays progress bar of each operating mode.

9. **Status Mode**: Displays chamber operating mode with date and time. If a program is being executed, program name, slot number and step number will be displayed.   


### 4.9.8 Trend Graph Manipulation Buttons

The following is a detailed list of the **Manipulation buttons**, item 2 in the previous figure (Section 4.9.7). 

![Trend Graph manipulation buttons](https://espec.com/ewcimg/gl/figures/3772339018-trend-graph-manip-buttons-001abc.PNG)

1. **Auto Refresh**: This Auto Refresh button reconstructs the graph to include data points up to the current time.

2. **Plot Range Selectors**: Default plot range is one hour. With this button (and its options), plot range can be configured up to 12 hours or 7 days. Custom set range is also available via the Custom Time Span option. 

3. **Download button**: Data can be downloaded for backup on an external USB (or local) device and saved in CSV format. Date/time format can be downloaded in UTC or local time, as indicated by the drop-down menu options. Data log is accumulated and stored in the EWC V4.1 internally; it remains stored in internal memory regardless of a power outage or a system shutdown. It is strongly recommended to download and clear data log regularly. Data accumulation increases in size almost exponentially. As a result, storage space may be wasted; large data file may affect the operation and performance of the EWC V4.1. Refer to Section 6.3 for details how to clear data file. 

4. **Plot Configuration**: Elements of the trend graph can be configured via this button. 

5. **Pan/Zoom Controls**: The collapsible Pan/Zoom Controls button allows the operator to control and adjust the viewable section in the trend graph. The up/down arrows can be used to collapse/expand the drop-down menu to manipulate the trend graph as follows. 

    - **Zoom In**: The **Zoom In** button allows the operator to zoom into a small section of the trend graph. Depending on the degree of zooming, the display area will be confined to a small set of data points ranging between minutes to hours. To reset the trend graph, select the **Zoom Extents** button, select **Last Hour** from the drop-down menu, then select the **Auto Refresh** button. 
   
    - **Zoom Out**: The **Zoom Out** button does the opposite by allowing the operator to zoom out on the trend graph, thereby giving the operator an expansive view of the trend graph. To reset the trend graph, select the **Zoom Extents** button, select **Last Hour** from the drop-down menu, then select the **Auto Refresh** button. 

    - **Move Up**: This button allows the operator to move up the graph along the vertical axis to adjust the viewable area of the scatter plot. To reset the trend graph, select the **Zoom Extents** button, select **Last Hour** from the drop-down menu, then select the **Auto Refresh** button.
   
    - **Move Down**: This button allows the operator to move down the trend graph along the vertical axis with the purpose to adjust the viewable area of the scatter plot. To reset the trend graph, select the **Zoom Extents** button, select **Last Hour** from the drop-down menu, then select the **Auto Refresh** button. 
   
    - **Move Left**: This button allows the operator to pan left on the trend graph, offering a quick preview of a plot of data points tracing back the time in hours or days. With this feature, the operator can quickly gain a preview of past data points which the operator may have missed. 
   
    - **Move Right**: This button does the opposite to **Move Left** by allowing the operator to pan right on the trend graph to the current time. To reconstruct the trend graph to contain the most recent data points, the **Auto Refresh** button allows the quickest operation.
    

## 4.10 How to Handle Downloaded Data File

If data from Section 4.9.7 were downloaded via the **Export CSV** and not via the **Export CSV (Local Time)** option, the date/time of the data must be properly converted prior to any attempt to analyze the data. The recorded time of the data points is based on a UTC (or Universal Time Coordinated, previously referred to as the GMT) instead of the local time. To preserve the integrity of the CSV file and its UTC time stamp, do not rename the data file with MS Excel extension or attempt to open it directly with MS Excel. Any attempt to force open it in MS Excel will result in the wrong time conversion as shown in the following figures.  

The following figure displays the CSV file which was directly opened with MS Excel. The time stamp in the first column is wrong; it is still based on UTC time stamp indicated by the arrows. 

![Data file improperly open in MS Excel](https://espec.com/ewcimg/gl/figures/3599308467-raw-data-downlaoded-001a.PNG)

The following figure displays the same CSV file which was properly imported into MS Excel with the correct time stamp conversion for local time indicated by the arrows. 

![Data file properly imported into MS Excel](https://espec.com/ewcimg/gl/figures/3580293698-imported-data-downlaoded-001a.PNG)

The proper way to handle this CSV file is to import it using the following procedure to render the correct conversion of the UTC time to the local time on all data points. 

Complete the following steps: 

   1. Select **Trend** in the main Menu Bar 

   2. Select the **Download** button (item 6 in the previous section) to download the data (current view or entire data) in CSV file

   3. Launch MS Excel and start a new blank spreadsheet

   4. Select the  **Data** ribbon

   5. Select **From Text/CSV** (that appears under the **Home** ribbon)

   6. In the **Import Data** Window explorer, open the **Downloads** folder and select the downloaded CSV file (in step 2) and select the **Import** button (in the bottom).

   7. Select the **Load** button to load data into the current spreadsheet. 

   8. To save the current spreadsheet as Excel Workbook, select **Save As** and follow the standard steps to complete the process.

# 5 Program 

This chapter describes the complete program workflow in the EWC V4.1—from creating and configuring a program to running it and monitoring its progress. A program consists of one or more steps that define how chamber conditions change over time. Depending on the chamber configuration, a step can include temperature and humidity set points, duration, ramp or soak control, time signals, refrigeration settings, counters, and other operating parameters.

The program workflow is divided among three areas of the EWC V4.1 UI:

* **Set Mode** is used to create, import, edit, preview, save, and manage programs.
* **Operation Mode** is used to select, start, pause, resume, and stop programs.
* **Monitor** is used to view the status and progress of a running program.

Although the EWC V4.1 provides a common interface for program operation, available features, program-storage capacity, and operating behavior vary depending on the connected controller. Controller-specific differences and examples are identified where applicable.

Sections 5.1 through 5.7 primarily describe the program features and procedures available for a GL Controller System. Sections 5.8 through 5.10 describe programming for SCP220, Watlow F4T, and T/EXT  chambers, respectively. Where a controller uses the same EWC V4.1 workflow as the GL Controller System, the applicable GL procedure is referenced and only controller-specific differences are described.

## 5.1 Program Operation 

During program operation, the controller executes a sequence of programmed steps. Each step specifies the chamber conditions to be maintained or changed, such as temperature and humidity set points, step duration, and ramp or soak behavior. Additional settings can control time signals, refrigeration capacity, counters, and other chamber functions.

The following diagram illustrates a step-wise program in which temperature and humidity change over time according to the settings defined for each step.

![Step-wise program operation](https://espec.com/ewcimg/german/figures/S5_1-prog-steps-de001.png)

## 5.2 Program Setup Panel 

To open the Program Setup panel, select **Setup Mode** from the Menu Bar. If no programs have been created or retrieved from the controller, the panel contains no stored program information. The slots displayed in the panel depend on the controller type.

The following figure shows the Program Setup panel for a GL or T/EXT  controller. Initially, only Program #1 is available for creating or adding the first program. After a program is stored in this slot, the next slot, Program #2, is added automatically. Additional slots are added sequentially as programs are created. Each program is identified by its assigned program number and unique program name, as described later in this section.

![Initial Program Setup panel of GL Controller](https://espec.com/ewcimg/gl/figures/1416653409-S4_2-prog-setup-panel-001.PNG)

The following figure shows the Program Setup panel for a Watlow F4T controller. Unlike GL and T/EXT  controllers, the Watlow F4T has a predefined number of program slots, all of which are displayed in the panel. The P300, SCP220, ES102, and Watlow F4 controllers use a similar fixed-slot arrangement.

![Initial Program Setup panel of Watlow F4T controller](https://espec.com/ewcimg/gwc/figures/gwc-f4t-program-list-001.png)

Program slots are arranged dynamically for GL and T/EXT  controllers. The Program Setup panel displays all slots through the highest occupied slot, plus one additional empty slot for creating the next program. Initially, only **Program #1** is displayed. As programs are added, the panel adds slots sequentially. If an intermediate program is deleted, its slot remains displayed as long as a higher-numbered slot is occupied. If the highest-numbered program is deleted, any resulting trailing empty slots are removed, leaving one empty slot after the new highest occupied slot.

For controllers such as the ESPEC P300, SCP220, ES102, and Watlow F4 and F4T, the slot arrangement is fixed. These controllers support a predefined number of program slots, and the Program Setup panel displays all of them regardless of whether they contain programs.

The following figure illustrates the dynamic arrangement for a GL Controller. Programs were initially stored in slots 1 through 4, causing slot 5 to be added for the next program. The program in slot 3 was then deleted. Consequently, slots 1, 2, and 4 contain programs, while slots 3 and 5 display plus symbols.

![Program Setup panel containing ](https://espec.com/ewcimg/gl/figures/3235188799-S4_1_2-exiting-progs-on-list-001.PNG)

Slot 3 remains displayed because the higher-numbered slot 4 contains **PAUL4**. Slot 5 remains displayed because it is the additional empty slot following the highest occupied slot. A new program can be created in either empty slot without changing the existing slot assignments.

If **PAUL4** is deleted, slot 2 becomes the highest occupied slot. Slots 4 and 5 are then removed because they are trailing empty slots, while slot 3 remains as the single empty slot following the highest occupied slot.

### 5.2.1 Program Storage Space  

Depending on the chamber system, program storage is managed by either the controller or the EWC V4.1.

For GL and T/EXT controller systems, programs are stored in the EWC V4.1's internal storage. The current EWC V4.1 version provides 16 GB of storage shared by programs, configuration files, log files, and other data. A single data log file can occupy up to 1 GB. Therefore, the maximum number of programs that can be stored depends on program size and the space used by other files.

For example, a 499-step program containing temperature, humidity, time-signal, and other settings requires approximately 600 KB. Therefore, 10 GB of available storage can hold approximately 16,000 programs of this size. Although storage capacity is finite, it is sufficient for a large number of programs under typical operating conditions.

Controllers such as the P300, SCP220, ES102, Watlow F4, and Watlow F4T manage program storage using their own internal storage systems. The following table identifies the storage type and available storage space for each controller.

| Controller | Program storage   | Supported programs | Step capacity and notes | 
|-------------|---------------|----------------------|---------------------------------------------------- |
| **GL**  | EWC V4.1   | Storage-dependent | The practical limit depends on available EWC V4.1 storage. In the current model, the EWC V4.1 provides 16 GB of available internal storage for programs and other files. Up to 500 steps per program; programs can be chained to support number of steps > 500. |
| **T/EXT** | EWC V4.1   | Storage-dependent | The practical limit depends on available EWC V4.1 storage. In the current model, the EWC V4.1 provides 16 GB of available internal storage for programs and other files.  |
| **P300**  | P300 controller   | 40 | Up to 99 steps per program. Supports two nested loops, with repetition up to 999 times. Programs can be linked. |
| **SCP220**  | SCP220 controller | 20 user-programmable programs, plus 10 ROM programs | Up to 99 steps per user program. ROM programs are predefined test programs that can be copied but not overwritten directly. |
| **ES102**  | ES102 controller  | 1 | ES102 has only one program file stored in it. Saving another program overwrites the program currently stored in the controller. |
| **Watlow F4T** | F4T controller | 40 | Up to 50 steps per profile. This corresponds mathematically to as many as 2,000 stored steps if all 40 profiles contain 50 steps, although Watlow specifies the limits as 40 profiles and 50 steps per profile—not as a separate 2,000-step capacity. |
| **Watlow F4**  | F4 controller  | Up to 40 | Up to 256 total steps shared among all profiles. Profiles have variable lengths; therefore, describing the controller as having 40 “preallocated slots” may be misleading.  |

## 5.3 Creating a New Program 

A program can be created or added using either of the following options: 

1. **Editor**: Create a new program using the Program Editor.
2. **Import**: Import an existing program file from a USB device connected to the controller or from a local directory on your computer.

The following figure shows these options when an empty program slot is selected. 

![Creating new program via Editor or Import](https://espec.com/ewcimg/gwc/figures/S5_3-new-program-001.png)

When a program is open in the Program Editor, three tabs provide different methods for editing the program and configuring its settings. The numbered tabs in the following figure are described in the table. 

![Three tabs of the Program Setup panel](https://espec.com/ewcimg/gl/figures/640037717-S4_2_2-prgm-setup-page-002c.PNG)

| No. | Tab      | Description  |
|---|------------------|---------------------------------------------------|
| 1      | Step-wise Programming  |  Creates and edits a program one step at a time using a dedicated step editing panel. Refer to Section 5.3.1 for details.  |
| 2      | Table-wise Programming | Creates and edits program steps row-wise in a table. Refer to Section 5.3.2 for details. |
| 3      | Details  | Configures program-level operation modes, limits, and other settings. Refer to Section 5.3.3 for details. |

### 5.3.1 Step-Wise Programming

With Step-Wise Programming, a program is created one step at a time, with each step displayed as a separate column. The editing panel for each step provides options for configuring duration, temperature, humidity, product temperature control, control mode (ramp, ramp rate, or soak), and other settings.

**_Note:_** For illustration purposes, the following figure positions the step editing panel beside the selected step, as indicated by the arrow. In the actual interface, the panel opens between the Menu Bar and the Step 1 column, as shown in the next figure.

![Creating program using step-wise option](https://espec.com/ewcimg/gl/figures/2110777582-S5_3-fig2-001a.PNG)

The following figure shows the layout and components (and parameters) of the selected step for editing. 

![Components of program step](https://espec.com/ewcimg/gl/figures/3576817940-S5_3-step-wise-programming-001a.PNG)

| No. | Name      | Description  |
|---|------------------|---------------------------------------------------|
| 1      | Step      |  Displays the step number being edited. |
| 2      | Set Temp/Humi | Sets the temperature and humidity set points. The humidity field accepts input only when humidity control is available and enabled. |
| 3      | Product/Enable buttons  | Controls product temperature and humidity operation. Select **Product** to turn product temperature control on or off. Select **Enable** to turn humidity control on or off. Button availability depends on the chamber’s installed options. |
| 4      | Ramp Control  | Turns ramp control on or off for temperature and humidity. |
| 5      | Soak Control | Turns soak control on or off for temperature and humidity. |
| 6      | Duration  | Sets the step duration in hours, minutes, and seconds. |
| 7      | Time Signals | Turns individual time signals on or off for the step.  |
| 8      | Details | Provides additional settings for time signals, refrigeration, counters, and the Pause option.  |
| 9      | Close (X) | Closes the step panel without applying changes. |
| 10      | Previous button | Navigates to the previous step.  |
| 11      | Accept button   | Applies changes to the current step. |
| 12      | Next button | Navigates to the next step. |


**_Procedure_**:

1. If the GL chamber is off, set the main power breaker to ON. The HMI starts within approximately one minute. If the system is already on, proceed to Step 2.
2. Select **Set Mode** on the Menu Bar or home page.
3. Select the plus symbol in the Program 1 slot, and then select **Editor** (pen icon) in the pop-up window. Select X to cancel.

    ![Open program editor](https://espec.com/ewcimg/gl/figures/527372288-S5_3_1-step3-003a.PNG)

4. Select the body of Step 1 (see arrow) to open its editing panel. Configure the step from top to bottom as follows: 

    ![Edit step elemenets](https://espec.com/ewcimg/gl/figures/103026662-S5_3_1-step4-002a.PNG)

    - **Temperature:** Enter the temperature set point. 
    - **Humidity:** Select **Enable**, and then enter the humidity set point. The value takes effect only when humidity control is enabled. Selecting **Ramp Ctrl** or **Soak Ctrl** automatically enables humidity control.
    - **Product Temperature Ctrl:** If product temperature control is available, select Product to turn it on or off. The button is blank when this option is not installed. See “Product Temperature Control” later in this section.     
    - **Ramp Ctrl:** Turn ramp control on or off for temperature and humidity using the corresponding buttons. When enabled, the set point ramps from the previous step’s value to the current step’s value. For Step 1, the starting value is determined by the start condition configured on the Details tab. See Section 5.3.3.
    - **Ramp Rate:** The system calculates the ramp rate from the difference between the two set points and the step duration. The value, displayed in degrees per minute, changes when the duration changes. An error occurs if the calculated rate rounds to 0.000.
    - **Soak Ctrl:** When enabled, the step timer starts after the process value reaches the control attainment range. When disabled, the timer starts when the step begins. Ramp and soak control cannot be enabled simultaneously; selecting one disables the other.
    - **Duration:** Enter the duration in hours, minutes, and seconds. Hours may contain up to four digits. Minutes and seconds range from 1 to 59.
    - **Time Signal:** Turn each available time signal on or off. Signals 3 through 12 are optional and cannot be selected unless installed. When a signal is on, its contact remains active until the program advances to the next step. See Section 7.7 for information about assigning signal names.
    - **Details:** Select Details to configure refrigeration capacity, time signals, counters, and the Pause option. When Pause is on, execution stops at the end of the step and resumes when Resume/Play is selected. See Section 5.6.
    - **Apply Settings:** Select the checkmark to apply the settings and close the panel. Use the previous and next buttons to navigate between steps without closing the panel. Select X to cancel the changes. 

5. To create Step 2, repeat Step 4. Use the smae process to create additional steps.  
6. To create an empty step, select the plus symbol next to the next available step, and then select the checkmark. 
7. To edit an existing step, select its body, modify its settings, and then select the checkmark. Select **Save** after the panel closes.

    ![Editing existing steps](https://espec.com/ewcimg/gl/figures/634398287-S5_3_1-step7-003a.PNG)

8. To navigate between existing steps without closing the panel, select the left- or right-arrow button. Select the checkmark, and then select **Save** to save the changes. 

    ![Traversing between existing steps](https://espec.com/ewcimg/gl/figures/3726944312-S5_3_1-step8-001a.PNG)

9. To move a step, select its header and select Move Before (<) or Move After (>). For example, select Step 2 and select Move Before to place it before Step 1, or select Move After to place it after Step 3.

    ![Relocating a selected step](https://espec.com/ewcimg/gl/figures/2445926883-S4_3_1-step9-001a.PNG)
    
10. To insert a step, select a step header and select **Insert Step Before** or **Insert Step After**. To delete the selected step, select **Delete Step(s)**.   

    ![Inserting a step between existing steps](https://espec.com/ewcimg/gl/figures/2445926883-S4_3_1-step9-001a.PNG)

11. To copy Step 2 between Steps 2 and 3, select the Step 2 header, select **Copy Step(s)**, and select **Step 2** again to confirm the selection. Select the Step 3 header as the destination, and then select **Yes**. To cancel, select **No**, and then select **Cancel**.

    ![Copying step contents](https://espec.com/ewcimg/gl/figures/2445926883-S4_3_1-step9-001a.PNG)

12. To copy a range of steps, select the first step and select **Copy Step(s)**. Select the last step in the range, select the destination step, and then select **Yes**. To cancel, select **No**, and then select **Cancel**.
 
    ![Copying a range of steps](https://espec.com/ewcimg/gl/figures/131982083-S4_3_1-step11b.PNG)

13. To delete a range of steps, select the first step and select **Delete Step(s)**. Select the last step in the range, and then select **Yes**. The range may be selected in either direction. To cancel, select **No**, and then select **Cancel**.

    ![Deleting Step 2 and 3](https://espec.com/ewcimg/gl/figures/1018220975-S4_3_1-step13-000a.PNG)

14. To save the program in the current slot, select the Save button indicated by the upper arrow. To save it in the next slot, select the Save button indicated by the lower arrow.

    ![Saving the program](https://espec.com/ewcimg/gl/figures/28056107-S4_2_2-step11-000a.PNG)

| **Reference**: Product Temperature Control |
|-------------------------------------|
| As stated in Step 4, when product temperature control (if available) is On, the system performs product temperature control. The deviation limits are the allowable air temperature deviation from product temperature (P.Temp) set point under P.Temp control mode. The "plus" (+) value will be added to the P.Temp set point to create the "upper" (or High) air temperature limit. The "minus" (-) value will be subtracted from the P.Temp set point to create the "lower" (i.e., Low) air temperature limit. <br><br> When the P.Temp process value is further from the P.Temp set point, the controller will "drive" the air temperature set point to this maximum upper (or lower) deviation limit. As the P.Temp process value gets closer to the P.Temp set point, the air temperature set point will change such that the effect is less than the maximum upper (or lower) deviation limit. <br><br> The High and Low deviation can be adjusted via the **Details** tab by setting the Dev.High and Dev.Low values in the High & Low Limits panel in the appropriate fields. Refer to Section 5.3.3. |

| **Reference**: Dev.High and Dev.Low Limits |
|--------------------------------------------|
| If the operator is unsure of what value to set for the Dev.High and Dev.Low, the following procedure can help to determine the proper temperature offset. **_Note:_** This method requires that the operator has some way of measuring both product and air temperature process values, such as a recorder or a temperature meter. <br><br> (1) Run the chamber with the selected test product to the desired P.Temp set point with product temperature control turned OFF. Run this "test" in constant mode. <br><br> (2) When the air temperature has reached the desired set point, record the temperature difference between the product and the air temperature. This temperature difference will be used as the deviation limit setting. <br><br> (3) Enter the recorded value (from Step 2) into the (+) setting for product heat up. Enter the value into the (-) setting for product cool down. <br><br> (4) Execute this procedure for heat up and cooling cycles in order to determine the upper (+) and lower (-) deviation limits. <br><br> (5) During product temperature control, the response characteristic of control differs depending on the heat capacity, heat-transfer coefficient, and thermal conductivity of the control target specimen. Since the required control parameters are also changed, set the appropriate values accordingly. |

| **Reference**: Setting Refrigeration |
|---------------------------------------------------------------|
| Occasionally, automatic refrigeration control during linear ramping, test  steps may cause non-linear ramping results. If this was observed to be the case, please contact ESPEC North America Inc. customer service for assistance; you will be provided with some guidelines on how to program your test profile to use manual refrigeration control for better ramping. <br><br> Additionally, there are some specific circumstances where you may be required to use manual refrigeration control to run a specific test profile. An example of this kind would be to use manual refrigeration to execute a "pre-chill" function with the refrigeration system of your test chamber. <br><br> This "pre-chill" function can be used to maximize the temperature change rate of the chamber. This setting should be used when transitioning from a set point above ambient to a low temperature. The pre-chill setting is accomplished by setting the manual refrigeration control to 25% output 3-5 minutes before the transition taking place. This will start the refrigeration system and pre-cool the cascade of the system to ensure that maximum capacity is available for the transition. When the temperature transition is started, the refrigeration should be returned to “auto” control. This method can be used in constant mode or program mode operation. <br><br> **_Note:_** When refrigeration is set Auto, the manual setting is not reflected in the operation of the refrigeration system. You cannot change the refrigeration capacity during operation. Set the refrigeration capacity when setting the program prior to operation. |

| **Reference**: Setting Counter Loop (Step-Wise Programming) |
|-------------------------------------|
| In a counter loop, the number of repetitions of a step or group of steps can be configured. The process consists of: (1) Repeating start step (step that is started from the second time around and continues there after), (2) Repeating end step, (3) Repeat cycle <br><br> When counter setup is enabled, steps from the start step (1) through the end step (2) are repeated until the repeat cycle count (3) is completed. To set up counter, select the start step and end step (with step number 2 and greater) to mark the loop. The loop count sets the condition to repeat these steps until the number of loops is met. The conditions for selecting start step and end step are: <br><br> (A) 1 &le; start step &lt; number of registered steps <br><br> (B) Repeating start step &lt; repeating end step; end step &gt; 1 <br><br> (C) There is no limit set for the number of repeat cycle. <br><br> **_Note:_** The total number of operations resulting from the repeating start step (1) to the repeating end step (2) is the number of repeat cycle (3) plus 1. This means the first loop must be completed before the repeat cycle commences. Therefore, if step 1 and step 3 are to repeat five times, the input number of cycle is four (i.e., 4 + 1). Non-continuous steps can be marked to be executed repeatedly. Multiple loops (or counters) can exist within a program.  <br><br> In the Step-Wise Program editor, each counter loop is marked with a bracket that covers the start step and end step. To mark the start step, select the desired step and invoke the **Details** subpage to configure the counter. <br><br> Refer to Section 5.3.2 for details on counter setup in Table-Wise Programming. |

The following are few examples and guidelines on how to set up counters in a program. **_Note:_** Counter A and Counter B are simply counter labels. The GL Controller supports multiple counters in a single program. Thus Counter A, Counter B, Counter C, etc., can be used to identify each individual counter. 

**Example 1:** Two counters in a program, each contains a group of steps, can be set up such that they perform the loop independently in the order that they appear (from left to right in the diagram). 

![Two separate counters in a program](https://espec.com/ewcimg/german/figures/S5_3_1-counter-ex1-de001.png)

The following figure depicts the actual markings of these two separate counters within the program. 

![Actual program containing two separate coutners](https://espec.com/ewcimg/gl/figures/3647257293-S5_3_1-counter-ex1-002.PNG)  

To study the behavior and output of the above program, perform the following steps. 

**_Procedure_**: 

1. Create program as shown above (via the Setup menu).
2. Save the program
3. Execute the program (via the Operate Mode menu)
4. Access the Monitor menu
5. Select Subpage 3

**Example 2:** Two counters nested in a program; the inner counter (Counter B) is performed first inside Counter A.

![Two separate counters nested within the program](https://espec.com/ewcimg/german/figures/S5_3_1-counter-ex2-de001.png)

The following figure depicts the actual markings of these two separate counters nested inside the program.

![Actual program containing two nested counters](https://espec.com/ewcimg/gl/figures/1348622529-S5_3_1-counter-ex2-002.PNG)

**Example 3:** On paper, two counters nested inside one another on the same start and end steps can be considered as "combining" the number of cycles.

![Two separate counters combine the total number of cycles](https://espec.com/ewcimg/german/figures/S5_3_1-counter-ex3-de001.png)

In actual programming, these two counters are nothing more than the combined number of cycles, thus, using a single loop to achieve the goal by repeating the number cycles 9 (6+3) times.

**Example 4:** Here is an example of an unusual counter setup which should be avoided. Logically, it is an impossible setup in which the start steps and end steps of the two counters intersecting one another. With the GL Controller, it is not an impossible but an abnormal setup. To avoid unpredictable program behavior and outcome, no two (or more) counters should be configured with their start steps and end steps intersecting each other, as shown below.    

![An impossible counter nesting](https://espec.com/ewcimg/german/figures/S5_3_1-counter-ex4-de001.png)

The following figure depicts the actual markings of these two separate counters intersecting their start steps and end steps which form a strange outcome during program execution.  

![Counter markings that cross start-stop steps](https://espec.com/ewcimg/gl/figures/2270811692-S5_3_1-counter-ex4-001a.PNG) 

The program starts from Step 1 to Step 5; these steps are marked by counter 1. When it reaches Step 5, it returns to Step 1 to repeat the cycle marked by that counter (loop 1). Once it completes the cycle at Step 5, it proceeds to Step 6 in the second counter and continues to Step 9. Then it returns to Step 3 to repeat its cycle marked by counter 2. Here is where weird things start to behave: when it reaches Step 5, it returns to Step 1 for counter 1 again until the number cycle is fulfilled (in this case one time). Then it moves to Step 6 and continues to Step 9 until its cycle is complete. It then continues to the next step (Step 10). This weird behavior is depicted in the following figure, with all the steps carried out during execution mapped at the bottom of the screenshot, where both counters repeat the loop once (a total of two cycles in each counter).        

![Trace of steps executed in disordered behavior](https://espec.com/ewcimg/gl/figures/2286653660-S5_3_1-counter-ex4-002.PNG)

**Example 5**: Two loops overlapping each other by the end step of the first and the start step of the second loop. Since the repeat cycle marked by each counter is controlled by the end step, a strange behavior occurs when loop 2 returns to its start step that also marks the end step of loop 1. 

![Two counters with end step and start step locked in together](https://espec.com/ewcimg/gl/figures/3968327399-S5_3_1-counter-ex5-001.PNG)

Program starts with Step 1; when it reaches Step 3, it returns to Step 1 to complete the first loop (counter 1). When the repeat cycle is complete at Step 3, program continues to Step 4 through Step 6, which it then returns to Step 3 to complete the cycle required in counter 2. However, Step 3 marks the repeat cycle for counter 1, which the program must loop back to Step 1. This means every time counter 2 needs to complete its cycle by returning to Step 3, the program is forced to execute counter 1 repeat cycle.

**Bottom Line:** Program structures in Example 4 and 5 should be avoided. 

### 5.3.2 Table-Wise Programming

With Table-Wise Programming, each program step is displayed as a separate row. The columns provide settings for duration, temperature, product temperature control, humidity, ramp and soak control, refrigeration, time signals, and counters.

![Creating program using table option](https://espec.com/ewcimg/gl/figures/128661161-S4_2_2-create-prgm-table-wise-001a.PNG)

***Note:*** This procedure applies to both the GL Controller HMI and the web-based UI. When using the web-based UI, begin with Step 2.

**_Procedure_**:

1. If the GL Controller System is off, set the main power breaker to **ON**. The touchscreen starts within approximately one minute. If the system is already on, proceed to Step 2.

2. Select **Set Mode** on the Menu Bar or home page.

3. Select the plus symbol in the Program 1 slot (first arrow), and then select **Editor** (pen icon) in the pop-up window (second arrow).

    ![Selecting Table-wise program editor](https://espec.com/ewcimg/gl/figures/3607149254-S5_3_2-step3-002a.PNG)

4. Select the Table-Wise tab (1) to open the table-wise editor. The program begins with Step 1. Some parameters, such as **High/Low Dev.**, are predefined on the **Details** tab.

    ![Creating program using table option](https://espec.com/ewcimg/gl/figures/765730781-S4_3_2-step4-002b.PNG)

5. Configure Step 1 as follows:

   * Enter the temperature and humidity set points.
   * Enter the duration in hours, minutes, and seconds.
   * Select the temperature, humidity, and refrigeration control modes.
   * Select the checkbox for each time signal to be turned on. Clear the checkbox to turn the signal off.

    ![Complete instructions in Step 1](https://espec.com/ewcimg/gl/figures/2813460863-S4_3_2-step5-002a.PNG)

6. Select **Append**, and then configure the required parameters for Step 2. Repeat this process to add more steps. The following figure shows a five-step program.

    ![Five program steps have been created.](https://espec.com/ewcimg/gl/figures/3810732043-S4_3_2-step6-002.PNG)

7. To insert a step, select an input field in the applicable row to open the **step manipulation** menu. Select **Add Above** (+) or **Add Below** (+) to insert a step above or below the selected step.

    ![Inserting steps in between existing steps](https://espec.com/ewcimg/gl/figures/3446697236-S4_3_2-step7-002a.PNG)

8. To delete a step, select an input field in the applicable row, and then select **Delete** (X) from the **step manipulation** menu.

    ![Deleting steps using the X button](https://espec.com/ewcimg/gl/figures/2061477884-S4_3_2-step8-003ab.PNG)

9. To save the program in the current slot, select the **Save** button indicated by callout 1. To save the program in the next slot, select the **Save** button indicated by callout 2.

    ![Saving current program](https://espec.com/ewcimg/gl/figures/1955823295-S4_3_2-step9-003a.PNG)


| **Reference**: Setting Counter Loop (Table-Wise Programming) |
|-------------------------------------|
| In the Table-Wise Program editor, each counter is created by the count number placed in the desired step marked as the end step for that counter (loop). The counter setup process is easier to manage than that for the Step-Wise Program Editor: select a desired step to mark the end step for the counter; input the number of repeat cycles, then set the start step. The principles of counter setup remain the same. Refer to Section 5.3.6 for examples on counter setup. |
    
### 5.3.3 Details 

The Details tab provides program-level settings, including the program name, start conditions, end mode, absolute limits, deviation limits, and deviation soak control. The Abs. High and Abs. Low settings define the allowable input range within the temperature and humidity ranges supported by the equipment. The tab also provides Dev. High, Dev. Low, and Dev. Soak Ctrl. settings.

![Detail page of program creation](https://espec.com/ewcimg/gl/figures/1432725829-S4_2_2-create-prgm-detail-wise-001a.PNG)

The **Details** tab contains four separate panels to provide further control and operation of the program. 

![Configuring options in program features and modes](https://espec.com/ewcimg/gl/figures/3522713967-S4_3_3-details-page-001ab.PNG)

**Program Name:** Enter or edit the program name, and then save the changes. If no name is entered, the system assigns a default name in the format Program #?, where ? is the program’s sequence number.

**Program Start Conditions:** Defines the starting values for ramp control in Step 1. Enable Temp and/or Humi, as applicable. Select Process Value to begin the ramp from the current temperature or humidity in the test area. Select Set Point and enter a value to begin the ramp from a specified temperature or humidity. The following figure shows the Temp and Humi start conditions configured with set-point values. 

![Set start conditions for Temp and/or Humi](https://espec.com/ewcimg/gl/figures/1759555740-temp-humi-start-conditions-001.PNG)

During ramp operation, the temperature or humidity changes from the previous step’s set point to the current step’s set point at the calculated ramp rate. For Step 1, the previous set point is the value defined by the program start condition.

![Graphs of ramp operation and conditions from Step 1](https://espec.com/ewcimg/german/figures/S5_3_3-start-cond-de001.png)

Ramp control is not performed under the following conditions:

1. The corresponding Temp or Humi start condition is set to OFF for Step 1.
2. Humidity control was set to OFF in the previous step when humidity ramp control is selected.

**Program End Mode:** Specifies the operation performed after the program ends. The available options are:

* Stop chamber operation.
* Hold the conditions from the final step.
* Start Constant 1, 2, or 3.
* Start a selected step in another program.

The default end mode is Stop, which stops chamber operation when the program ends. To select another end mode, select the corresponding option.

To start another program after the current program ends, perform the following procedure.

**_Procedure_**: 

1. Select Program.
2. Select the program name and step number button.
3. In the Select a Program window, select the program, and then select **Accept**.
4. In the Select Program Step window, select the starting step, and then select **Accept**. Step 1 is selected by default.
5. Select Save.

**High & Low Limits:** The Abs. High and Abs. Low settings define the range of temperature and humidity set points that can be entered on the Program Setup page. These settings are similar to those on the Constant Setup page described in Section 4.4.

The settings also establish the upper and lower protection limits for chamber operation. If the temperature in the test area rises above Abs. High or falls below Abs. Low, the system issues an alarm and stops operation. The following figure illustrates both conditions.

![High/Low limit setup condition](https://espec.com/ewcimg/german/figures/S5_3_3-HL-graph-de001.png)

The protection settings operate as follows:

**Abs High and Abs Low:** Criteria used for performing protection in the test area. Set values greater than the temperature set points in the test area by 10 &deg;C or more. If the equipment detects a fault condition, the equipment stops operation after issuing an alarm. 

**Upper Deviation:** Criteria used for performing for specimens. Change the setting depending on the test specimen. If the equipment detects a deviation fault, the equipment stops the header (humidifier) after issuing a warning. When the temperature in the test area decreases to the temperature set point, the equipment returns to the normal control.

### 5.3.4 Example 1: Creating Program using Step-Wise Method

The following procedure outlines the steps to create a program using the Step-Wise method. The program will consist of 15 steps. Operation time, temperature and humidity set point values are listed in the following table. 

| Step No. | Temp | Humi | Refrig |
|----|------|------|--------|
|1         | 85   | 10   | Auto   |
|2         | 60   | 10   | Auto   |
|3         | 40   | 20   | Auto   |
|4         | 20   | 45   | Auto   |
|5         | 10   | 80   | Auto   |
|6         | 10   | 90   | Auto   |
|7         | 15   | 98   | Auto   |
|8         | 30   | 50   | Auto   |
|9         | 30   | 65   | Auto   |
|10        | 40   | 98   | Auto   |
|11        | 70   | 50   | Auto   |
|12        | 85   | 85   | Auto   |
|13        | 85   | 98   | Auto   |
|14        | 83   | 10   | Auto   |
|15        | 23   | OFF  | Auto   |

The procedure assumes the chamber has already been turned On, and the GL Controller System starts from its home page. If the chamber is not yet turned On, set the main power breaker in the ON position. Within a minute, the touch-screen display will come on. The system automatically logs in using the default user account (localhost) to operate the chamber. 

![Operating Panel at Startup](https://espec.com/ewcimg/gl/figures/2850490313-S6_2_3-step0.PNG)

**_Procedure_**:

1. Select the Menu button (1) in the status bar. Check to confirm the floating keyboard is enabled. A diagonal bar over the keyboard indicates it is disabled. Select the keyboard (2) to enable it. Select **Set Mode** (3) to access the **Set Mode** page. 

    ![Enable the floating keyboard in the system menu](https://espec.com/ewcimg/gl/figures/4051585419-S6_2_3-step1.PNG)

2. Select **Program 1** panel (see top arrow), then select the Edit button (see bottom arrow) in the pop-up window to access Program 1 edit page for programming. 

    ![Select Program 1 for profile creation](https://espec.com/ewcimg/gl/figures/3607149254-S5_3_2-step3-002a.PNG)

3. The step-wise editing page (intended for this example) is displayed by default with Step 1, unedited with 0 operation time and empty trend graph at the bottom. Select the Step 1 body (see arrow) to access its editing template.  

    ![Accessing Step 1 of program](https://espec.com/ewcimg/gl/figures/3115392718-S6_2_3-step4.PNG)

4. Select the **Temp** box (see arrow) and enter 85. Select **Enable** (see arrow) under Humi to turn it on and adjust set value (from 5) to 10 RH. Set operation time to 1 hour: **Hrs** to 1, **Mins** and **Secs** to 0. Step 1 summary page is shown in the right for reference. The first nine time signals are set to Off (unselected).  

    ![Creating Step 1; setting Temp value and duration](https://espec.com/ewcimg/gl/figures/2365826148-S4_3_4-step4-000c.PNG)

5. By default, refrigeration is set to Auto and time signals are set to Off. Select the **Details** button at the bottom of Step 1 summary page (refer to the above figure and/or see arrow in the following figure) to confirm refrigeration and time signals settings. Select the checkmark (see arrow) to complete Step 1 programming. **_Note_**: The right/left buttons are for navigating through program steps forward or backward. Since only one step is being created thus far, these buttons are not yet fully operational. 

    ![Confirm refrigeration and time signals configuration](https://espec.com/ewcimg/gl/figures/680538036-S4_3_4-step5-003ab.PNG)

6. Select the **Details Page** (see arrow) to access program details page for configuring program start/stop mode, Absolute High/Low limits for temperature and humidity. **_Note_**: The slider bar and left/right paging buttons are for traversing through program steps. 

    ![Accessing detail page of Step 1](https://espec.com/ewcimg/gl/figures/1996146587-S4_3_4-step5-002a.PNG)

7. The default program name is **Program 1**. Select the program name field (see arrow) and enter **Humidity Points** for program name. By default, program start mode consists of both temperature and humidity without initial set point values, which means the chamber will raise ambient temperature (inside the chamber) to the set point specified in Step 1. Program will stop when it completes all the steps. Adjust the Absolute High and Low Limits (see arrows) for temperature values as desired. **_Note_**: The High/Low limits only affect the current program being edited; they will not affect any other programs or constant modes. Select the **Save** button (see arrow) to save the settings. 
 
    ![Set Program name and temp/humi high/low limits](https://espec.com/ewcimg/gl/figures/87363343-S6_2_3-step8a.PNG)

    **_Note:_** The high/low limit values cannot be set to a value greater than the default high/low limit values set at the factory. Refer to the following figure for detail.  

    ![Absolute high/low Limit and UPPER Deviation Limit of Temperature](https://espec.com/ewcimg/german/figures/S5_3_3-abs-hl-graph-de001.png)

    **Absolute high/low temperature limits**: These settings are designed to protect the chamber against thermal damage. Set the values to at least 10 &deg;C higher/lower than the target temperature. When tripped, an alarm is generated and the chamber stops running. 

    **Upper deviation temperature limit**: This setting is designed to protect specimens against damage by heat. It also triggers a safety device inside the chamber, which causes the heater output to set at 0% output. When temperature returns within range, normal control is restored automatically.   

    **Absolute high/low temperature limits**: These settings are designed to protect the specimens against humidity damage. When tripped, it triggers a safety device inside the chamber. Absolute high will cause the humidity heater to go to 0% output. When humidity returns within range, normal control is restored automatically. 

8. The following table outlines the detailed elements for the remaining 14 steps. Repeat Steps 3 through 5 to complete these steps using values in the table. 
9. The completed program is illustrated in the following figure. The slider bar and paging buttons can now to be used to traverse between program steps. The trend graph illustrates the output of the program, showing what the program will do when it is executed. This trend graph is extremely useful for previewing the program output to study its results. Select the **Save** button (top arrow) to save the program in the current slot (i.e., Program 1). **_Note_**: The **Save As** button (middle arrow) can be used to save the program in a different slot. The reverse button (last arrow) can be used to cancel or revert the action.  

    ![Program 1 with 15 steps](https://espec.com/ewcimg/gl/figures/2752159224-S4_3_4-step9-000a.PNG)

10. Select Yes to confirm the action (saving). Program 1 is now saved in slot 1.   

    ![Saving Program 1](https://espec.com/ewcimg/gl/figures/2410566821-S4_3_4-step10-000.PNG)


### 5.3.5 Example 2: Creating Program using Table-Wise Method

The following procedure outlines the steps to create a program using the Table-Wise method. The program will consist of 8 steps, with operation time, temperature and humidity set point values listed in the following table. Program 2 (in slot 2) will be used to create the program.  

| Step No. | Temp | Humi | Refrig |
|----|------|------|--------|
|1         | 85   | 10   | Auto   |
|2         | 60   | 10   | Auto   |
|3         | 40   | 20   | Auto   |
|4         | 20   | 45   | Auto   |
|5         | 10   | 80   | Auto   |
|6         | 10   | 90   | Auto   |
|7         | 15   | 98   | Auto   |
|8         | 23   | OFF  | Auto   |

The procedure assumes the chamber has already been turned On, and the GL Controller System starts from its home page. If the chamber is not yet turned On, set the main power breaker in the ON position. Within a minute, the touch-screen display will come on. The system automatically logs in using the default user account (localhost) to operate the chamber. 

![Operating Panel at Startup](https://espec.com/ewcimg/gl/figures/2850490313-S6_2_3-step0.PNG)

**_Procedure_**:

1. Select the Menu button (1) in the status bar. Check to confirm the floating keyboard is enabled. A diagonal bar over the keyboard indicates it is disabled. Select the keyboard (2) to enable it. Select **Set Mode** (3) to access the **Set Mode** page. 

    ![Enable the floating keyboard in the system menu](https://espec.com/ewcimg/gl/figures/4051585419-S6_2_3-step1.PNG)

2. Select **Program 2** panel (see top arrow), then select the Edit button (see bottom arrow) in the pop-up window to access Program 2 edit page for programming. 

    ![Select Program 2 for profile creation](https://espec.com/ewcimg/gl/figures/103476112-S5_3_5-step2-002a.PNG)

3. Select the Table-wise editing page (see arrow) to display the program edit table. 

    ![Selecting Table-Wise programming method](https://espec.com/ewcimg/gl/figures/2698228481-S4_3_5-step3-000a.PNG)

4. Edit Step 1 by entering the values as indicated by the four arrows. By default, humidity mode is set to Off. Select the down arrow icon (see arrow) to select On from the menu and enter 10 for humidity set point. The rest of the parameters are set by default. Select the **Append** button (see arrow) to add Step 2 and proceed to the next step. 

    ![Edit Step 1 of Program 2](https://espec.com/ewcimg/gl/figures/482900626-S4_3_5-step4-001a.PNG)

5. Complete Step 2 of the program by editing the temperature set point to 60 (refer to the table above); the rest of the values and parameters remain the same (as in Step 1). 

    ![Complete Step 2 of the program](https://espec.com/ewcimg/gl/figures/2936436928-S4_3_5-step5-000.PNG)

6. Use the values in the above table to complete the remaining 6 steps in the program, as depicted below. The default settings for program start/stop modes are identical to those in Section 5.3.4; and they will be used here also and therefore no need to access the **Details** page (with the exception if program name needs editing). The vertical slider bar and paging buttons (on the right) can be used to traverse through program steps for editing. The horizontal slider bar has two small arrows. The right arrow slides the table leftwards to display the remaining time signals; the left arrow slides back the table. Select the **Save** button to save the program.        

    ![Program 2 completion](https://espec.com/ewcimg/gl/figures/2812727144-S4_3_5-step6-000a.PNG)

7. Program 2 is now saved. 

### 5.3.6 Example 3: Setting Multiple Counters in a Program

In this example, we illustrate how to set up multiple counters in a program, using Step-Wise and Table-Wise method. The main focus is how to set up counters, giving less attention to temperature (humidity) or other options; we specify the duration for each step with 2 minutes. The following table lists two counters: (1) Counter 1 (Step 1 through Step 3) repeats the cycle one time; (2) Counter 2, with start step at Step 5 and end step at Step 9, repeats the cycle 3 times.

| Step No.| Time  | Temp | Humi  | Refrig | Start Step | End Step| Counter | 
|----|-------|------|-------|--------|-------|-------|----|
|1   | 2 min | 21   | Off   | Auto   |  yes  |       |    |
|2   | 2 min | 30   | Off   | Auto   |       |       |    |
|2   | 2 min | 30   | Off   | Auto   |       |       |    |
|3   | 2 min | 35   | Off   | Auto   |       |  yes  |  1 |
|4   | 2 min | 30   | Off   | Auto   |       |       |    |
|5   | 2 min | 35   | Off   | Auto   |  yes  |       |    |
|6   | 2 min | 21   | Off   | Auto   |       |       |    |
|7   | 2 min | 30   | Off   | Auto   |       |       |    |
|8   | 2 min | 35   | Off   | Auto   |       |       |    |
|9   | 2 min | 30   | Off   | Auto   |       |  yes  |  3 |
|10  | 2 min | 21   | Off   | Auto   |       |       |    |

Refer to Section 5.3.4 on how to create a program that consists of 10 steps with the specified temperature and refrigeration, with humidity feature disabled. The table above (without counters) produces the following: 

![Program without counters](https://espec.com/ewcimg/gl/figures/2317935606-S5_3_6-image-001.PNG)

**_Procedure_**: Step-Wise Method 

1. Select the body of Step 3 (see arrow).

    ![Setting counter with Step 3 as the end step](https://espec.com/ewcimg/gl/figures/1447191847-S5_3_6-step2-table-wise-001a.PNG)

2. Select the Details button (see arrow in figure below). 
3. Enter 1 in the Count field (see arrow). **_Note:_** By default Step 1 is selected for Start Step.

    ![Setting Counter 1 with repeat cycle at Step 3](https://espec.com/ewcimg/gl/figures/3059144716-S5_3_6-step3-step-wise-prog-001a.PNG)
 
4. Select the checkmark button in the step panel (below the Details button).
5. Select the body of Step 9, followed by the Details button. 
6. Enter 3 in the Count field (see arrow).

    ![Setting Counter 2 with repeat cycle at Step 9](https://espec.com/ewcimg/gl/figures/2869678099-S5_3_6-step6-step-wise-prog-001a.PNG) 
 
7. Enter 5 in the Start Step field (see arrow in above figure). 
8. Select the checkmark button.
9. Select **Save**, followed by Yes, to save the changes. 

**_Note:_** To remove a counter, open a program in the Step-Wise editor. Select the end step of the counter; access the Details page in the step panel, reset the number in the Count field to 0, select the checkmark button to apply the changes and save the program. For the above procedure, select the body of Step 3, followed by the Details button in the step panel, then reset the number in the Count field to 0 and select the checkmark button. Repeat the procedure for the next counter. Save the changes via the **Save** button. 

**_Procedure_**: Table-Wise Method 

1. Switch the editor to Table-Wise method (see arrow).

    ![Switching to table-wise editing](https://espec.com/ewcimg/gl/figures/2540780506-S5_3_6-example-step1-001a.PNG)
 
2. Select the Count column (under Counter) on Step 3 and enter 1 in the cell (see arrow). **_Note:_** By default, 1 is selected for the start step (in the Step cell, see arrow).

    ![Selecting end step of first counter](https://espec.com/ewcimg/gl/figures/2074568092-S5_3_6-example-step2-001a.PNG)

3. Select the Count column (under Counter) on Step 9 and enter 2 in the cell (see arrow). Enter 5 in the Step cell for start step (see arrow).

    ![selecting end step of second counter](https://espec.com/ewcimg/gl/figures/3200941779-S5_3_6-example-step3-001a.PNG)

4. Select **Save** (in the secondary menu), followed by Yes to save the changes. 


**_Note:_** To remove the counters, open the program in the Table-Wise editor and remove the count numbers 1 and 3, respectively, from under the Count fields and select **Save**.

## 5.4 Managing a Program: Export, Import and All That

Several operation options are available for managing programs in the GL Controller. They include Import, Export, Copy, Move or Swap, Rename, Edit, Preview and Delete. These operations can be performed during any chamber operating mode. 

The following figure depicts a chamber operating in program mode, currently executing Program 1 (see Section 5.3.4). Technically, when a program is executed, the GL Controller System loads that program into its memory for execution. This means Program 1 (saved in the secondary storage) can be manipulated as shown by the editing options in the pop-up menu. Notice how slot 3 provides only two options (Editor and Import) compared to slots 1 and 2. 

![Editing, Exporting, Importing options](https://espec.com/ewcimg/gl/figures/828421102-S5_4-import-export-opt-001a.PNG)

The following table lists the available options for managing and handling programs. Program step(s) manipulation will be discussed in Section 5.5. 

| Name | Description  |
|------|----------------------|
| Import | Copy program from external device (USB) into the GL Controller storage   |
| Export | Export selected program to an external USB device (or stored on a local device that accesses the GL Controller remotely). Program can be exported in JSON or MS Excel via the appropriate icon. |
| Copy   | Program and its contents can be copied into a new location | 
| Move/Swap | Programs can be moved or swapped in different slots | 
| Rename | Program name can be quickly edited via this button |
| Editor | Open selected program in editor mode |
| Preview | Program can be quickly previewed in trend graph via a step-by-step temp/humi output |
| Delete | Program can be purged from the GL Controller storage |

### 5.4.1 Exporting a Program 

Programs can be exported to a USB device for backup or stored on a local device that accesses the GL Controller remotely (via a Web browser). As depicted in the following figure, program can be exported in JSON, MS Excel or ESPEC Corp. GL compatibility mode via the appropriate icon.  

![Three export options are available](https://espec.com/ewcimg/gl/figures/1888251991-S5_4-import-export-003a.PNG)

| No. | Description | 
|---|------------------|
| 1   | Export in JSON file for ESPEC North America, Inc. | 
| 2   | Export in MS Excel file | 
| 3   | Export in ESPEC CORP. GL compatibility mode | 

Program filename begins with chamber model and program slot number; e.g., **GL-EPX-2-RM_program_1**.  The following procedure outlines the steps to export Program 1 (created in Section 5.3.4) to a USB device (via the HMI). 

**_Procedure_**: 

1. Plug in a USB device into the USB port (see arrow) at the front of the chamber. 

    ![External ports](https://espec.com/ewcimg/gl/figures/1703896270-S5_4_1N-external-ports-001a.PNG)    

2. Select **Set Mode** 

3. Select **Program 1**

    ![Exporting Program 1](https://espec.com/ewcimg/gl/figures/692073832-S5_4_1-step4-001a.PNG)

4. Export Options: 

   - **JSON Format (ESPEC North America, Inc)**: Select the export button (see arrow 1 in the previous figure). Program will be automatically stored in the external USB device. Program filename will be: **GL-model_program_1.json** 

   - **MS Excel**: Select the Excel (X) icon to download the program in MS Excel file. Program will be saved with *.xlsx* extension. 

   - **ESPEC CORP. GL Compatibility mode**: Select the JSON (<>) file icon to download the program. Program filename will be: **GL-model_program_1.json**


### 5.4.2 Importing a Program 

Programs can be imported into the GL Controller, as long as the format of the program structure is in the JSON format accepted by the GL Controller System. To avoid loading issues, imported programs should be those that were originally exported out of the GL Controller. 

Imported programs can be created or edited outside of the GL Controller in JSON format, as long as they bear the structure required by the GL Controller programming system. For this reason, program(s) created by the GL Controller System should be used as a template or a model to produce new programs for importing into the GL Controller System. 

**_Procedure_**: 

1. Plug in a USB device into the USB port (see arrow) at the front of the chamber. 

    ![External ports](https://espec.com/ewcimg/gl/figures/1703896270-S5_4_1N-external-ports-001a.PNG)

2. Select **Set Mode** 

3. Select **Program 3**

    ![Importing Program 3](https://espec.com/ewcimg/gl/figures/3508985049-S5_4_2-image-001a.PNG)

4. A USB folder will be open. Browse the folder to select and import the program. 

5. The imported program is now stored in slot 3. 

    ![Imported program in Slot 3](https://espec.com/ewcimg/gl/figures/1493040258-S4_4_2-step6-00-.PNG)


### 5.4.3 Moving/Swapping a Program 

A program can be relocated (moved) into a new slot. For demonstration, Program 3 will be moved into slot 4. 


**_Procedure_**: 

1. Select Program 3 (see top arrow). Select **Move/Swap** button in the Program 3 drop-down panel (see arrow).  

    ![Selecting Program 3 for Move/Swap operation](https://espec.com/ewcimg/gl/figures/2943978485-S5_4_3-step1-003a.PNG)

2. The blue pop-up notification (in lower right) indicates Program 3 has been selected for Move/Swap operation. To cancel the action, select **Cancel** in the notification. **_Note:_** Moving over to a different menu will also cancel the Move/Swap action. Select Program 4 (see arrow) to move Program 3 in 4. 

    ![Select Program 4 to move Program 3 in](https://espec.com/ewcimg/gl/figures/511542172-S5_4_3-step3-001a.PNG)

3. Confirm the action with Yes in the dialog box.

    ![Confirm the Move action](https://espec.com/ewcimg/gl/figures/4087364197-S5_4_3-step4-001.PNG)

4. Program 3 has been move into Program 4. Slot 3 is now empty, as shown in the figure.

    ![Program 3 has been move and slot3 is now empty](https://espec.com/ewcimg/gl/figures/534048827-S5_4_3-step5-001.PNG) 


### 5.4.4 Renaming a Program 

A program can be renamed to something more descriptive. For demonstration, Program 2 will be renamed to "TempTest" that actually describes its program purpose. 

**_Procedure_**: 

1. Select Program 2 (see arrow). Select **Rename** button in the Program 2 drop-down panel (see arrow). 

    ![Rename Program 2](https://espec.com/ewcimg/gl/figures/2459717929-S5_4_4-step1-002a.PNG)

2. Clear the "Program 2" and enter "TempTest", then select Ok. To cancel the action, select **Cancel**. **_Note:_** Moving over to a different menu will also cancel the Rename action.

    ![Edit program name](https://espec.com/ewcimg/gl/figures/4022731286-S5_4_4-step2-002.PNG)

3. Program 2 has been renamed to "TempTest", as shown in the figure. 

    ![Program 2 has been renamed.](https://espec.com/ewcimg/gl/figures/395812864-S5_4_4-step3-001.PNG)

### 5.4.5 Previewing a Program 

A program can be previewed using the **Preview** button in the program drop-down panel. For demonstration, Program 4 (Humidity Fluctuation) will be selected for preview.

**_Procedure_**: 

1. Select Program 4 (see arrow). Select **Preview** button in the Program 4 drop-down panel (see arrow). 

    ![Selecting Program 4 for preview](https://espec.com/ewcimg/gl/figures/1150784192-S5_4_5-step1-002a.PNG)

2. By default, contents of Program 4 are displayed for preview in Step-Wise mode. Select Table-Wise option to display Program 4 in that mode. **_Note:_** In preview mode, program and its contents cannot be edited or changed. 

    ![Program 4 in preview mode](https://espec.com/ewcimg/gl/figures/3001426492-S5_4_5-step2-001.PNG)

3. Select the **Back** button (in the secondary menu) to return to Program Setup.  

### 5.4.6 Deleting a Program 

A program can be deleted from the program list. For demonstration, Program 4 (Humidity Fluctuation) will be selected for removal.

**_Procedure_**: 

1. Select Program 4 (see arrow). Select **Delete** button in the Program 4 drop-down panel (see arrow). 

    ![Selecting Program 4 for removal from the program list](https://espec.com/ewcimg/gl/figures/2644696631-S5_4_6-step1-002a.PNG)

2. Program 4 (and its slot) is immediately removed from the list, along with empty slot 5, leaving just slot 3 ready to be populated by a new program. 

    ![Slots prior to slot 4 are available](https://espec.com/ewcimg/gl/figures/3848750984-S5_4_6-step2-001a.PNG)

## 5.5 Editing a Program 

This section describes how to open an existing program for viewing and editing. Changes made in the program can be saved back into the slot (using Save); they can also be saved as a new program to occupy a new slot (with Save As). The editing features include delete, move, insert, copy, cut and paste range of steps. By default, the program editor operates in Step-Wise editing mode. 

### 5.5.1 Deleting Steps in a Program 

Program steps can be removed as individual step or in a range of steps. For demonstration, Program 2 ("TempTest") will be selected to remove a single step, followed by removing a range of steps. Program 2 consists of 13 steps. Step 2 will be removed as a single step; step 5 through step 7 will be removed as a range of steps. 

**_Note:_** To prepare Program 2 to contain 13 steps to follow along with this demonstration, refer to Section 5.3.4. It is not necessary to use slot 2 (Program 2); any available slot will work. 

**_Procedure_**: Delete Step 2 in the Program

1. If the GL Controller System is already on, proceed to Step 2. Otherwise, set the main power breaker in the ON position. Within a minute, the HMI will come on.

2. Select **Set Mode** in the Menu Bar or the **Set Mode** button in the home page.

3. Select Program 2 (see top arrow), followed by the **Editor** button in the Program 2 drop-down panel. 

    ![Selecting Program 2 for editing](https://espec.com/ewcimg/gl/figures/1494949465-S5_5_1-step3-002ab.PNG)

4. Select Step 2 header (see top arrow), followed by the **Delete** button in the drop-down panel (bottom arrow).

    ![Selecting Step 2 in the program](https://espec.com/ewcimg/gl/figures/442520040-S5_5_1-step4-001a.PNG)

5. Select Step 2 header again (see top arrow) to mark the range of steps for deletion, as instructed in the blue pop-up notification (bottom right). Select Yes to confirm the action in the pop-up dialog box. To cancel the current action, select No in the dialog box, followed by the **Cancel** button in the blue pop-up notification (lower right). **_Note:_** Moving over to a different menu (e.g., Table-Wise editing page) will also cancel the current action.  
    
    ![Marking Step 2 for deletion](https://espec.com/ewcimg/gl/figures/4207147614-S5_5_1-step5-001a.PNG)

6. Step 2 is removed immediately; and Step 3 now becomes Step 2 (as can be verified by their parameters). Select the **Save** button, followed by Yes in the dialog box, to write the changes back into slot 2.   

    ![Saving the changes in Program 2](https://espec.com/ewcimg/gl/figures/1660515446-S5_5_1-step6-001a.PNG)


**_Procedure_**: Delete Step 5 through 7 in the Program

1. Continuing from the previous procedure, select Step 5 header (see arrow), followed by the **Delete** button in the drop-down panel. 

    ![Selecting Step 5 to set range of step removal](https://espec.com/ewcimg/gl/figures/2020061316-S5_5_1-step1a-002a.PNG)

2. Select Step 7 (see arrow) to mark the range of steps for deletion.  

    ![Selecting Step 7 to mark selection](https://espec.com/ewcimg/gl/figures/2633614511-S5_5_1-step2a-002a.PNG)

3. Select Yes to confirm the action. 

    ![Confirm step 5-7 removal](https://espec.com/ewcimg/gl/figures/2810292390-S5_5_1-step3a-002a.PNG)

4. Step 5 through 7 are removed immediately, as shown in the following figure. Select Save (see arrow) to save the changes in the program. 

    ![Save changes to the program](https://espec.com/ewcimg/gl/figures/3179553772-S5_5_1-step4a-003a.PNG)

### 5.5.2 Moving Steps in a Program  

Program step(s) can be moved to a different location, such as before or after a certain step in the program with the **Move Before** or **Move After** button. These buttons allow a selected step to be swapped with its neighboring steps. For example, if Step 3 is selected and the **Move After** button is selected, Step 3 and Step 4 swap their positions (with Step 3 now becoming Step 4 and vice versa). If the **Move After** is selected again, Step 4 and Step 5 are swapped. This process can be repeated until a desired location for Step 3 is met.  The procedure is straight-forward.

**_Procedure_**:

1. Access the **Set Mode** menu.
2. Select the desired program on the program list, followed by the **Editor** button in the drop-down panel.
3. Select the desired step to mark selection.
4. Select the **Move Before** or **Move After** button in the drop-down panel to relocate the selected step.
5. Close the drop-down panel.
6. Save the changes. 

Program 2 from Section 5.5.1 is used for demonstration. The original steps and their locations are depicted in the following figure. 

![Contents of Program 2](https://espec.com/ewcimg/gl/figures/3572524222-S5_5_2-orig-image.PNG)

**_Procedure_**: Move Step 3 to after Step 6. 

1. Assuming this activity is continued from Section 5.5.1, proceed to the next step (Step 2). Otherwise, if the GL Chamber is already On, select **Set Mode** in the Menu Bar or the **Set Mode** button in the home page. Select **Program 2**, followed by the **Editor** button in the drop-down panel.
2. Select Step 3 (see top arrow). The drop-down panel appears. **_Note:_** To cancel current operation, select X to close out the drop-down panel.

    ![Selecting Step 3 to be moved](https://espec.com/ewcimg/gl/figures/1702048269-S5_5_2-step2-001a.PNG)

3. Select **Move After** four times until Step 7 is highlighted as shown below; that is, Step 3 has moved into Step 7 (with Step 7 now becoming Step 6).  

    ![Relocate Step 3 to after Step 7 with **Move After**](https://espec.com/ewcimg/gl/figures/722400340-S5_5_2-step3-001a.PNG)

4. Select X close the drop-down panel. 

    ![Close the drop-down panel](https://espec.com/ewcimg/gl/figures/3886719421-S5_5_2-step4-001a.PNG)

5. Select the **Save** button (see arrow) to save the changes. 

    ![Save the changes back in the original program](https://espec.com/ewcimg/gl/figures/840120071-S5_5_2-step5-001a.PNG)

### 5.5.3 Inserting Steps in a Program 

An existing program can be edited by inserting new steps. Similar to the preceding sections, Step-Wise or Table-Wise method can be used for the task (refer to Section 5.3.1 and 5.3.2). 

With the Step-Wise method, the **Insert Before** or **Insert After** button can be used to insert a new step in desired location. If Step 3 is selected, for instance, selecting the **Insert Before** button will insert a new step to the left of Step 3; with **Insert After** a new step is inserted to the right of Step 3. Step panel for the new step is open with contents of Step 3 prefilled as the parameters. These parameters can be modified to meet the requirement. Use the **Check** button in the panel to apply settings to the inserted step.

With the Table-Wise method, the add above or add below button (see Section 5.3.2) can be used to insert the step. This approach is quite subtle since all the parameters can be entered once the new step has been created. 

The following procedure presents both methods using the following parameters for the new step.

| Step No. | Temp | Humi | Duration        | Time Signal |
|----------|------|------|-----------------|-------------|
| New Step | 72   | Off  | 1HR 0Min 0Sec   | 1 = On      |

**_Note:_** The same procedure can be applied using the **Insert After** button.

**_Procedure_**: Step-Wise Method

1. Assuming this activity is continued from Section 5.5.2, select **Program 2**, followed by the **Editor** button in the drop-down panel. 
2. Select Step 3 (see arrow), followed by the **Insert Before** button in the drop-down panel (see arrow). **_Note:_** To cancel the current action before committing to insert, select X.  

    ![Inserting new step before Step 3](https://espec.com/ewcimg/gl/figures/26673975-S5_5_2-step2-001a.PNG)

3. Step panel is open with parameters prefilled. Modify the parameters using the contents in the above table. select the **Check** button to apply the settings. **_Note:_** The left or right button in the step panel has the same effect as the **Check** button. However, the X button does not apply the changes; it instead uses (i.e., writes) the default parameters in the inserted step. 

    ![Editing contents for the new step](https://espec.com/ewcimg/gl/figures/2059538172-S5_5_2-step3-002a.PNG)

4. select **Save** to apply the changes in Program 2. 


**_Procedure_**: Table-Wise Method

1. Assuming this activity is continued from Section 5.5.2, select **Program 2**, followed by the **Editor** button in the drop-down panel. 
2. Select the Table-Wise subpage (see arrow). 

    ![Setting Table-wise editing mode](https://espec.com/ewcimg/gl/figures/1154104584-S5_5_2-step2a-001a.PNG) 

3. Select Step 4 (see arrow), then select the add above icon on Step 3 (see arrow).

    ![Inserting new step above Step 3](https://espec.com/ewcimg/gl/figures/1635463010-S5_5_3-step3aa-001a.PNG) 

3. Edit the parameters in Step 3 using the contents in the above table. select **Save**, followed by Yes in the dialog (pop-up) box to apply the changes in Program 2. 

    ![Saving changes in Program 2](https://espec.com/ewcimg/gl/figures/2418808331-S5_5_3-step4a-001a.PNG)

### 5.5.4 Cutting/Pasting Steps in a Program 

The cut-and-paste feature, available in the Step-Wise mode, allows certain steps to be relocated within the program. One or more steps can be relocated. The procedure is straight-forward: 

**_Procedure_**:

1. Select a program for editing, followed by the **Editor** button
2. Select the initial step by its header (i.e., step number); select **Cut/Paste Step(s)**; select the last step to mark the range.
3. Select the step to mark the location for pasting. **_Note:_** The selected step(s) will be pasted in front of the chosen step.  
4. Select Yes in the dialog box to confirm the action. 
The following procedure outlines the steps to cut Step 3-5 and paste them in front of Step 1.  

**_Procedure_**:

1. Assuming this activity is continued from Section 5.5.3, select **Program 2**, followed by the **Editor** button in the drop-down panel. 
2. Select Step 3 header, followed by the **Cut/Paste Step(s)** button in the drop-down panel. 

    ![Selecting initial step](https://espec.com/ewcimg/gl/figures/2928284305-S5_5_4-step2-001a.PNG)

3. Select Step 5 to mark the range. 

    ![Selecting final step to set the range](https://espec.com/ewcimg/gl/figures/2651171131-S5_5_4-step3-002a.PNG) 

4. Select Step 1, followed by Yes in the dialog box to confirm the action.

    ![Selecting Step 1 to paste the selected steps](https://espec.com/ewcimg/gl/figures/2300914669-S5_5_4-step4-001a.PNG)

5. Step 3-5 should now be pasted in front of Step 1. Select **Save** to save changes to the program, followed by Yes to confirm the action. 

    ![Save the changes to the program](https://espec.com/ewcimg/gl/figures/2767006148-S5_5_4-step5-001a.PNG)


## 5.6 Executing a Program   

Programs are executed in the Program Run panel under the **Operation Mode** menu, which is accessible via the Menu Bar (1), the button in the home page (2), or the system menu via the Menu button (3), as depicted in the following figure. Depending on how the home page is configured (i.e., customized), a program may be executed directly from within the home page via the **Start Prog. #** button (4). Any program available in the Program Run panel can be pinned to the home page using the edit button (pen icon) in the secondary menu. Section 5.6.3 explains in detail how to pin a program.

![How to execute a program](https://espec.com/ewcimg/gl/figures/3645024435-S5_6-start-stop-program-001a.PNG)

| No. | Name | Description  |
|---|------------------|---------------------------------------------------|
| 1   | Operation Mode | Direct access to the **Operation Mode** in the Menu Bar |
| 2   | Operation Mode button | Direct access to the **Operation Mode** via a button in the home page | 
| 3   | Operation Mode under System Menu | Alternative method to accessing the **Operation Mode** via the system menu | 
| 4   | Start Prog | Short cut to executing a program pinned on the home page; any program can be pinned for a direct and quick execution. | 

Any program available in the Program Run panel can be executed. The following figure depicts the layout and operation buttons of the Program Run panel. 

![Program Run panel layout and operation buttons](https://espec.com/ewcimg/gl/figures/3657323916-S5_6_1-prog-list-001b.PNG)

| No. | Name         | Description  |
|---|------------------|---------------------------------------------------|
| 1   | Program List | Displays all programs available in the panel. |
| 2   | Scroll bar   | This scroll bar can be used to view all programs in the panel by sliding up or down.| 
| 3   | Paging buttons | Three up/down paging buttons can be used to page through the long list of programs; button 3a or 3f takes to the top or bottom page; button 3b or 3e views the list one page at a time; button 3c or 3d pages through the list one row at a time. |
| 4   | Operation buttons | Three buttons are available to manage the program during execution; the **Stop** button (top button) terminates the program immediately; the **Pause/Resume** button (middle button) pauses/resumes the program; the **Skip** button (bottom button) skips to the next step in the program. |


### 5.6.1 Executing a Program in the Program Run Panel

To execute a program, select (or click on) the desired program in the panel. The following figure depicts the action to start Program 2. By default, execution begins with Step 1. However, any step can be selected to begin the execution, using the step selection field. The step pager can be used to page through the steps (back and forth). To start the execution, select (or click) **Start Program**. Select **Cancel** to cancel the action. 

![Program execution options and features](https://espec.com/ewcimg/gl/figures/1159962881-S5_6_2-start-001a.PNG)

| No. | Name | Description | 
|---|------------------|---------------------------------------------------|
| 1   | Program No. | Lists Program Number | 
| 2   | Program Name | Lists program name; program number is displayed if program has no name. |
| 3   | Step No. | Step 1 is selected by default to start execution. |
| 4   | Step Selection | A desired step number can be selected to begin the execution. |
| 5   | Step Pager | Use these buttons to page through the program to view or select a step to start the execution. |
| 6   | Start Program | Use this button to start the program execution. |
| 7   | Cancel | Program execution can still be canceled with the **Cancel** button. | 


**_Procedure_**:

1. Select **Operation Mode**
2. Select the desired program in the Program Run panel.
3. Select **Start Program** to start the execution with Step 1.
4. If a desired step is required to start the execution, enter step number in the Step Selection field or select the step in the program, then select **Start Program**. 

**_Note:_** On a Web-based UI, the following error message will appear if the operator has insufficient privilege to execute the program or if the user did not log in to their user account.  

![Program execution error messages and queue](https://espec.com/ewcimg/gl/figures/960069550-S5_6_2-exec-error-001.PNG)

### 5.6.2 Executing a Program from within the Home Page 

To execute a program on the Home page, select **Start Prog #** (see arrow) and select **Yes** in the dialog box to commence the action. **_Note:_** If this option is not available, proceed to Section 5.6.3 for details how to pin a program. By default, the **Start Constant 1** is configured to provide the quick execute button. 

![Executing a Program from within the Home Page](https://espec.com/ewcimg/gl/figures/3602099353-S5_6_3-execute-in-home-001a.PNG)

**_Note:_** On a Web-based UI, the following error message identical to that in Section 5.6.1 will appear if the operator has insufficient privilege to execute the program or if the user did not log in to their user account. 

### 5.6.3 How to Pin a Program to the Home Page

The following procedure outlines the steps to pin a specific program to the Home page. By default, **Constant 1** is pinned to the Home page (see figure below). The entire Home page can be customized using the pin/unpin action via the **Edit** button in the secondary menu (see above figure). 

![Default Home page pin setting](https://espec.com/ewcimg/gl/figures/3611225745-S5_6_4-home-page-001a.PNG)

The following figure depicts the Home page in edit mode. In general, Home page editing can be performed during any operating mode. However, it is recommended to perform this action during the standby mode. 

![Home page in edit mode](https://espec.com/ewcimg/gl/figures/3605228041-S5_6_4-home-page-002a.PNG)

| No. | Name   | Description |
|---|------------------|---------------------------------------------------|
| 1   | Edit   | Use this button to edit the selected widget or link. |
| 2   | Add    | Use this **(+)** button to add a new component and pin it to the Home page. A new widget is added to the bottom of the standard display area; it can be moved to a desired location. Refer to Section 6.12 for details. |
| 3   | Apply  | Use this **Check** mark to confirm and apply new settings to the Home page. |
| 4   | Cancel | Use this **Back** button to cancel the operation. |


The following procedure outlines the steps to pin Program 1 to the Home page. Step 1 of the program will be the default step to start the execution.  

**_Procedure_**: 

1. Select **Home** (see arrow), followed by the **Edit** button in the secondary menu (see arrow). 

    ![Activating Home page edit mode](https://espec.com/ewcimg/gl/figures/3241351464-S5_6_3-execute-in-home-002a.PNG)

2. Select the Edit button of **Start Constant 1** (see arrow). 

    ![Editing the Start/Stop button](https://espec.com/ewcimg/gl/figures/665574343-S5_6_3-step2-001a.PNG)

3. Select **Operation Mode** (see arrow). **_Note:_** To cancel, select **Close**; to delete the current button, select **Delete**. Use the Delete button with caution as it requires adding the widget back into the spot. If you accidentally selected **Delete**, select **Back** in the secondary menu to cancel this task. Refer to Section 6.12 for details.  

    ![Accessing the Operation Mode](https://espec.com/ewcimg/gl/figures/1329716152-S5_6_3-step3-001a.PNG)

4. Select **Program 1** (see arrow) to select Program 1 (Range Checker).   

    ![Select Program 1](https://espec.com/ewcimg/gl/figures/2509727079-S5_6_3-step4-001a.PNG)

5. Select **Start Program** (see arrow) to set execution with step 1 by default. A desired step may be selected before selecting **Start Program**. However, in this example, there is only one step; and therefore, step selection is defaulted to step 1.   

    ![Set default step to start execution](https://espec.com/ewcimg/gl/figures/1600152636-S5_6_3-step5-001a.PNG)

6. Select the check mark (see arrow), followed by Yes in the Attention dialog box to save the current settings.  

    ![Saving the changes to the Home page](https://espec.com/ewcimg/gl/figures/4290535785-S5_6_3-step6-001a.PNG)

7. Program 1 is now pinned to the Home page as shown. 

    ![Program 1 pinned to the Home page](https://espec.com/ewcimg/gl/figures/2745408708-S5_6_3-step7-001a.PNG)

### 5.6.4 Manipulating a Program during its Execution

As stated in Section 5.4, when a program is selected for execution, the GL Controller loads that program from its secondary memory (i.e., storage) into its primary memory (i.e., RAM) to start the execution. Thus, during execution, that program can still be loaded (from storage) into the program editor for *editing*, but several editing features are forbidden. If the program has been edited or modified, such as with steps being edited, added or removed, it cannot be saved (in the current program slot), as depicted in the following figure. 

![Program being executed cannot be edited and saved](https://espec.com/ewcimg/gl/figures/1693827026-S5_6_4-exec-during-op-001.PNG)

However, the edited version may be saved in a different slot under a different name. In addition, that same program cannot be deleted during its execution, as depicted in the following figure. In other words, if you select Program #1 (see arrow), then select **Delete** (see arrow) in the pop-up dialog, an error flag will occur, indicating *cannot delete running program*. 

![Deleting a program during its execution](https://espec.com/ewcimg/gl/figures/1336002044-S5_6_4-delete-during-exec-001b.PNG)

## 5.7 Monitoring Program

Chamber operating mode is displayed in the middle of the status bar at all time. As depicted in the following figure, the chamber is in Program mode. Detailed information of the program being executed is displayed in the Standard Display area (see callout 2 and 3). Their descriptions are listed in the following table. 

![Operating status of program mode](https://espec.com/ewcimg/gl/figures/822631156-S5_7_0-monitor-002a.PNG)

| No. | Description|
|---|----------------------------------------|
| 1      | Displays operating mode and status that include program name, process values of temperature and/or humidity. | 
| 2      | Displays set point(s) and process value(s) of temperature (Air/Product) and/or humidity. |
| 3      | Displays program execution status, such as program number and name, step being executed, total execution time, progress bar, remaining time and date/time when program execution completes.  |

### 5.7.1 Monitor: Page 1 

The most detailed display page for any operating mode is the **Monitor** page. Six different submonitor pages provide details of the chamber and program operating condition.

Starting with Page 1, the display focuses on the main information of the operating condition, namely, the set points and process values of temperature (Air or Product) and humidity. 

**Submonitor, Page 1**: Program Mode 

![Monitor Page 1, displaying information of Program mode](https://espec.com/ewcimg/gl/figures/555507061-S5_7_0-monitor-001a.PNG)

| No. | Description|
|---|----------------------------------------|
| 1      | Displays set points and process values of temperature (Air/Product). In Standby mode, set points are OFF and process values are indicated by --- for any unavailable option. |
| 2      | Displays set points and process values of humidity. In Standby mode, set points are OFF and process values are indicated by ---. Refer to Item 1. | 

### 5.7.2 Monitor: Page 2 

Submonitor Page 2 displays details of Time Signal outputs and operating status of the refrigeration system during a program execution.   

**Submonitor, Page 2:** Program Mode 

![Monitor Page 2, displaying information of Program mode](https://espec.com/ewcimg/gl/figures/3574379521-S5_7_2-monitor-p2-001a.PNG)

| No. | Description|
|---|----------------------------------------|
| 1      | Displays set points and process values of temperature (Air/Product) and/or humidity. |
| 2      | Displays operating status of the available time signals.  | 
| 3      | Displays refrigeration system status controlled by the PLC. A two-stage refrigeration system is shown in the display. Since the PLC controls the refrigeration system and its stages, users have no control over it. The display mainly provides information for the user how the refrigeration is being controlled and operated, in terms of power, discharge or evaporation temp., gas pressure or temperature. |
| 4      | Edit button: Click to edit the layout of this page. Refer to Section 6.12 for details. |

### 5.7.3 Monitor: Page 3

Submonitor Page 3 displays details of chamber operating mode in Standby, Constant or Program. 

**Submonitor, Page 3:** Program Mode

![Detailed page of operating mode](https://espec.com/ewcimg/gl/figures/883617183-S5_7_3-monitor-p3-001aa.PNG)

| No. | Description|
|---|----------------------------------------|
| 1      | Displays current condition or operating mode |
| 2      | Displays trend graph of recent data and set mode prior to current (operating) mode: Standby. Details of this display will be provided later. | 
| 3      | Edit button: Click to edit the layout of this page. Refer to Section 6.12 for details. |


### 5.7.4 Monitor: Detailed Parameters 

Submonitor Page 4 displays a summary of the current operating mode. It lists all the parameters associated with the current operating mode that include control types and their status, such as temperature (On/Off), humidity (On/Off), time signals (On/Off), refrigeration system (On/Off), etc.    

![Detailed summary of parameters of current Program Mode](https://espec.com/ewcimg/gl/figures/2942269458-S5_7_4-monitor-details-002a.PNG)

### 5.7.5 Monitor: Preview and Program Output

Submonitor Page 5 displays details of program output and status. In Standby or Constant mode, this submonitor page is blank. The following figure depicts details of program status, showing set points and process values of temperature and/or humidity, program runtime (both remaining time and elapsed time), and date/time when program will be completed. It also displays program steps and the current step (highlighted) being executed. The scroll bar or paging buttons can be used to preview these steps while the program is being executed. 

![Details outputs of program during execution](https://espec.com/ewcimg/gl/figures/923638922-S5_7_5-monitor-preview-002a.PNG)

| No. | Name | Description |
|---|------------------|---------------------------------------------------|
| 1   | SP/PV | Displays set points and process values of temperature and/or humidity. |
| 2   | Runtime | Displays details of program execution time, its elapsed time and remaining time.|
| 3   | Step | Display program steps; paging buttons or scroll bar can used to browse the steps; current step being executed is highlighted.| 

The following figure illustrates another program containing four steps with Step 4 being carried out. 

![Execution status of a program, step by step](https://espec.com/ewcimg/gl/figures/3856978094-S5_7_5-monitor-preview-003.PNG)

### 5.7.6 Monitor: Trend Graph 

Submonitor Page 6, called **_Trend Graph_**, displays detailed scatter plot of data points from the data log (past and present). This graph allows the operator to view a scatter plot of data collected during chamber operation. Data collection can occur in two distinct settings: **Always** and  **Running**. Default setting is **Always**, which means data will be collected during any operating mode. Section 6.3 ("Set Sampling") provides details of these settings.  

![Trend graph of collected data](https://espec.com/ewcimg/gl/figures/2746091548-S5_7_6-trend-003.PNG)

By default, the trend graph provides a scatter plot of data points collected during the last hour.  Various options of plot range of data accumulated more than one hour can be selected. Data can be downloaded (in whole or in portion) and stored on an external USB device (if connected) or on the local computer if the GL system was accessed remotely. 

![Trend graph showing plots of current data from the chamber](https://espec.com/ewcimg/gl/figures/2268754256-S5_7_6-trend-003a.PNG)

The trend graph is made up of different components are described as follows:

1. **Trend Graph**: Data collected from the chamber are rendered as trend graph via scatter plot methodology; data points of temperature, air temperature, product temperature control and humidity are plotted as a function of time. The y-axis represents the scale of these values. The x-axis represents the data logging runtime. 
2. **Trend Graph Manipulation Buttons**: Control and management of trend graph are provided by the manipulation buttons. Detailed functionality and operation of these buttons are discussed in a separate section (Section 5.7.7).
3. **Line Graph**: Different styles of graph--solid lines, dashed lines and color--are used to designate each type of data points for visualization. Solid lines represent process values, dashed lines set values, etc.   
4. **Y-axis Label**: The y-axis displays the selected type of data points to be plotted (temperature, product temperature control, humidity). These values are populated based on the selection of the **Graph View** under item 2 (above). 
5. **X-axis Label**: The x-axis displays log time of the data. Default plot range is one hour with grids; each grid sets a 5-minute time-scale. 
6. **Y-axis Title**: The y-axis title provides clarity to the type of graph being represented. 
7. **Legend of Trend Graph**: The legends provide identity of each item on the trend graph designated with color coding. 
8. **Status Bar**: Displays progress bar of each operating mode.
9. **Status Mode**: Displays chamber operating mode with date and time. If a program is being executed, program name, slot number and step number will be displayed.   

### 5.7.7 Trend Graph Manipulation Buttons

The following is a detailed list of the **Manipulation buttons**, item 2 in the previous figure (Section 5.7.6). 

![Trend Graph manipulation buttons](https://espec.com/ewcimg/gl/figures/3772339018-trend-graph-manip-buttons-001abc.PNG)

1. **Auto Refresh**: This Auto Refresh button reconstructs the graph to include data points up to the current time.

2. **Plot Range Selectors**: Default plot range is one hour. With this button (and its options), plot range can be configured up to 12 hours or 7 days. Custom set range is also available via the Custom Time Span option. 

3. **Download button**: Data can be downloaded for backup on an external USB (or local) device and saved in CSV format. Date/time format can be downloaded in UTC or local time, as indicated by the drop-down menu options. It is strongly recommended to download and clear data regularly. Data accumulation increases in size almost exponentially. As a result, storage space may be wasted; large data file may affect the operation and performance of the GL control system. Refer to Section 6.3 for details how to clear data file. 

4. **Plot Configuration**: Elements of the trend graph can be configured via this button. 

5. **Pan/Zoom Controls**: The collapsible Pan/Zoom Controls button allows the operator to control and adjust the viewable section in the trend graph. The up/down arrows can be used to collapse/expand the drop-down menu to manipulate the trend graph as follows. 

    - **Zoom In**: The **Zoom In** button allows the operator to zoom into a small section of the trend graph. Depending on the degree of zooming, the display area will be confined to a small set of data points ranging between minutes to hours. To reset the trend graph, click the **Zoom Extents** button, select **Last Hour** from the drop-down menu, then click the **Auto Refresh** button. 
   
    - **Zoom Out**: The **Zoom Out** button does the opposite by allowing the operator to zoom out on the trend graph, thereby giving the operator an expansive view of the trend graph. To reset the trend graph, click the **Zoom Extents** button, select **Last Hour** from the drop-down menu, then click the **Auto Refresh** button. 

    - **Move Up**: This button allows the operator to move up the graph along the vertical axis to adjust the viewable area of the scatter plot. To reset the trend graph, click the **Zoom Extents** button, select **Last Hour** from the drop-down menu, then click the **Auto Refresh** button.
   
    - **Move Down**: This button allows the operator to move down the trend graph along the vertical axis with the purpose to adjust the viewable area of the scatter plot. To reset the trend graph, click the **Zoom Extents** button, select **Last Hour** from the drop-down menu, then click the **Auto Refresh** button. 
   
    - **Move Left**: This button allows the operator to pan left on the trend graph, offering a quick preview of a plot of data points tracing back the time in hours or days. With this feature, the operator can quickly gain a preview of past data points which the operator may have missed. 
   
    - **Move Right**: This button does the opposite to **Move Left** by allowing the operator to pan right on the trend graph to the current time. To reconstruct the trend graph to contain the most recent data points, the **Auto Refresh** button allows the quickest operation.

## 5.8 Programming an SCP220 Chamber

Note: The examples throughout this section use the Web-based UI because an SCP220 Controller System does not include a EWC V4.1 HMI mounted on the chamber.

The EWC V4.1 provides a unified interface for creating, managing, executing, and monitoring programs stored in the SCP220 controller. Although the general programming workflow is similar to that described in Sections 5.1 through 5.7, the available program slots, step settings, and program-management operations are determined by the capabilities of the SCP220 controller.

### 5.8.1 SCP220 Program Features and Storage

The SCP220 controller provides 20 user-programmable program slots and 10 predefined ROM program slots. Each user program can contain up to 99 steps. Because programs are stored in the SCP220 controller, the Program Setup panel uses a fixed-slot arrangement and displays all available program slots.

The predefined ROM programs contain standard test patterns. A ROM program cannot be overwritten directly; however, it can be copied to a user-programmable slot and then modified as needed.

### 5.8.2 Creating an SCP220 Program

An SCP220 program is created by selecting an available user-programmable slot in the Program Setup panel and opening the Program Editor. Program steps and their operating conditions can then be configured through the EWC V4.1 UI. The general programming workflow is similar to that described in Section 5.3, but the available parameters and step settings correspond to the functions supported by the SCP220 controller.

### 5.8.3 Editing and Managing an SCP220 Program

Programs stored in user-programmable slots can be opened and modified through the Program Setup panel. The available program-management operations allow programs to be copied, renamed, previewed, imported, exported, or deleted, as supported by the SCP220 controller and EWC V4.1.

The predefined ROM programs cannot be edited, renamed, deleted, or overwritten in their original slots. To modify a ROM program, first copy it to one of the 20 user-programmable slots and then edit the copied program.

### 5.8.4 Executing an SCP220 Program

An SCP220 program can be selected and started through the Program Run panel. The general execution procedure is the same as that described in Section 5.6. During program operation, the available controls can be used to stop, pause, or resume the program, subject to the operating functions supported by the SCP220 controller.

### 5.8.5 Monitoring an SCP220 Program

While an SCP220 program is running, the EWC V4.1 retrieves its operating information from the controller and displays it on the Monitor pages. The displayed information includes the program number, current step, run status, remaining time, set points, process values, and other available operating data. The monitoring workflow is generally the same as that described in Section 5.7, although the displayed parameters depend on the SCP220 chamber configuration.

## 5.9 Programming a Watlow F4T Chamber

**_Note:_** The examples throughout this section use the Web-based UI because a Watlow F4T Controller System generally does not include the EWC V4.1 HMI mounted on the chamber.

Although the general programming workflow is similar to that described in Sections 5.1 through 5.7, the available program slots, step types, and program-management operations are determined by the capabilities of the F4T controller.

### 5.9.1 Watlow F4T Program Features and Storage

The Watlow F4T controller can store up to 40 profiles, with up to 50 steps in each profile. Because the profiles are stored in the F4T controller, the Program Setup panel uses a fixed-slot arrangement and displays all 40 program slots.

The F4T refers to a stored sequence as a profile, whereas the EWC V4.1 UI uses the term program. Therefore, an F4T profile and its corresponding EWC V4.1 program refer to the same stored sequence.

### 5.9.2 Creating a Watlow F4T Program

A program can be created or added using either of the following options: 

1. **Editor**: Create a new program using the Program Editor.
2. **Import**: Import an existing program file from a USB device connected to the controller or from a local directory on your computer.

The following figure shows these options when an empty program slot is selected. 

![Creating new program via Editor or Import](https://espec.com/ewcimg/gwc/figures/S5_3-new-program-001.png)

When a program is open in the Program Editor, three tabs provide different methods for editing the program and configuring its settings. The numbered tabs in the following figure are described in the table. 

![Three tabs of the Program Setup panel](https://espec.com/ewcimg/gl/figures/640037717-S4_2_2-prgm-setup-page-002c.PNG)

| No. | Tab      | Description  |
|---|------------------|---------------------------------------------------|
| 1      | Step-wise Programming  | Creates or edits each program step individually using a dedicated step editing panel. Selecting a step column opens the panel for that step. Refer to Section 5.3.1 for details. |
| 2      | Table-wise Programming | Creates and edits program steps row-wise in a table. Refer to Section 5.3.2 for details. |
| 3      | Details  | Configures program-level operation modes, limits, and other settings. Refer to Section 5.3.3 for details. |

The following example explains how to create a program using the Step-wise Programming method. In this method, each program step is created or edited individually. Selecting a step column opens the dedicated step editing panel, where the settings for that step can be configured.

**_Note:_** For illustration purposes, the following figure positions the step editing panel beside the selected step, as indicated by the arrow. In the actual interface, the panel opens between the Menu Bar and the Step 1 column, as shown in the next figure.

![Creating program using step-wise option](https://espec.com/ewcimg/gwc/figures/S5_10_2-step-editor-000a.png)

The following figure shows the layout and components (and parameters) of the selected step for editing. 

![Components of program step for T/EXT chamber](https://espec.com/ewcimg/gwc/figures/S5_10_2-step-panel-descript-001a.png)

| No. | Name      | Description  |
|---|-------------|---------------------------------------------------|
| 1   | Step   | Displays the number of the step being edited.      |
| 2   | Step Type   | Selects the type of operation performed during the step. The available options are **Ramp Temp/Vibe**, **Ramp Temp**, **Ramp Vibe**, **Soak**, and **Go To**. In this example, **Ramp Temp/Vibe** is selected. |
| 3   | Start Temp and Start Vibe | Specify the starting temperature and vibration values for the step.    |
| 4   | Temp and Vibe   | Specify the target temperature and vibration setpoints for the step.   |
| 5   | Rate   | Specify the rates of temperature and vibration change for the step.   |
| 6   | Hours   | Specify the hours for the temperature and vibration durations independently.   |
| 7   | Minutes  | Specify the minutes for the temperature and vibration durations independently.    |
| 8   | Seconds   | Specify the seconds for the temperature and vibration durations independently.   |
| 9   | Details    | Opens additional step settings for time signals, refrigeration, counters, and the **Pause** option.   |
| 10  | Close (X)   | Closes the step editing panel without applying the changes.      |
| 11  | Previous   | Opens the previous step in the step editing panel.      |
| 12  | Accept     | Applies the changes to the current step.       |
| 13  | Next    | Opens the next step in the step editing panel.      |

**_Procedure_**:

1. Turn on the T/EXT chamber and wait until the EWC V4.1 HMI is ready for operation. To access the EWC V4.1 UI remotely, open it in a Web browser and log in with your user account.

2. Select **Set Mode** from the Menu Bar or the Home page.

3. Select the plus symbol in the Program 1 slot. In the pop-up window, select Editor (pen icon) to open the Program Editor. To close the window without opening the editor, select X. 

    ![Open program editor](https://espec.com/ewcimg/gwc/figures/S5_10_2-step3-editor-001a.png)

4. Select the body of program Step 1, as indicated by the arrow. The step editing panel opens between the Menu Bar and the Step 1 column. The two arrows at the bottom of the figure identify the controls used to close the panel and open the additional step details. 

    ![Edit step elemenets](https://espec.com/ewcimg/gwc/figures/S5_10_2-step4-editor-001a.png)

5. Configure Step 1 as follows:

   a. Select the Step Type drop-down arrow, and then select Ramp Temp/Vibe.

   b. Under Temperature, enter the following values:

      * Start Temp: Enter the temperature at which the ramp begins, in °C.
      * Temp: Enter the target temperature setpoint, in °C.
      * Rate: Enter the temperature ramp rate, in °C/min.
      * Hrs, Mins, and Secs: Enter the temperature ramp duration.

   c. Under Vibration, enter the following values:

      * Start Vibe: Enter the vibration level at which the ramp begins, in Grms.
      * Vibe: Enter the target vibration setpoint, in Grms.
      * Rate: Enter the vibration ramp rate, in Grms/min.
      * Hrs, Mins, and Secs: Enter the vibration ramp duration.

| Setting              | Example value | Unit     |
| -------------------- | ------------: | -------- |
| Start Temp           |       [value] | °C       |
| Temp                 |       [value] | °C       |
| Rate                 |       [value] | °C/min   |
| Temperature duration |    [HH:MM:SS] | —        |
| Start Vibe           |       [value] | Grms     |
| Vibe                 |       [value] | Grms     |
| Rate                 |       [value] | Grms/min |
| Vibration duration   |    [HH:MM:SS] | —        |

6. To configure program Step 2, select the body of its column and configure its settings using the same process. Repeat this process for each additional program step. Three adidtional steps will be added to the program using **Ramp Temp**, **Soak** and **Go To** step type using the following parameters (refer to the figure in the next step).  

| Setting              | Example value | Unit     |
| -------------------- | ------------: | -------- |
| **Step 2**               |               |          |
| Step Type            |     Ramp Temp |          |
| Temp                 |          90.0 | °C       |
| Rate                 |            70 | °C/min   |
| Temperature duration |     [00:1:00] | —        |
| **Step 3**               |               |          |
| Step Type            |          Soak |          |
| Temp                 |          90.0 | °C       |
| Rate                 |               | °C/min   |
| Temperature duration |    [00:15:00] | —        |
| **Step 4**               |               |          |
| Step Type            |         Go To |          |
| Start Step           |             3 | —        |
| Counter              |             3 | —        |

7. To add an empty program step, select the plus symbol beside the next available step, and then select the checkmark. The following figure shows an empty step was added in program Step 5; step type **Ramp Temp/Vibe** was selected by default. 

    ![Editing existing steps](https://espec.com/ewcimg/gwc/figures/S5_10_2-step7-editor-001.png)

8. To edit an existing program step, select the body of its column. Modify the settings, and then select the checkmark. The changes are applied to the current step, and the step editing panel closes automatically. Select Save at the bottom of the Menu Bar to save the program. 

    ![Editing existing steps](https://espec.com/ewcimg/gwc/figures/S5_10_2-step8-editor-003a.png)

9. To navigate between existing steps in the step editing panel, select the left- or right-arrow button (see arrows). The following figure depcits program Step 3 selection.  

    ![Traversing between existing steps](https://espec.com/ewcimg/gwc/figures/S5_10_2-step9-editor-004a.png)

10. Time signals associated with the Step Elapsed Start Time can be configured in the Details panel of the step editing panel. Navigate to program Step 1 and select Details to open the Step #1 Details panel, and then configure the time signals as follows:

   a. Under Step Elapsed Start Time, locate the time signal to be configured (1 through 8).

   b. Enter the elapsed time in the corresponding Hrs, Mins, and Secs fields. This value specifies when the time signal starts relative to the beginning of the current program step; it is not a clock time.

   c. Repeat this process for each additional time signal required for the program step. Leave unused time signals at their default settings.

   d. Select the checkmark. The settings are applied to the current program step, and the Step Details panel closes automatically. To cancel the changes, select X; the panel closes without applying them.

   ![Traversing between existing steps](https://espec.com/ewcimg/gwc/figures/S5_10_2-step10-editor-001a.png)

11. To move a step, select its header and select Move Before (<) or Move After (>). For example, select Step 2 and select Move Before to place it before Step 1, or select Move After to place it after Step 3.

    ![Relocating a selected step](https://espec.com/ewcimg/gwc/figures/S5_10_2-step11-editor-001a.png)
    
12. To insert a step, select a step header, the Copy Step(s) is selected by default; select **Insert Step Before** or **Insert Step After**. The selected program step is inserted based on the selected position and the Details panel of the inserted step opens for editing. Changes to the inserted step will apply after selecting the checkmark button. To delete the selected step, select **Delete Step(s)**.   

    ![Inserting a step between existing steps](https://espec.com/ewcimg/gl/figures/2445926883-S4_3_1-step9-001a.PNG)

13. To copy Step 2 between Steps 2 and 3, select the Step 2 header, select **Copy Step(s)**, and select **Step 2** again to confirm the selection. Select the Step 3 header as the destination, and then select **Yes**. To cancel, select **No**, and then select **Cancel**.

    ![Copying step contents](https://espec.com/ewcimg/gl/figures/2445926883-S4_3_1-step9-001a.PNG)

14. To copy a range of steps, select the first step and select **Copy Step(s)**. Select the last step in the range, select the destination step, and then select **Yes**. To cancel, select **No**, and then select **Cancel**.
 
    ![Copying a range of steps](https://espec.com/ewcimg/gl/figures/131982083-S4_3_1-step11b.PNG)

15. To delete a range of steps, select the first step and select **Delete Step(s)**. Select the last step in the range, and then select **Yes**. The range may be selected in either direction. To cancel, select **No**, and then select **Cancel**.

    ![Deleting Step 2 and 3](https://espec.com/ewcimg/gl/figures/1018220975-S4_3_1-step13-000a.PNG)

16. To save the program in the current slot, select the Save button indicated by the upper arrow. To save it in the next slot, select the Save button indicated by the lower arrow.

    ![Saving the program](https://espec.com/ewcimg/gl/figures/28056107-S4_2_2-step11-000a.PNG)

### 5.9.3 Editing and Managing a Watlow F4T Program

Programs stored in the F4T controller can be opened and modified through the Program Setup panel. The available program-management operations allow programs to be copied, renamed, previewed, imported, exported, or deleted, as supported by the F4T controller and GWC.

Changes made through the EWC V4.1 are saved to the selected profile slot in the F4T controller. Because the controller provides a fixed number of profile slots, creating or copying a program requires an available slot.

### 5.9.4 Executing a Watlow F4T Program

A Watlow F4T program can be selected and started through the Program Run panel. The general execution procedure is the same as that described in Section 5.6. During program operation, the available controls can be used to stop, pause, or resume the program, subject to the profile-execution functions supported by the F4T controller.

### 5.9.5 Monitoring a Watlow F4T Program

While a Watlow F4T program is running, the EWC V4.1 retrieves its operating information from the controller and displays it on the Monitor pages. The displayed information includes the program number, current step, run status, remaining time, set points, process values, and other available operating data. The monitoring workflow is generally the same as that described in Section 5.7, although the displayed parameters depend on the F4T chamber configuration

## 5.10 Programming a T/EXT Chamber

**_Note:_** The examples throughout this section use the Web-based UI. The same EWC V4.1 UI is available locally through the EWC V4.1 HMI mounted on the T/EXT chamber. Because the GL and T/EXT programming workflows are similar, selected GL screenshots from Sections 5.2 through 5.7 are reused for demonstration. The principal display difference is that the GL programming screens contain humidity input fields, whereas the T/EXT programming screens contain vibration input fields. T/EXT-specific screenshots are provided where these differences affect the procedure.

The following figure shows the Program Setup panel for the T/EXT chamber. Initially, only Program #1 is available for creating the first program. After a program is stored in this slot, Program #2 is added automatically. Additional slots are added sequentially as programs are created. Each program is identified by its assigned program number and unique program name, as described later in this section.

![Program Setup Panel on T/EXT chamber](https://espec.com/ewcimg/gwc/figures/S5_10-Tseries-prog-panel-001.png)

The following figure shows the Program Setup panel after several programs have been added and stored in the EWC V4.1 internal storage. The panel displays all program slots through the highest occupied slot, plus one additional empty slot for creating the next program.

![Program Setup Panel on T/EXT chamber](https://espec.com/ewcimg/gwc/figures/S5_10-Tseries-prog-panel-001.png)

### 5.10.1 T/EXT  Program Features and Storage

T/EXT programs are stored in the EWC V4.1 internal storage space. The current EWC V4.1 version provides 16 GB of storage shared by programs, configuration files, log files, and other data. A single data log file can occupy up to 1 GB. Therefore, the maximum number of programs that can be stored depends on program size and the space used by other files.

For example, a 499-step program containing temperature, vibration, time-signal, and other settings requires approximately 600 KB. Therefore, 10 GB of available storage can hold approximately 16,000 programs of this size. Although storage capacity is finite, it is sufficient for a large number of programs under typical operating conditions.

### 5.10.2 Creating a T/EXT Program

A program can be created or added using either of the following options: 

1. **Editor**: Create a new program using the Program Editor.
2. **Import**: Import an existing program file from a USB device connected to the controller or from a local directory on your computer.

The following figure shows these options when an empty program slot is selected. 

![Creating new program via Editor or Import](https://espec.com/ewcimg/gwc/figures/S5_3-new-program-001.png)

When a program is open in the Program Editor, three tabs provide different methods for editing the program and configuring its settings. The numbered tabs in the following figure are described in the table. 

![Three tabs of the Program Setup panel](https://espec.com/ewcimg/gl/figures/640037717-S4_2_2-prgm-setup-page-002c.PNG)

| No. | Tab      | Description  |
|---|------------------|---------------------------------------------------|
| 1      | Step-wise Programming  | Creates or edits each program step individually using a dedicated step editing panel. Selecting a step column opens the panel for that step. Refer to Section 5.3.1 for details. |
| 2      | Table-wise Programming | Creates and edits program steps row-wise in a table. Refer to Section 5.3.2 for details. |
| 3      | Details  | Configures program-level operation modes, limits, and other settings. Refer to Section 5.3.3 for details. |

The following example explains how to create a program using the Step-wise Programming method. In this method, each program step is created or edited individually. Selecting a step column opens the dedicated step editing panel, where the settings for that step can be configured.

**_Note:_** For illustration purposes, the following figure positions the step editing panel beside the selected step, as indicated by the arrow. In the actual interface, the panel opens between the Menu Bar and the Step 1 column, as shown in the next figure.

![Creating program using step-wise option](https://espec.com/ewcimg/gwc/figures/S5_10_2-step-editor-000a.png)

The following figure shows the layout and components (and parameters) of the selected step for editing. 

![Components of program step for T/EXT chamber](https://espec.com/ewcimg/gwc/figures/S5_10_2-step-panel-descript-001a.png)

| No. | Name      | Description  |
|---|-------------|---------------------------------------------------|
| 1   | Step   | Displays the number of the step being edited.      |
| 2   | Step Type   | Selects the type of operation performed during the step. The available options are **Ramp Temp/Vibe**, **Ramp Temp**, **Ramp Vibe**, **Soak**, and **Go To**. In this example, **Ramp Temp/Vibe** is selected. |
| 3   | Start Temp and Start Vibe | Specify the starting temperature and vibration values for the step.    |
| 4   | Temp and Vibe   | Specify the target temperature and vibration setpoints for the step.   |
| 5   | Rate   | Specify the rates of temperature and vibration change for the step.   |
| 6   | Hours   | Specify the hours for the temperature and vibration durations independently.   |
| 7   | Minutes  | Specify the minutes for the temperature and vibration durations independently.    |
| 8   | Seconds   | Specify the seconds for the temperature and vibration durations independently.   |
| 9   | Details    | Opens additional step settings for time signals, refrigeration, counters, and the **Pause** option.   |
| 10  | Close (X)   | Closes the step editing panel without applying the changes.      |
| 11  | Previous   | Opens the previous step in the step editing panel.      |
| 12  | Accept     | Applies the changes to the current step.       |
| 13  | Next    | Opens the next step in the step editing panel.      |

**_Procedure_**:

1. Turn on the T/EXT chamber and wait for the EWC V4.1 HMI to become ready. Alternatively, access the EWC V4.1 UI remotely through a Web browser and log in with your user account.

2. Select **Set Mode** from the Menu Bar or the Home page.

3. Select the plus symbol in the Program 1 slot. In the pop-up window, select Editor (pen icon) to open the Program Editor. To close the window without opening the editor, select X. 

    ![Open program editor](https://espec.com/ewcimg/gwc/figures/S5_10_2-step3-editor-001a.png)

4. Select the body of program Step 1, as indicated by the arrow. The step editing panel opens between the Menu Bar and the Step 1 column. The two arrows at the bottom of the figure identify the controls used to close the panel and open the additional step details. 

    ![Edit step elemenets](https://espec.com/ewcimg/gwc/figures/S5_10_2-step4-editor-001a.png)

5. Configure Step 1 as follows:

   a. Select the Step Type drop-down arrow, and then select Ramp Temp/Vibe.

   b. Under Temperature, enter the following values:

      * Start Temp: Enter the temperature at which the ramp begins, in °C.
      * Temp: Enter the target temperature setpoint, in °C.
      * Rate: Enter the temperature ramp rate, in °C/min.
      * Hrs, Mins, and Secs: Enter the temperature ramp duration.

   c. Under Vibration, enter the following values:

      * Start Vibe: Enter the vibration level at which the ramp begins, in Grms.
      * Vibe: Enter the target vibration setpoint, in Grms.
      * Rate: Enter the vibration ramp rate, in Grms/min.
      * Hrs, Mins, and Secs: Enter the vibration ramp duration.

| Setting              | Example value | Unit     |
| -------------------- | ------------: | -------- |
| Start Temp           |       [value] | °C       |
| Temp                 |       [value] | °C       |
| Rate                 |       [value] | °C/min   |
| Temperature duration |    [HH:MM:SS] | —        |
| Start Vibe           |       [value] | Grms     |
| Vibe                 |       [value] | Grms     |
| Rate                 |       [value] | Grms/min |
| Vibration duration   |    [HH:MM:SS] | —        |

6. To configure program Step 2, select the body of its column and configure its settings using the same process. Repeat this process for each additional program step. Three adidtional steps will be added to the program using **Ramp Temp**, **Soak** and **Go To** step type using the following parameters (refer to the figure in the next step).  

| Setting              | Example value | Unit     |
| -------------------- | ------------: | -------- |
| **Step 2**               |               |          |
| Step Type            |     Ramp Temp |          |
| Temp                 |          90.0 | °C       |
| Rate                 |            70 | °C/min   |
| Temperature duration |     [00:1:00] | —        |
| **Step 3**               |               |          |
| Step Type            |          Soak |          |
| Temp                 |          90.0 | °C       |
| Rate                 |               | °C/min   |
| Temperature duration |    [00:15:00] | —        |
| **Step 4**               |               |          |
| Step Type            |         Go To |          |
| Start Step           |             3 | —        |
| Counter              |             3 | —        |

7. To add an empty program step, select the plus symbol beside the next available step, and then select the checkmark. The following figure shows an empty step was added in program Step 5; step type **Ramp Temp/Vibe** was selected by default. 

    ![Editing existing steps](https://espec.com/ewcimg/gwc/figures/S5_10_2-step7-editor-001.png)

8. To edit an existing program step, select the body of its column. Modify the settings, and then select the checkmark. The changes are applied to the current step, and the step editing panel closes automatically. Select Save at the bottom of the Menu Bar to save the program. 

    ![Editing existing steps](https://espec.com/ewcimg/gwc/figures/S5_10_2-step8-editor-003a.png)

9. To navigate between existing steps in the step editing panel, select the left- or right-arrow button (see arrows). The following figure depcits program Step 3 selection.  

    ![Traversing between existing steps](https://espec.com/ewcimg/gwc/figures/S5_10_2-step9-editor-004a.png)

10. Time signals associated with the Step Elapsed Start Time can be configured in the Details panel of the step editing panel. Navigate to program Step 1 and select Details to open the Step #1 Details panel, and then configure the time signals as follows:

   a. Under Step Elapsed Start Time, locate the time signal to be configured (1 through 8).

   b. Enter the elapsed time in the corresponding Hrs, Mins, and Secs fields. This value specifies when the time signal starts relative to the beginning of the current program step; it is not a clock time.

   c. Repeat this process for each additional time signal required for the program step. Leave unused time signals at their default settings.

   d. Select the checkmark. The settings are applied to the current program step, and the Step Details panel closes automatically. To cancel the changes, select X; the panel closes without applying them.

   ![Traversing between existing steps](https://espec.com/ewcimg/gwc/figures/S5_10_2-step10-editor-001a.png)

11. To move a step, select its header and select Move Before (<) or Move After (>). For example, select Step 2 and select Move Before to place it before Step 1, or select Move After to place it after Step 3.

    ![Relocating a selected step](https://espec.com/ewcimg/gwc/figures/S5_10_2-step11-editor-001a.png)
    
12. To insert a step, select a step header, the Copy Step(s) is selected by default; select **Insert Step Before** or **Insert Step After**. The selected program step is inserted based on the selected position and the Details panel of the inserted step opens for editing. Changes to the inserted step will apply after selecting the checkmark button. To delete the selected step, select **Delete Step(s)**.   

    ![Inserting a step between existing steps](https://espec.com/ewcimg/gl/figures/2445926883-S4_3_1-step9-001a.PNG)

13. To copy Step 2 between Steps 2 and 3, select the Step 2 header, select **Copy Step(s)**, and select **Step 2** again to confirm the selection. Select the Step 3 header as the destination, and then select **Yes**. To cancel, select **No**, and then select **Cancel**.

    ![Copying step contents](https://espec.com/ewcimg/gl/figures/2445926883-S4_3_1-step9-001a.PNG)

14. To copy a range of steps, select the first step and select **Copy Step(s)**. Select the last step in the range, select the destination step, and then select **Yes**. To cancel, select **No**, and then select **Cancel**.
 
    ![Copying a range of steps](https://espec.com/ewcimg/gl/figures/131982083-S4_3_1-step11b.PNG)

15. To delete a range of steps, select the first step and select **Delete Step(s)**. Select the last step in the range, and then select **Yes**. The range may be selected in either direction. To cancel, select **No**, and then select **Cancel**.

    ![Deleting Step 2 and 3](https://espec.com/ewcimg/gl/figures/1018220975-S4_3_1-step13-000a.PNG)

16. To save the program in the current slot, select the Save button indicated by the upper arrow. To save it in the next slot, select the Save button indicated by the lower arrow.

    ![Saving the program](https://espec.com/ewcimg/gl/figures/28056107-S4_2_2-step11-000a.PNG)

### 5.10.3 Table-Wise Programming 

The procedure for Table-wise programming on a T/EXT chamber is the same as the procedure described in Section 5.3.2. The T/EXT table displays temperature and vibration settings instead of the controller-specific settings shown in the GL chamber examples.

### 5.10.4 Program Details

The Details panel contains settings that apply to the entire selected program rather than to an individual program step. It allows the user to assign a program name, specify the starting temperature and vibration conditions, and select the operation performed when the program ends.

![Program Details of T/EXT chamber](https://espec.com/ewcimg/gwc/figures/S5_10_3-details-001.png)

| Name                     | Description                                                  |
| ------------------------ | ------------------------------------------------------------ |
| Program Number           | Displays the number of the selected program.                 |
| Program Name             | Specifies a unique name for the program.                     |
| Program Start Conditions | Contains the starting conditions applied to the program.     |
| Start Temp               | Specifies the program starting temperature, in °C.           |
| Start Vibe               | Specifies the program starting vibration level, in Grms.     |
| Program End Mode         | Selects the operation performed after the program completes. |

### 5.10.5 Managing a Program: Export, Import and All That 

The EWC V4.1 provides several options for managing programs on a T/EXT chamber. The available operations are Import, Export, Copy, Move or Swap, Rename, Edit, Preview, and Delete. These program-management operations are available regardless of the chamber’s current operating mode.

These operations function as described for the GL Controller System in Section 5.4. Refer to that section for detailed instructions.

### 5.10.6 Editring a Program 

This section explains how to open an existing program for viewing or editing. Select Save to save the changes to the current program slot, or select Save As to save the modified program as a new program in another available slot.

The Program Editor includes tools for deleting, moving, inserting, copying, cutting, and pasting individual steps or ranges of steps. These Table-wise editing tools function as described for the GL Controller System in Section 5.3.2. By default, the Program Editor opens in Step-wise Programming mode.

### 5.10.7 Executing a T/EXT Program

Programs on a T/EXT chamber are executed through the EWC V4.1 UI in the same manner as on other EWC V4.1-equipped Controller Systems. Refer to Section 5.6 for detailed instructions on selecting and running a program.

The Operation Mode page is available from the Menu Bar (1), the Operation Mode button on the Home page (2), or the system menu opened with the Menu button (3).

If the Home page has been customized, a program can also be started directly by selecting its Start Prog. # button (4). To add a program to the Home page, select the Edit button (pen icon) in the secondary menu, then pin the desired program from the Program Run panel. Refer to Section 5.6.3 for instructions.

The following figure shows the Operation Mode page for a T/EXT chamber. Four operation icons are located between the Menu Bar and the Constant Run and Program Run panels. The door-control icon is specific to T/EXT chambers. It displays the door’s current open or closed position and allows the door to be opened or closed. Because the door must be closed before operation can begin, close it using this icon before starting Constant Mode or Program Mode.

Other EWC V4.1-equipped Controller Systems do not display the door-control icon. Their Operation Mode pages include only the three operation-control icons: Stop, Pause/Resume, and Skip. The Program Run panel displays the program created in Section 5.10.3 with additional steps added.

![Operating Mode page](https://espec.com/ewcimg/gwc/figures/S5_10_7-Prog-execute-001.png)

The three operation-control icons function as follows:

* Stop stops the current Constant Mode or Program Mode operation.
* Pause/Resume pauses or resumes a running program.
* Skip advances a running program to the next step.

**_Procedure:_** To execute **PROG1** shown i nthe Program Run panel. 

1. Confirm that the chamber door is closed with the lock icon. Or close the chamber door by selecting the door-control icon, as shwon in the following figure. 

   ![Closing the T/EXT chamber door](https://espec.com/ewcimg/gwc/figures/S5_10_7-Prog-execute-002.png)

2. Select **PROG1**, then:

   * Select **Start Program** if program is to be excuted from Step 1, or
   * Select the desired step in the columns, then select **Start Program**.  

   ![Selecting program for execution](https://espec.com/ewcimg/gwc/figures/S5_10_7-Prog-execute-003.png)

3. **PROG1** is executed, as shown in the following figure. 

   ![T/EXT in program execution mode](https://espec.com/ewcimg/gwc/figures/S5_10_7-Prog-execute-004.png)

   The three operation-control buttons can be used to control the operating mode. 

### 5.10.8 Monitoring a T/EXT Program

The EWC V4.1 UI provides the same program-monitoring functions for a T/EXT chamber as for other EWC V4.1-equipped Controller Systems. During program execution, the status bar displays the operating mode and program status. The Standard Display area and Monitor pages provide information about the running program, including:

* program name and number;
* current step and execution progress;
* temperature and vibration set points and process values;
* elapsed and remaining program time;
* program completion date and time;
* time-signal and refrigeration-system status; and
* trend data recorded during chamber operation.

The following figure shows the Monitor page for a T/EXT chamber. The displayed information may vary according to the chamber configuration and the available control functions.

![Monitor page for a T/EXT program](https://espec.com/ewcimg/gwc/figures/S5_10_8-monitor-001.png)

The Monitor pages, program preview, parameter summary, trend graph, and trend-graph controls operate as described in Section 5.7. Refer to the applicable subsections of Section 5.7 for detailed information about monitoring program execution and viewing recorded data.

# 6 EWC V4.1 Setup Menu 

The Setup menu provides configuration options for controlling and operating the controller and chamber. Since changes to these settings can affect system operation, access should be restricted to authorized users. The system owner, supervisor, or administrator should grant access only to users responsible for configuring the EWC V4.1 and controller system.

As described in Section 2.3.5, **Setup** can be accessed from the Menu Bar, the System Menu, or a configured menu button on the Home page.

**Setup via the Menu Bar**: This is the primary method for accessing **Setup**. Each setup submenu is available from the Setup page, as shown in the following figure.

![Setup menu in the Menu Bar](https://espec.com/ewcimg/gwc/figures/S6-system-menu-000a.png)

**Setup via the System Menu**: Select the Menu button (hamburger icon) on the status bar to open the System Menu, and then select **Setup**. This method provides direct access from the current display.

![Setup menu via the system menu of the Menu button](https://espec.com/ewcimg/gwc/figures/S6-status-bar-001a.png)

**_Note_**: **Setup** can also be accessed from the Home page if the page has been configured to include a Setup menu button. 

The following sections describe the submenus in the order in which they appear in the System Menu. The Configuration submenu is covered in a separate chapter because of its scope 

## 6.1 Set Timers

**Set Timers** provides three timing options: Quick Delay, One Time, and Weekly. Each timing option can be used with one of three Timer Actions: Stop Operation, Run Constant Mode, or Run Program Mode.

To access **Set Timers**, select **Menu** on the Menu Bar, then select **Set Timers**. If no timers have been configured, the Set Timers page is blank, as shown in the first figure. The second figure shows two configured timers: one using **Run Constant Mode** with **One Time**, and the other using **Stop Operation** with **Quick Delay**.

![Set Timers page; no timers configured to run](https://espec.com/ewcimg/gwc/figures/S6_1-set-timer-000.png)

![Set Timers page; two Quick Delay timers](https://espec.com/ewcimg/gwc/figures/S6_1-set-timer-003a.png)

The following table identifies and describes the elements in the above figure. 

| Ref. No. | Element   |  Description      |
|--------| ------------- | ---------------------------------------------- |
| 1  | **Actions**  | Contains the **Edit** and **Delete** buttons for modifying or removing the timer.   |
| 2  | **Timer Name**  | Displays the name assigned to the timer.  |
| 3  | **Timer Action** | Displays the operation the timer will perform.  |
| 4  | **Timing** | Displays the timer type and the applicable date and time information.  |
| 5  | **Controls**  | Contains the **On** and **Off** buttons used to enable or disable the configured timer. |

**_Note:_** The Set Timers feature operates the same across all controller systems covered in this manual. The EWC V4.1 UI and timer functions are consistent regardless of controller type. The examples throughout this section use a Watlow F4T controller to demonstrate EWC V4.1 operation. The operation is via the Web-based UI where a user logs in remotely. 

### 6.1.1 Quick Delay

The main function of **Quick (Delay)** is to delay the start or stop of chamber operation. You specify only the delay time rather than a specific start or stop time, making **Quick (Delay)** convenient for scheduling an action relative to the current time. For example, you can set Constant Mode to start in 10 minutes or 1 hour, stop the current operation in 30 minutes or 2 hours, or start a program in 15 minutes or 6 hours. When you configure and save a Quick (Delay) timer, the timer becomes active automatically, with **On** enabled. After the timer performs the scheduled action, it automatically switches to Off. To restart the timer, select **On**.

The following procedures outline the steps to set **Quick (Delay)** to stop chamber operation after 2 hours, start constant mode within 30 minutes. The same procedure can apply to start a program.

**_Procedure:_** Stop chamber operation after 2 hours

1. Log in using admin or an account with privilege to access the Setup menu. 

    **_Note:_** When operating the EWC V4.1 from the HMI, you can use the localhost account. 

2. Select **Setup**

3. Select **Set Timers**

4. Select **Add** 

5. In the Name field, enter *Quick Stop Op*.

6. Select **Stop Operation**, or confirm it is selected by default.

7. Select **Quick (Delay)**, or confirm it is selected by default.

8. Enter 2 in the Hrs field, as shown in the following figure. **_Note:_** The maximum delay time is 9999 hours. 

    ![Quick (Delay) to stop chamber oepration](https://espec.com/ewcimg/gwc/figures/quick-stopOp-001a.png)

9. Select the checkmark icon. When the **Attention** confirmation dialog box appears, select **Yes** to save the configuration and activate the timer. **_Note:_** Select **No** to return to the timer configuration without saving. To cancel the configuration, select the back arrow icon below the checkmark icon.

10. If you do not want the timer to remain active after saving it, select **Off** under **Controls** (refer to item 5 in the table in Section 6.1).

**_Procedure:_** Start Constant mode after 30 minutes

1. Log in using admin or an account with privilege to access the Setup menu. 

    **_Note:_** When operating the EWC V4.1 from the HMI, you can use the localhost account. 

2. Select **Setup**

3. Select **Set Timers**

4. Select **Add** 

5. In the Name field, enter *Start Const Op 1* for the timer name.

6. Select **Run Constant Mode**. The Constant #1 panel appears at the bottom which will be used by default. **_Note:_** For GL and P300 chamber types, three Constant panels are available for selection.

7. Select **Quick (Delay)**, or confirm it is selected by default

8. Enter 30 in the Mins field, as shown in the following figure. **_Note:_** The maximum delay time is 9999 hours. 

    ![Quick (Delay) to start Constant mode](https://espec.com/ewcimg/gwc/figures/start-const-op-001a.png)

9. Select the checkmark icon. When the **Attention** confirmation dialog box appears, select **Yes** to save the configuration and activate the timer. **_Note:_** Select **No** to return to the timer configuration without saving. To cancel the configuration, select the back arrow icon below the checkmark icon.

10. If you do not want the timer to remain active after saving it, select **Off** under **Controls** (refer to item 5 in the table in Section 6.1). For the purpose of this demonstration to avoid starting the chamber, we select **Off**, as shown below.  

    ![Enable or disable Qucik (Delay) timer action](https://espec.com/ewcimg/gwc/figures/quickdelay-op-001a.png)

### 6.1.2 Timer: One Time

The main function of **One Time** is to start or stop chamber operation once at a specified date and time. After the timer performs the scheduled action, it automatically switches to Off. To use the timer again, edit it to specify a new date and time. 

The following procedures explain how to configure three **One Time** timers: *Start Const 1*, which starts Constant Mode at a specified date and time, *Start Program 1*, which starts Program Mode at a specified date and time, and *Stop Const Mode*, which stops Constant mode at a specified data and time.

**_Procedure:_** Scheduling **One Time** Timer to start Constant mode

1. Log in using admin or an account with privilege to access the Setup menu. 

    **_Note:_** When operating the EWC V4.1 from the HMI, you can use the localhost account. 

2. Select **Setup** 

3. Select **Set Timers**

4. Select **Add** 

5. In the Name field, enter *Start Const 1* for the timer name. The default name is *New Timer*. 

6. Select **Run Constant Mode**. The Constant #1 panel appears at the bottom which will be used by default. **_Note:_** For GL and P300 chamber types, three Constant panels are available for selection.

7. Select **One Time**

8. Enter the month, date and year, or select the date using the calendar icon. The current date is selected by default. 

9. Enter the hour and minute, or select the time using the clock icon. The current time is selected by default. The following figure depicts an example of date and time setting. 

    ![Configure One Time timer to start Constant mode](https://espec.com/ewcimg/gwc/figures/S6_1_1-one-time-constop-001a.png)

10. Select the checkmark icon. When the **Attention** confirmation dialog box appears, select **Yes** to save the configuration and activate the timer. **_Note:_** Select **No** to return to the timer configuration without saving. To cancel the configuration, select the back arrow icon below the checkmark icon. 

11. If you do not want the timer to remain active after saving it, select **Off** under **Controls** (refer to item 5 in the table in Section 6.1).

**_Note:_** Before configuring a One Time timer to start Program Mode, create the program that you want to run. The program must be available for selection when you configure the timer. Refer to Chapter 5 for instructions on creating a program.

**_Procedure:_** Scheduling Timer to start Program mode at a certain date and time

1. Log in using admin or an account with privilege to access the Setup menu. 

    **_Note:_** When operating a GL or T-series chamber from the HMI, you can use the localhost account. 

2. Select **Setup**
3. Select **Set Timers**
4. Select **Add** 

5. In the Name field, enter *Start Program 1* for the timer name. The default name is *New Timer*. 

6. Configure Timer Action as follows: 
    a. Select **Run Program Mode**. The **Select** button appears at the bottom of the screen.
    b. Select **Select** and select a program from the list, as shown below. 
    c. Select **Accept**, select the step number at which the program will start, and then select **Accept**.

    ![Configure One Time timer to start Program mode](https://espec.com/ewcimg/gwc/figures/S6_1_1-start-prog1-004a.png) 

7. Select **One Time**, or confirm it is selected by default.

8. Enter the month, date and year, or select the date using the calendar icon. The current date is selected by default. 

9. Enter the hour, minute, and second, or select the time using the clock icon. The current time is selected by default. 

10. Select the checkmark icon. When the **Attention** confirmation dialog box appears, select **Yes** to save the configuration and activate the timer. **_Note:_** Select **No** to return to the timer configuration without saving. To cancel the configuration, select the back arrow icon below the checkmark icon.

    ![Scheduling of One Time timer to start Program mode](https://espec.com/ewcimg/gwc/figures/S6_1_1-start-prog1-003.png)

**_Procedure:_** Scheduling **One Time** Timer to stop Constant mode

1. Log in using admin or an account with privilege to access the Setup menu. 

    **_Note:_** When operating the EWC V4.1 from the HMI, you can use the localhost account. 

2. Select **Setup** 

3. Select **Set Timers**

4. Select **Add** 

5. In the Name field, enter *Stop Const 1* for the timer name. The default name is *New Timer*. 

6. Select **Stop Operation**. 

7. Select **One Time**

8. Enter the month, date and year, or select the date using the calendar icon. The current date is selected by default. 

9. Enter the hour, minute and AM/PM, or select the time using the clock icon. The current time is selected by default. 

10. Select the checkmark icon. When the **Attention** confirmation dialog box appears, select **Yes** to save the configuration and activate the timer. **_Note:_** Select **No** to return to the timer configuration without saving. To cancel the configuration, select the back arrow icon below the checkmark icon. 

11. If you do not want the timer to remain active after saving it, select **Off** under **Controls** (refer to item 5 in the table in Section 6.1).

### 6.1.3 Timer: Weekly  

The main function of **Weekly** is to repeat a timer action on selected days and at specified times each week. This recurring schedule can be used to automate chamber operation, such as starting an operation mode at a designated time on a particular day of the week.  

The following two procedures outline the steps to configure **Weekly** to start Constant mode and Program mode at a designated day and time. 

**_Procedure:_** Setting **Weekly** to start Constant mode at 10 AM on Monday, Wednesday and Friday. 

1. Log in using admin or an account with privilege to access the Setup menu. 

    **_Note:_** When operating the EWC V4.1 from the HMI, you can use the localhost account. 

2. Select **Setup** 

3. Select **Set Timers**

4. Select **Add** 

5. In the Name field, enter *Start Weekly Const 1* for the timer name. The default name is *New Timer*. 

6. Select **Run Constant Mode**. The Constant #1 panel appears at the bottom which will be used by default. **_Note:_** For GL and P300 chamber types, three Constant panels are available for selection.

7. Select **Weekly**

8. In the Time field, enter 10:00 AM, or select the time using the clock icon.

9. Select **Mon**, **Wed** and **Fir**. Refer to the following figure for details. **_Note:_** For daily repetition, simply select all days of the week. 

    ![Scheduling of One Time timer to start Program mode](https://espec.com/ewcimg/gwc/figures/S6_1_3-weekly-start-const1-001.png)

10. Select Save (checkmark icon) to save the configuration and start the timer. **_Note:_** To cancel the configuration without saving it, select the back arrow icon below the checkmark icon. 

11. If you do not want the timer to remain active after saving it, select **Off** under **Controls** (refer to item 5 in the table in Section 6.1). Refer to the following figure for details. 

    ![Scheduling of One Time timer to start Program mode](https://espec.com/ewcimg/gwc/figures/S6_1_3-weekly-start-const1-002.png)

**_Note:_** Before configuring a One Time timer to start Program Mode, create the program that you want to run. The program must be available for selection when you configure the timer. Refer to Chapter 5 for instructions on creating a program.

**_Procedure:_** Setting **Weekly** to start Program mode at 10 AM on Tuesday, Thursday and Saturday. 

1. Log in using admin or an account with privilege to access the Setup menu. 

    **_Note:_** When operating a GL or T-series chamber from the HMI, you can use the localhost account. 

2. Select **Setup**
3. Select **Set Timers**
4. Select **Add** 

5. In the Name field, enter *Start Weekly Prog 1* for the timer name. The default name is *New Timer*. 

6. Configure Timer Action as follows: 
    a. Select **Run Program Mode**. The **Select** button appears at the bottom of the screen.
    b. Select **Select** and select a program from the list, as shown below. 
    c. Select **Accept**, select the step number at which the program will start, and then select **Accept**.

    ![Scheduling of One Time timer to start Program mode](https://espec.com/ewcimg/gwc/figures/S6_1_3-weekly-start-prog1-001.png)

7. Select **Weekly**

8. In the Time field, enter 10:00 AM, or select the time using the clock icon.

9. Select **Tue**, **Thu** and **Sat**. Refer to the following figure for details. **_Note:_** For daily repetition, simply select all days of the week. 

    ![Scheduling of One Time timer to start Program mode](https://espec.com/ewcimg/gwc/figures/S6_1_3-weekly-start-prog1-002.png)

10. Select the checkmark icon. When the **Attention** confirmation dialog box appears, select **Yes** to save the configuration and activate the timer.

    ***Note:*** Select **No** to return to the timer configuration without saving. To cancel the configuration, select the back arrow icon below the checkmark icon.


11. If you do not want the timer to remain active after saving it, select **Off** under **Controls** (refer to item 5 in the table in Section 6.1). Refer to the following figure for details. 

    ![Scheduling of One Time timer to start Program mode](https://espec.com/ewcimg/gwc/figures/S6_1_3-weekly-start-prog1-003.png)


### 6.1.4 How to Remove or Edit Timers

A timer (**Quick (Delay)**, **One Time**, or **Weekly**) can be edited or removed from the Set Timers list at any time, including after it has initiated its scheduled action.

Removing or editing a timer does not stop an action that it has already initiated. For example, if a **One Time** timer starts Program #1 and the timer is then edited or removed, the chamber continues running the program until the program is completed or stopped manually.

After a **One Time** timer performs its scheduled action, it automatically switches to **Off**. To use the timer again, edit it, specify a new date and time, save the changes, and switch the timer to **On**.

A Weekly timer repeats its scheduled action on the selected days and at the specified time each week. It continues following this schedule until it is switched to Off, edited, or removed. Switching the timer to Off prevents future scheduled actions but does not stop a chamber operation that the timer has already initiated.  

The Edit and Delete buttons are described in the table in Section 6.1. To modify a timer, select its Edit button. To remove a timer, select its Delete button. When the confirmation dialog box appears, select **Yes** to delete the timer or **No** to cancel.

## 6.2 Firmware History 

The EWC V4.1 UI follows the general interface layout developed by ESPEC Japan and retains the Firmware History page from that design. This page is intended for firmware version information associated with the GL Controller and does not display EWC V4.1 firmware history. Therefore, the page is grayed out and cannot be accessed. The EWC V4.1 provides its firmware information separately.

For information about EWC V4.1 firmware versions and updates, refer to Chapter 10.

## 6.3 Set Sampling 

The settings on this page determine which data appear in the trend graph in the Monitor menu. Each data point collected from the chamber is assigned a date and time based on the clock displayed in the HMI status bar (see Section 2.4.2). To ensure accurate timestamps, set the EWC V4.1 to the current date, time, and local time zone. For instructions, refer to Section 7.2.

The Set Sampling page contains three main components: (1) data-logging frequency, (2) data-logging mode, and (3) logging items.

To prevent excessive data accumulation and maintain sufficient storage space and overall EWC V4.1 responsiveness, regularly delete unneeded log data by selecting **Delete all logged Data**, identified by arrow No. 4 in the following figure. Before deleting the data, it may be downloaded and archived. For download instructions, refer to Section 4.9.8 or 5.7.7.

![Options of the Set Sampling page](https://espec.com/ewcimg/gl/figures/3644375677-S5_3-set-sampling-001a.PNG)

| No. | Name               |Description  |
|---|------------------|---------------------------------------------------|
| 1      | Sampling Frequency | Selects the data-logging interval. |
| 2      | Logging Mode       | Selects the data-logging mode: Always or Running. |
| 3      | Logging Item       | Selects the items to include in the data log. |
| 4      | Clear Data         | Clears the existing data log. |

Data logging is controlled by the sampling frequency and logging mode, identified as Items 1 and 2 in the table, respectively. The default sampling interval is 5 seconds. To use a different interval, enter the desired value under Item 1.

Two logging modes are available: Always and Running. When Always is selected, data are logged continuously. When Running is selected, data are logged only while the chamber is operating in Constant or Program mode.

Data points and measurement types, such as temperature and humidity, can be selected for display in the trend graph. To include an item in the data log, select its corresponding check box, as shown in the following figure. Scroll down the page to view and select additional items.

A color can be assigned to each item to distinguish its plot in the trend graph. Additional trend graphs can be created using the + button. The vertical-axis scale can be adjusted using Y Axis Max and Y Axis Min. Detailed instructions for these settings are provided in the following sections.

![Item selection, data type and color options](https://espec.com/ewcimg/gl/figures/3968747127-S6_3-set-sampling-003a.PNG)

| No. | Description |
|---|----------------------------------------|
| 1   | Default log name for trend graph preview. The first log is called *default*.  |
| 2   | Creates a new log using the + button. The new log is initially named new and can be renamed using Item 4. |
| 3   | Deletes the selected log using the trash-bin button. |
| 4   | Specifies or edits the name of the selected log. |
| 5   | Lists the data items available for inclusion in the selected log. |
| 6   | Sets the minimum and maximum values of the trend graph’s vertical axis. |
| 7   | Assigns a display color to each data item for identification in the trend graph. |
| 8   | Applies the settings using Save. To discard the changes and return to the previous page, select Back from the secondary menu. | 


### 6.3.1 Set Data Log in any Mode

The following procedure explains how to configure data logging in any operating mode using a 5-second sampling interval. With this setting, data points are logged every five seconds. The procedure uses the GL chamber's HMI as an example. The same general procedure applies to other supported chamber controllers when the EWC V4.1 is accessed remotely through a Web browser.

**_Procedure_**:

1. Ensure that the chamber is powered on:

   * If the chamber is already on and the GL HMI is in sleep mode, tap the HMI screen to wake it, and then proceed to Step 2.

   * If the chamber is off, set the main power breaker to ON and allow approximately one minute for startup.

   On a GL chamber, the system automatically logs in to the default localhost account and becomes ready for operation. For other supported controllers, access the EWC V4.1 through a Web browser before proceeding to Step 2.

2. Open the Set Sampling page:

   * On the GL HMI, select the Menu button (1) in the status bar. Confirm that the floating keyboard is enabled. A diagonal bar across the keyboard icon indicates that it is disabled. If necessary, select the keyboard icon (2) to enable it.

   * When accessing the EWC V4.1 through a Web browser, select the Menu button (1). The floating keyboard is not required.

   Select **Setup** (3), followed by Set Sampling (4).

    ![Accessing the Set Sampling page](https://espec.com/ewcimg/gl/figures/2960242964-S5_3_1-step1-001a.PNG)

3. Configure the data-logging settings:

   a. Select **Delete all Logged Data** (callout 1) to clear the existing log data.

   b. Select the sampling-frequency field (callout 2) and enter 5:

      * On the GL HMI, enter the value using the pop-up keypad.
      * When accessing the EWC V4.1 through a web browser, enter the value using the computer keyboard.

   c. Select Always to enable data logging in all operating modes.

   d. Select Save to apply the settings.
 
   ![Setting up data log file](https://espec.com/ewcimg/gl/figures/3028734154-S5_3_1-step3-001aa.PNG)

4. Confirm that the required logging items are selected. A check mark in an item’s check box indicates that the item will be included in the data log. By default, the items shown with check marks in the preceding figure are selected.  

### 6.3.2 Set Data Log in Program Mode 

The following procedure explains how to configure data logging during Program operation using a 5-second sampling interval. With this setting, selected data points are logged every five seconds while the chamber is running.

**_Procedure_**:

1. Complete Steps 1 and 2 of Section 6.3.1 to access the **Set Sampling** page. 

2. Configure the data-logging settings:

   a. Select **Delete all Logged Data** (callout 1) to clear the existing log data.

   b. Select the sampling-frequency field (callout 2) and enter 5:

      * On the GL HMI, enter the value using the pop-up keypad.
      * When accessing the EWC V4.1 through a Web browser, enter the value using the computer keyboard.

   c. Select Running so that data are logged only while the chamber is operating.

   d. Select Save to apply the settings. 
 
    ![Setting up data log file](https://espec.com/ewcimg/gl/figures/3028734154-S5_3_1-step3-001aa.PNG)

3. Confirm that the required logging items are selected. A check mark in an item’s check box indicates that the item will be included in the data log. By default, the items shown with check marks in the preceding figure are selected.

### 6.3.3 Example: Creating Custom Log 

This example explains how to create a custom log and compare its trend graph with that of the default log. The chamber will operate using Program 2, described in Section 5.5. The custom log will include the program status, step, ID, and name; temperature setpoints and process values; refrigeration status; and alarms.

**_Procedure_**:

1. Select **Setup**, followed by **Set Sampling**.

2. Select the default log. Confirm that Status, Temp Air SP, Temp Prod. SP, and their corresponding PV items are selected, as shown in the following figure. Select Save to apply the settings. Then select Monitor, followed by Trend, to view the default log.

    ![Default log setting](https://espec.com/ewcimg/gl/figures/2342323574-S6_3_3-step2-001.PNG)

3. Select **Setup**, followed by **Set Sampling**.

4. Create a new log named custom1:

   a. Select +.

   b. Enter custom1 in the log-name field.

5. Select the following items for the custom1 log:

    - *Status*
    - *PGM Step*
    - *PGM ID*
    - *PGM*
    - *Temp Air SP, Temp Prod. SP, Temp Air PV, Temp Prod. PV, and Temp EN*
    - *Refrig* 
    - *Alarms* 

6. Select **Save**, followed by Yes in the dialog box. 

7. Select **Operation Mode**, then execute Program 2. 

8. Select **Monitor**, followed by the **Trend** submonitor page. The log being displayed is the *default* log. 

    ![Trend of default log setting](https://espec.com/ewcimg/gl/figures/3813115736-S6_3_3-step8-002.PNG)

9. Select the **Trend** icon in the upper-right (see arrow 1) and check the *custom1* box (arrow 2) to display *custom1* log.   

    ![Selecting custom log](https://espec.com/ewcimg/gl/figures/1616083375-S6_3_3-step9-0022a.PNG)

10. Trend graph based on *custom1* is now displayed, which can be compared to the *default* log. 

    ![Trend graph of custom setting](https://espec.com/ewcimg/gl/figures/186329913-S6_3_3-step10-002.PNG)

## 6.4 Alarm/Operation History 

The Alarm/Operation History page displays a history of chamber operation, including alarms and warnings, operating modes, and operating statistics. 

The operation history is generated from and linked to information stored in the data log. Therefore, the history log can extend as far back as the earliest available data in the data log.

**_Note:_** To maintain available EWC V4.1 storage space and overall system responsiveness, clear unneeded log data regularly. Before clearing the data log, review or archive any required information from the Alarm/Operation History page. 

The following procedure uses the GL chamber’s HMI as an example. The same general procedure applies to chambers equipped with other supported controllers when the EWC V4.1 is accessed remotely through a Web browser. 

**_Procedure_**:

1. Ensure that the chamber is powered on:

   * If the chamber is already on and the GL HMI is in sleep mode, tap the HMI screen to wake it, and then proceed to Step 2.
   * If the chamber is off, set the main power breaker to ON and allow approximately one minute for startup.

   On a GL Controller, the HMI automatically logs in to the default localhost account and becomes ready for operation. For other supported controllers, access the EWC V4.1 through a web browser before proceeding to Step 2.

2. Select Setup from the Menu Bar (arrow 1), followed by the Alarm/Operation History tab (arrow 2) 

    ![Accessing the Alarm/Operation History page](https://espec.com/ewcimg/gl/figures/4247892763-S5_4-accessing-hist-page-001a.PNG)

The Alarm/Operation History page contains three tabs, each presenting a different type of chamber-operation information. The tabs are shown in the following figure and described in the accompanying table.

![Operation history of the chamber](https://espec.com/ewcimg/gl/figures/3791077674-S5_4-alarm-main-page-001aa.PNG)

| No. | Name     | Description  | 
|---|----------|---------------------------------------------------|
|  1  | Alarm | Lists alarms and warnings recorded during chamber operation. | 
|  2  | Operations | Lists changes in the chamber’s operating mode. | 
|  3  | Utilization | Displays statistical information about chamber operation. This tab is also called *Operation Statistics*. | 

**_Note:_** The order of the Alarm, Operations, and Utilization tabs may vary depending on the EWC V4.1 software version. In the version illustrated above, the tabs appear in the following order: Alarm, Operations, and Utilization. In other versions, Operations may appear first, followed by Alarm and Utilization. The content and functions of the tabs remain the same; only their order and corresponding item numbers differ. 

### 6.4.1 Alarms and Warnings   

Details of alarms and warnings recorded during chamber operation are presented in five columns. Events are listed in reverse chronological order, with the most recent event at the top. Use the scroll bar to view additional entries.

![List of Alarm/Warning](https://espec.com/ewcimg/gl/figures/2664764610-S5_4_1-alarm-list-002a.PNG)

| No. | Name    | Description |
|---|------------------|---------------------------------------------------|
|  1     | Type    |Identifies the event as an alarm (ALM) or warning (WAR) and displays its event ID. |
|  2     | Alarm   | Displays the alarm or warning message. |
|  3     | Trip Time | Displays the date and time when the alarm or warning occurred. | 
|  4     | Clear Time | Displays the date and time when the alarm or warning was cleared. | 
|  5     | Trend Graph | Opens the trend graph for the period in which the event occurred. | 

The Trend Graph column provides a link to the trend graph associated with each event. The graph plots the selected data points and marks triggered events along a timeline, providing a visual overview of chamber conditions before, during, and after each event.

The following example explains how to open and review the trend graph associated with an overheating alarm recorded during chamber operation. Overheating Alarm is used because it represents an event that may occur during a production run.

**_Procedure_**: Example 

1. Locate Overheating Alarm, as shown in the following figure. Select its trend-graph icon (arrow). 

    ![Viewing trend graph and details of the selected alarm](https://espec.com/ewcimg/gl/figures/2310942176-S5_4_1-step1-002a.PNG) 

2. Review the event details in the trend graph. In this example, the graph shows that Overheating Alarm was active from 3:41 p.m. to 3:48 p.m. (arrow 1) during Constant operation. At the time of the event, the Temp Air process value (PV) had reached its setpoint (SP).

   For further analysis, use the trend-graph controls (arrow 2) to download the plotted data. For additional information, refer to Section 4.9.7. This is the same trend-graph interface available from the Monitor page.

    ![Details of the selected alarm](https://espec.com/ewcimg/gl/figures/3000926666-S5_4_1-step2-002a.PNG)

3. Select the Back button (arrow 3 in the preceding figure) to return to the Alarm/Warning table.
   

### 6.4.2 List of Operating Modes

The second subpage of **Alarm/Operation History** provides a list of chamber operating modes, also consisting of five columns. Operating modes are listed in a top-down order, with recent ones at the top, earlier ones at the bottom. The table can scroll up or down by swiping the touchscreen in the down/up direction, namely, swipe the touchscreen up to scroll down the table. The table in the figure only shows few items on the list; scroll down the table to view earlier operating modes recorded on the table. 

![A table listing operating modes](https://espec.com/ewcimg/gl/figures/4127612676-S5_4_2-mode-display-003a.PNG)

| No. | Name    | Description |
|---|------------------|---------------------------------------------------|
|  1     | Entry    | Lists the entry number of each operating mode; entry number 1 is assigned to the most recent operating mode (at the top of the list)  |
|  2     | Operation (mode)   | Lists the type of operating mode: standby, constant, program, remote access, etc. |
|  3     | Details | Lists a brief description of each operating mode; detail is listed only for alarm and program mode | 
|  4     | Date/Time | Lists date and time when the operating mode or event took place | 
|  5     | Trend Graph | Provides an access link to view the trend graph when the operating mode (or event) occurred | 

The following procedure outlines the steps to open a trend graph to view details of a tripped alarm, entry number 135 in the table, that occurred during the chamber constant operation. The alarm (entry 135) is selected for this example to coincide with that in Section 6.4.1, since this incident may reflect real event during a production run. 

**_Procedure_**: Example 

1. Locate entry 135 (first column) for the **Alarm**, as depicted in the figure below. Select the trend graph icon (see arrow). 

    ![Viewing trend graph and details of the selected alarm](https://espec.com/ewcimg/gl/figures/2676937678-S5_4_2-step1-002a.PNG)

2. The timeline in the trend graph specifically covers the alarm mode that occurred at 3:41 PM. According to the plot, alarm was tripped due to overheating that occurred when the Temp Air process value (PV) reached the SP value. Data points of this graph may be downloaded (see arrow 2) for analysis. Refer to Section 4.9.7 for further details. 

    ![Details of the selected alarm](https://espec.com/ewcimg/gl/figures/3151710646-S5_4_2-step2-002ab.PNG)

3. Select the back button (see arrow 3 in above figure) to return to the operating mode table.


### 6.4.3 Operation Statistics: Donut Chart 

Percentage of each operation mode according to the logged data is presented as a donut chart to provide a quick overview of the overall operating statistics of the chamber, as depicted in the following figure.

![Donut chart display of the overall history of the chamber](https://espec.com/ewcimg/gl/figures/3995959319-S5_4-op-stats-001.PNG)

## 6.5 Set Protection (User Settings)

The Set Protection (User Settings) page provides settings for HMI automatic login, blocking changes made remotely through the Web-based UI, remote communication through TCP/IP and serial interfaces, HTTP/HTTPS access to the Web-based UI, Samba file sharing, and Multicast DNS (mDNS) name resolution.

The EWC V4.1 provides two distinct remote-access methods. The Web-based UI provides operating functions comparable to those available through the EWC V4.1 touchscreen HMI, allowing a remote user to operate the EWC V4.1 and control the chamber. In contrast, TCP/IP and serial communication use native text commands to communicate directly with the chamber controller, bypassing the EWC V4.1 user interface and its normal operating workflow. Protection settings for both methods are configured on the EWC V4.1 HMI.

![Set Protection page with options to enable or disable remote access](https://espec.com/ewcimg/gwc/figures/S6_5-set-protect-001a.png)

| No. | Description    |
|-----|------------------------------------------------------------|
|   1 | HMI autologin can be enabled or disabled. Disabling autologin provides additional protection by requiring the user to log in.  |
|   2 | When multiple users are operating the chamber, select **On** to prevent remote users from making changes through the Web-based UI.  |
|   3 | Remote communication through a TCP/IP or serial interface can be set to **Disabled**, **Monitor Only**, or **Monitor and Control**. **Disabled** blocks all remote communication. **Monitor Only** permits monitoring commands, while **Monitor and Control** permits both monitoring and set commands. |
|   4 | The EWC V4.1 can be accessed remotely through its Web-based UI using HTTP on port 80 or HTTPS on port 443. The default setting, HTTP/HTTPS, permits either protocol. HTTPS encrypts communication between the Web browser and the EWC V4.1; HTTP does not. |
|   5 | The EWC V4.1 supports file sharing through Samba and local network name resolution through Multicast DNS (mDNS). Each feature can be enabled or disabled using its Off/On button.  |

**_Note:_** The EWC V4.1 uses a self-signed certificate for HTTPS communication. Although the connection between the client device and the EWC V4.1 is encrypted, the certificate is not issued by a certificate authority (CA) trusted by the client device. Consequently, the Web browser displays a security warning because it cannot verify the certificate’s authenticity. This warning does not mean that the communication is unencrypted.

Configure these options on the HMI before using the Web-based UI. Options 1, 4, and 5 can be configured only on the HMI; they are not available through the Web-based UI, as shown in the following figure.

![Remote communication: TCP/IP and Serial](https://espec.com/ewcimg/gwc/figures/S6_5-set-protection-web-ui-003.png)

The following procedures provide a quick way to enable (or disable) HMI autologin, remote TCP/IP or serial communication and remote access via a Web browser.      

### 6.5.1 HMI autologin

*This corresponds to item 1 in the table in Section 6.5.*

The HMI automatic login feature controls access to certain operating elements and buttons. When automatic login is enabled, the HMI automatically maintains access to the protected controls. 

When automatic login is disabled and no user is logged in, the protected controls are unavailable and appear grayed out, as shown in the following figure. 

![No user logged in; most vital buttons are grayed out](https://espec.com/ewcimg/gwc/figures/S6_5-no-user-logged-in-001.png)

To regain access to the system, select the Log-in icon in the status bar (see arrow) and select the **Auto Login** button, also indicated by an arrow, as shown in the following figure.

![Log back in via Auto Login on the HMI](https://espec.com/ewcimg/gwc/figures/S6_5-auto-log-in-001a.png)

**_Note:_** The Block Changes from HMI/HTTP option is also available on this screen. It provides the same options as those on the Set Protection (User Settings) page. 

### 6.5.2 Block Changes from HMI/HTTP 

*This corresponds to item 2 in the table in Section 6.5.* 

The Block Changes from HMI/HTTP feature helps prevent conflicting changes when multiple users are operating the chamber. The user who enables the blocking mechanism retains control of the chamber settings, while users accessing the chamber through the other interface are prevented from making changes.

The blocking mechanism works in both directions. A local user operating the chamber through the HMI can block changes from remote users accessing the Web-based UI. Similarly, a remote user can block changes from the HMI while operating the chamber through the Web-based UI.

This control-locking mechanism is available on two different places: 

1. Set Protection (User Settings): Refer to the figure and item 2 in the table in Section 6.5. To turn on the control-locking mechanism, select **On**. 
2. Login page on the HMI

The following figure shows the Login page on the HMI when the control-blocking mechanism has been set to **On**. This option will not appear if it has been set to **Off** (via the Set Protection page).  

![Turn on Control-blocking mechanism on the log-in page](https://espec.com/ewcimg/gwc/figures/S6_5-control-blocking-mechanism-002.png)

When one user enables the control-locking mechanism, a user who subsequently logs in through the other interface sees the chamber operation buttons on the Overview (Home) page grayed out and unavailable. The affected controls include the Start, Stop, and Pause buttons for Constant and Program operation, as shown in the following figure.

![Control-locking mechanism limites control of the chamber](https://espec.com/ewcimg/gwc/figures/S6_5-lock-screen-000.png)

For example, if a local HMI user has blocked changes from the Web-based UI, a remote user who attempts to change a chamber setting receives an Authentication Error message, as shown in the following figure.

![Log back in via Auto Login on the HMI](https://espec.com/ewcimg/gwc/figures/S6_5-lock-screen-001.png)

To prevent other users from changing chamber settings while you are working on an important project, enable the control-locking mechanism each time you log in.

### 6.5.3 Remote TCP/IP or Serial Communication Options

*This corresponds to item 4 in the table in Section 6.5.*

The EWC V4.1 communicates with the supported chamber controllers over TCP/IP or a serial connection, as described in Section 2.1.3. The GL Controller System is an exception because its communication interface with the EWC V4.1 is internal. Section 2.1.3 describes how to operate and control the chamber through the EWC V4.1, either locally using its HMI or remotely using the web-based UI.

The EWC V4.1 also provides access to the native text-command interface of the supported chamber controllers. Through the EWC V4.1's TCP/IP connection, you can send native text commands directly to the controller. Because the P300 supports multiple serial communication protocols, you can also communicate with it directly through its available serial interface, without using the EWC V4.1. Available communication interfaces depend on the controller model.

**_Note:_** Although the P300 controller supports multiple serial communication interfaces, only one can be used at a time. The same rule applies to a Watlow F4T if both its Modbus RTU and Modbus TCP are used. 

TCP/IP command communication is provided through the EWC V4.1's port-forwarding capability. For example, when the EWC V4.1 communicates with a Watlow F4T over its internal LAN, the F4T is not accessed directly from the main network. Instead, you send the F4T’s native commands to the EWC V4.1's IP address on TCP port 502. The EWC V4.1 then forwards the commands through its internal Ethernet connection to the F4T. Serial command communication is provided through the configured serial hardware using TCP port 10001. Both methods operate independently of the HMI and web-based UI.

The following table summarizes the communication paths and command-handling methods for the supported controllers discussed in this manual. 

| Controller | EWC V4.1-to-controller connection   | Command handling    |
| -----------|----------------------|----------------------------------|
| **GL Controller** | Internal | The EWC V4.1 applies the API script to handle the GL commands internally.  |
| **P300**   | External: RS442, RS232, RS485 | The EWC V4.1 forwards commands through its serial connection to the P300 controller.    |
| **SCP220** | External: RS232  | The EWC V4.1 forwards commands through its serial connection to the SCP220 controller.   |
| **ES102**  | External: RS232 | The EWC V4.1 forwards commands through its serial connection to the ES102 controller.  |
| **Watlow F4** | External: RS232 | The EWC V4.1 forwards commands through its serial connection to the F4 controller.  |
| **Watlow F4T** | External: Modbus TCP/IP or Modbus RTU | The EWC V4.1 forwards commands through the internal Ethernet connection to the F4T controller via Modbus TCP/IP or through a serial connection iva Modbus RTU. |

Remote communication can be assigned one of the following permission levels listed in the following table. Both TCP/IP and serial communication options are set to **Disabled** by default, as shown in the following figure.  

| Communication Option | Description | 
|------------------|----------------------------------------------|
| **Disabled** |  Blocks remote command communication. |
| **Monitor Only** |  Permits monitoring commands but prevents commands that change controller settings or operation. |
| **Monitor and Control** | Permits both monitoring and control commands. | 

![Selecting remote communication options](https://espec.com/ewcimg/gwc/figures/command-comm-options-001.png)

For the GL Controller System, TCP/IP is the default interface for remote command communication. If the optional serial communication feature is installed, permission levels can be configured separately for TCP/IP and serial communication. For controllers connected to the EWC V4.1 through a serial interface, such as the SCP220, the EWC V4.1 provides a forwarding mechanism between its TCP/IP and serial connections. A remote device sends the controller’s native commands to the EWC V4.1's IP address on TCP port 10001, and the EWC V4.1 forwards them through its serial connection to the controller.

The following procedure shows how to set a remote communication using TCP/IP so that the user can issue native text commands to the GL Controller.  

**_Procedure:_** Setting remote communication with the GL Controller via TCP/IP using both Monitor and Control option on the HMI. 

1. Log in using an account with administrative privileges. The system’s localhost user account is one option.
2. Access the Home page, and then select **Set Protection (User Settings)** (see arrow). 

    ![Accessing **Set Protection**](https://espec.com/ewcimg/gl/figures/3119455434-SN2_10_1-set-protection-001.png)

    **_Note:_** If this button is unavailable, select Setup on the Menu Bar, and then select **Set Protection (User Settings)** (see arrow).

    ![Accessing **Set Protection** from the Setup menu](https://espec.com/ewcimg/gl/figures/1571179245-SN2_10_1-step3-001a.png)

3. In the Remote TCP/IP Communication field, select **Monitor and Control** (see arrow). 

    ![Enabling remote TCP/IP communication](https://espec.com/ewcimg/gl/figures/936457416-SN2_10_1-step4-001a.png)

**_Note:_** The same procedure applies to other supported controllers. 

Details examples of remote communication for various controllers are presented in Section 7.1.6. 

### 6.5.4 Network Remote Access

*This corresponds to item 4 in the table in Section 6.5, specifically for GL and T-series chambers.* 

The HTTP/HTTPS Access option controls remote access to the EWC V4.1 UI through a Web browser. This option is enabled by default, allowing authorized users on the network to monitor and operate the chamber remotely. Browser access is particularly important for chambers without a EWC V4.1 HMI, where the Web-based UI is the primary interface for operating the EWC V4.1.

The following procedure explains how to enable Web-browser access locally from the EWC V4.1 HMI. The figures show a EWC V4.1 installed on a GL chamber. The same procedure applies to a T-Series chamber.

**_Procedure_**: 

1. Log in using an account with administrative privileges. The localhost account can be used when operating directly from the EWC V4.1 HMI.

2. From the Home page, select **Set Protection (User Settings)**.

    ![Accessing **Set Protection** settings option](https://espec.com/ewcimg/gl/figures/3119455434-SN2_10_1-set-protection-001.png)

    **_Note:_** If this button is unavailable on the Home page, select Setup from the Menu Bar, and then select **Set Protection (User Settings)**.

    ![Accessing **Set Protection** page from the Setup menu](https://espec.com/ewcimg/gl/figures/1571179245-SN2_10_1-step3-001a.png)

3. Select **HTTP/HTTPS Access**, and then select **Yes** to confirm the change.

    ![Enabling local network remote access on GL Controller](https://espec.com/ewcimg/gl/figures/3200028559-SN2_10_2-step3-001a.png)

   The GL Controller system will proceed to reboot, which will take a few seocnds to complete. 

4. Wait for the EWC V4.1 to reboot and display the Home page. The reboot is required to apply the setting. 

5. To verify the setting after the reboot, return to Set Protection (User Settings) as described in Step 2.

6. Obtain the EWC V4.1 IP address or hostname as described in Section 7.1.4.

7. From a PC on the local network, open a supported Web browser and enter one of the following addresses: 

    http://IP-address/ 

    or 

    http://hostname.local/ 

    Replace IP-address or hostname with the applicable value obtained in Step 6. 

    **_Note:_** Access by hostname requires mDNS name resolution to be enabled and supported by the client device and network. If the hostname cannot be resolved, access the EWC V4.1 by its IP address. Refer to Section 6.5.5 for information about mDNS and its network limitations.

The following figure shows the EWC V4.1 UI accessed in Google Chrome by its IP address:

http://10.30.200.247/

![EWC V4.1 via a Web-based UI](https://espec.com/ewcimg/gl/figures/2508351595-SN2_10_2-web-access-example1a.png)

The following figure shows the EWC V4.1 UI accessed in Google Chrome by its hostname:

http://gl-epl-3.local/

![EWC V4.1 via a Web-based UI](https://espec.com/ewcimg/gl/figures/1183325582-SN2_10_2-web-access-example2a.png)

### 6.5.5 File Sharing and Name Resolution 

*This corresponds to item 5 in the table in Section 6.5.*

The Windows File Share/Name option provides two network services: file sharing through Samba and local hostname resolution through Multicast DNS (mDNS).

Samba enables the EWC V4.1, which runs GNU/Linux, to share files and folders with Windows computers using the Server Message Block (SMB) protocol. When file sharing is enabled, authorized users can access shared EWC V4.1 files and folders through Windows File Explorer. Samba manages SMB communication and user authentication in the background.

The Windows File Share/Name option can be configured locally through the EWC V4.1 HMI or a monitor connected directly to the EWC V4.1 HDMI or video port.

As defined in Section 1.6, mDNS allows devices on the same local network to locate the EWC V4.1 by its hostname instead of its IP address without requiring a conventional DNS server. For example, if the EWC V4.1 hostname is gl-epl-3, it can be accessed using:

http://gl-epl-3.local/

**_Note:_** Hostname access depends on the client device and network configuration. Because mDNS generally does not operate across routers, VLANs, or different network segments, the EWC V4.1 may need to be accessed by its IP address instead.

## 6.6 ROM/Firmware Information 

The EWC V4.1 uses a dual-partition firmware architecture to improve system reliability and availability. It is initially shipped with identical firmware on both partitions. After firmware updates are applied, the partitions may contain different versions. The EWC V4.1 boots from and runs the firmware stored on one partition at a time.

Firmware updates containing bug fixes or new features can be installed using either of the following methods:

1. Over-the-air update
2. Offline (manual) update 

After a successful update, the EWC V4.1 restarts and runs the new firmware. Existing configuration settings and data log files are retained for use with the new firmware. If the EWC V4.1 cannot boot from the updated partition or detects a damaged software component, it automatically restarts and boots from the partition containing the previous stable firmware. This recovery mechanism prevents an unsuccessful update from leaving the EWC V4.1 inoperable and helps minimize downtime.

The ROM/Firmware Information page consists of three tabs (or subpages): Version, Over-the-air Updates, Manual Updates. They wil lbe be discussed in the following subsections. 

### 6.6.1 Version

The Version tab, also referred to as Installed Version, displays information about the firmware and software components installed on the EWC V4.1. This information includes the package name, operating system ID, control software version, front-end version, and back-end version.

![Version page](https://espec.com/ewcimg/gl/figures/2028707115-S5_6_1-subpage1a.PNG)

Use the information on this tab to verify the installed versions against the versions released by ESPEC. 

### 6.6.2 Over-the-Air Update 

The **Over-the-Air Update** page displays information about automatic update and remote management service. The process provides remote service support with risk tolerant and efficient over-the-air update via a cloud service provider (called Mender IO) through a unique registration number linked to each EWC V4.1 (and chamber). 

![Over-the-Air Update setup page](https://espec.com/ewcimg/gl/figures/1079910449-S5_6_2-subpage2a.PNG)

Automatic firmware update is enabled by default with the check mark in the box (depicted in the figure). Over-the-Air update can only happen if the target EWC V4.1 has access to the Internet. This update option can be disabled by the customer by unchecking the box. If a new update package is available, update process will commence when the target chamber is in standby mode. 

The Remote Management Service is a feature that allows ESPEC software engineering team to access and troubleshoot the GL Controller remotely through Mender. It is disabled by default indicated by the red triangle status icon, depicted in the figure. 

Customer and their IT department have complete control and freedom to dictate the use of Mender cloud service and Remote Management Service. Should they decide to use the service, they must proceed as follows:

1. Set EWC V4.1 with access to the Internet
2. Start the EWC V4.1 or the GL Controller System
3. Access the **Firmware** submenu under **Settings**
4. Enable the Remote Management Service (check the ``Enabled'' box)
5. Save the setting via the **Save** button (in the upper-right corner)
6. Reboot the EWC V4.1 or the GL Controller System via the **Accessory** page (refer to 6.11 for details)

### 6.6.3 Manual Update via HMI 

A firmware update can be installed locally from a USB storage device through the EWC V4.1 HMI. This method is useful for a GL or T-Series chamber operating as a standalone system or whenever an over-the-air update cannot be obtained through the Internet.

For a chamber without a EWC V4.1 HMI, such as a P300 chamber, the same update method can be performed using a monitor connected directly to the EWC V4.1 HDMI or video port.

The following procedure explains how to perform a manual firmware update on a GL or T-Series chamber through the EWC V4.1 HMI.

**_Procedure_**: 

1. Obtain the firmware update package from ESPEC and copy it to a USB storage device.

2. Place the chamber in Standby mode.

3. Insert the USB storage device into the external USB port shown in the following figure.

    ![External ports](https://espec.com/ewcimg/gl/figures/1703896270-S5_4_1N-external-ports-001a.PNG)

4. Select **Setup**, and then select **ROM/Firmware Information**.

    ![Apply firmware update](https://espec.com/ewcimg/gl/figures/2491955005-S5_6_3-ROM-info-p3-002ab.PNG)

5. Open the Manual Update page and select **Browse**.

6. Select the firmware update package on the USB storage device, and then select **Accept**.

7. Wait while the EWC V4.1 uploads and installs the update package. This process may take several minutes.

8. When the update is complete, select REBOOT to restart the EWC V4.1.

9. After the system restarts, open the Installed Version page and verify that the new firmware version is displayed.

### 6.6.4 Manual Update via Local Network

Manual firmware update via a local network is another alternative option. Instead of updating the firmware on the HMI, the process is done remotely from a PC on the network.

**_Procedure_**:

1. Obtain Firmware Update Package from ESPEC and put it on the PC (or USB).

2. Launch a Web browser on the PC. Access the GL Controller System via its hostname or its IP address. Refer to Chapter 8 for details on the URL format. 

3. Set the chamber in standby mode. 

4. Access the **ROM/Firmware Information** page.

    ![Drag and drop the update package](https://espec.com/ewcimg/gl/figures/2349967590-S5_6_4-ROM-info-p3-003a.PNG)

5. Click **Browse** (see arrow). Navigate to the folder that holds the firmware update package. Drag-and-drop the package in the white box (indicated by the arrow), or click the white box and browse through a folder for the package on the local computer.

    ![Manual update configuration](https://espec.com/ewcimg/gl/figures/3439596792-offline-local-network-firmware-update-001a.PNG)

6. Once an update package has been loaded, the system begins to install the new firmware, as shown in the following figure. 

    ![System moves to perform firmware update](https://espec.com/ewcimg/gl/figures/560545122-firmware-update-manual-003.PNG)

7. Click **REBOOT**, as indicated in the figure, to restart the system.

    ![Firmware update is complete](https://espec.com/ewcimg/gl/figures/1919695065-firmware-update-manual-004.PNG)    

### 6.6.5 Rollback Firmware 

The EWC V4.1 can rollback its firmware to the previous stable state via the **Rollback** button (depicted in the figure). Rollback can be performed at any time. 

![Rollback a firmware update](https://espec.com/ewcimg/gl/figures/4148802009-S5_6_5-rollback-001a.PNG)

## 6.7 Set Defrost

Frost may form on the cooler when the chamber operates at temperatures below 40 &deg;C. Manually defrost the chamber when any of the following conditions occurs:

* The chamber temperature cannot be controlled or rises slowly.
* Airflow from the chamber is weak when the door is open.
* Frost or ice forms on the walls of the test area.

![Operate Defrost mode](https://espec.com/ewcimg/gl/figures/3827918121-S8_4_3-defrost-0001b.PNG)

The EWC V4.1 does not provide automatic defrost operation; therefore, the Set Defrost option is grayed out, as shown in the preceding figure. Defrost must be performed manually.

The following procedure provides general instructions for manually defrosting a GL chamber. Refer to the applicable chamber manual for model-specific defrost instructions.

**_Procedure_**:

1. Verify that the main power breaker is in the ON position.

   * If the GL Controller System is on and the touchscreen is in sleep mode, tap the touchscreen to wake it, and then proceed to Step 2.

   * If the system is off, set the main power breaker to the ON position. Within approximately one minute, the touchscreen turns on and the system automatically logs in using the localhost account.

   ![Operating Panel at Startup](https://espec.com/ewcimg/gl/figures/3959919147-S8_3_8-step1-001.PNG)

2. Select the Menu button (1) in the Status Bar. Verify that the floating keyboard is enabled. A diagonal bar over the Keyboard button indicates that it is disabled. If necessary, select the Keyboard button (2) to enable it. Select Configuration (3), and then select Operation Process (4).

    ![Accessing Operation Process configuration page](https://espec.com/ewcimg/gl/figures/3010205281-S8_3_7-step2-0001a.PNG)

3. Confirm that the following settings (see arrows) are configured such that the operation is not interrupted or an alarm generated if the chamber is run with the door cracked slightly. 

    ![Disable warning or alarm on door conditions](https://espec.com/ewcimg/gl/figures/3269330728-S8_3_7_step2-002a.PNG)

4. Select one Constant mode (say, Constant 1); make notes of its original settings. Set target temperature to a minimum 70 degrees and set humidity and refrigeration control OFF. (It is unnecessary with temperature-only chambers.)
    ![Set Temp to 70, Humi/Refrig Off for Constant 1](https://espec.com/ewcimg/gl/figures/307414286-S8_4_3-Step4-TH-off-Const1a.PNG)

5. Start Constant 1 for about 60 minutes with the door closed. 

6. Start Constant 1 again for 15 minutes with the door slightly cracked.

7. Return settings to their original configuration if modification was made in Step 3 (using the recorded notes).  

**Power OFF**: If the chamber will not be used after defrosting, set the main power breaker to the OFF position.

## 6.8 Set Time Meters 

Running time meters (i.e., accumulation of operation time) of the vital hardware devices inside the chamber indicate how long each device has been in operation. The high-stage and low-stage compressor, as well as the humidity system, are part of the list. These components are operated by motors; and motors with moving parts are subject to wear. Running time meters are recorded as Total Elapsed time and Time Since Service; they provide information for recommended maintenance when each device has reached its critical service and total runtime.  

![Device total run time](https://espec.com/ewcimg/gl/figures/854185372-S5_8-time-meter-page-001a.PNG)

| No.  | Category       | Description                                    |
|---|------------------|---------------------------------------------------|
|  1   | Device Index         | Lists all vital devices in operation by index  |
|  2   | Device Name          | Lists all vital devices in operation by name   |
|  3   | Total Elapsed Time   | Lists total runtime of each device in operation|
|  4   | Total Since Service  | Lists total runtime since previous service maintenance | 
|  5   | Reset button         | Lists reset button for each listed device     |

If a component has been serviced (or replaced), its record of operation time should be reset. The following procedure outlines the steps to reset the meter on the Humidity System (item 4 in the previous figure). 

**_Procedure_**: 

1. Select **Setup** in the (left) Menu Bar (see arrow 1). Select **Set Time Meters** (arrow 2). 

    ![Steps to accessing Set Timer Meters from the Menu Bar](https://espec.com/ewcimg/gl/figures/2310940074-S5_8-step1-001bba.PNG)

2. Select the reset button of humidity system (arrow 1). Select Yes (arrow 2).  

    ![Resetting time meters of humidity system](https://espec.com/ewcimg/gl/figures/1216486535-S5_8-step2-000a.PNG)

3. The humidity system time meter has been reset.  

    ![Time meter of humidity system has bee nreset](https://espec.com/ewcimg/gl/figures/335941189-S5_8-step3-001a.PNG)


## 6.9 Set Back Trace 

For supported chamber controller systems, including GL, T-series and P300 controller systems, the EWC V4.1 automatically records back-trace data during chamber operation. These data include temperature and humidity set points and process values, together with control values and operating information from other chamber components.

When an alarm occurs, the EWC V4.1 completes and stores a back-trace record. The record can be downloaded and sent to ESPEC Diagnostic Service for analysis. The recorded conditions before and after the alarm can help identify the cause of the alarm and determine whether an equipment failure occurred. ESPEC then provides the customer with the diagnostic results.

The EWC V4.1 retains up to ten back-trace records. When a new record is created after the list is full, the oldest record is automatically deleted. Records are therefore retained using a first-in, first-out sequence. A back-trace record can also be generated without an alarm by selecting **Manual Trigger** (item 6).

![Back trace page listing back trace data for each alarm occurrence](https://espec.com/ewcimg/gl/figures/2707886627-S5_9-back-trace-data-000a.PNG)

| No. | Category | Description                     |
|---|------------------|---------------------------------------------------|
| 1   | Alarm     | Displays the alarm notification.            |
| 2   | Alarm ID  | Displays the identification number assigned to the alarm.    |
| 3   | Device    | Identifies the device or component associated with the alarm. |
| 4   | Date/Time | Displays the date and time when the alarm occurred. |
| 5   | Download Button | Downloads the selected back-trace record. |
| 6   | Manual Trigger  | Manually generates a back-trace record. |

### 6.9.1 Download Back Trace Data 

The following procedure explains how to download the back-trace data associated with overheating alarm ID 003-3000, shown in the preceding figure. The data are exported to a USB storage device connected to the GL Controller System. 

**_Procedure_**:

1. Verify that the main power breaker is in the ON position.

   * If the GL Controller System is on and the touchscreen is in sleep mode, tap the touchscreen to wake it, and then proceed to Step 2.

   * If the system is off, set the main power breaker to the ON position. Within approximately one minute, the touchscreen turns on and the system automatically logs in using the localhost account.

2. Insert a USB storage device into the external USB port at the front of the chamber. 

    ![External ports](https://espec.com/ewcimg/gl/figures/1703896270-S5_4_1N-external-ports-001a.PNG)

3. Select **Setup** from the Menu Bar (1), and then select **Set Back Trace** (2).

    ![Accessing the Back Trace page](https://espec.com/ewcimg/gl/figures/3438037417-S5_9-step1-001a.PNG)

4. Locate alarm ID 003-3000 (1), and then select its Download button (2) to export the associated back-trace data to the USB storage device.

    ![Exporting back trace data for ALM 003-3000](https://espec.com/ewcimg/gl/figures/1226316684-S5_9_1-step3-000ab.PNG)

5. Verify that the back-trace data have been saved on the USB storage device as a Microsoft Excel workbook with the .xlsx filename extension. The filename includes the date and time associated with the alarm.  


### 6.9.2 Create Back Trace Data 

The back trace data can be created manually in case a diagnostic analysis is needed. 

**_Procedure_**: 

1. Select the **Manual Trigger** button (see arrow 6). 

    ![Manually creating back trace data](https://espec.com/ewcimg/gl/figures/873379190-S5_9_2-step1-000a.PNG)

2. The GL Controller reads the most recent back trace log and generates the data which may take between 5 to 8 minutes to complete, as indicated by the notification message and the rendering arrow.  

    ![Rendering back trace data](https://espec.com/ewcimg/gl/figures/694942249-S5_9_2-step2-002a.PNG)

3. Once data generation is complete, the data file is populated at the bottom of the list. To fetch the data, select the export button (see arrow).   

    ![Back trace data from manual rendering](https://espec.com/ewcimg/gl/figures/2413965673-S5_9_2-step3-001a.PNG)

4. Data file will be exported out to the attached USB device. If this procedure is performed on a PC accessing the GL Controller System remotely on a network, the data file will be downloaded and stored in the Downloads folder on the PC. Filename of the data is associated with the current date and the key word ``manual'' with extension **.xlsx**. The data can be open and viewed on MS Excel. 

## 6.10 Data Download (Log Data Backup) 

EWC V4.1 acts as an SMB client and automatically copies logged data to a shared folder hosted by a Windows computer or Samba server. The backup can be performed every 5 minutes, once per hour, or once per day. To configure the destination, specify the network share path, authentication credentials, applicable workgroup or domain, and an SMB protocol version supported by the destination server.

![Data backup via Samba share](https://espec.com/ewcimg/gl/figures/2130403341-S6_10-data-download-001.PNG)

The fields could be described as follows:

| Setting | Description                 |
|---------|-----------------------------|
| **Enable**     | Enables or disables automatic backup of logged data.                                         |
| **Frequency**  | Specifies whether logged data are backed up every 5 minutes, once per hour, or once per day. |
| **Share Path** | Specifies the destination network share using the format `//hostname-or-IP/share-name`.      |
| **User**       | Specifies the username used to authenticate with the destination server.                     |
| **Password**   | Specifies the password used to authenticate with the destination server.                     |
| **Domain**     | Specifies the workgroup or domain required for server authentication.                        |
| **Version**    | Specifies the SMB protocol version used to communicate with the destination server.          |

Before performing the following procedure, create a shared folder on the destination computer or server. The specified user account must have permission to write data to the shared folder.

The following procedure explains how to configure automatic backup of logged data.

**_Procedure_**:

1. Log in using the admin account.

2. Select **Setup** from the Menu Bar.

3. Select **Data Download (Log Data Backup)**.

4. Select the **Enable** check box to enable automatic backup. 
   **_Note:_** When the Enable check box is cleared, the remaining configuration fields are grayed out and unavailable.

    ![Completing the required fields for Samba data backup](https://espec.com/ewcimg/gl/figures/2919750157-S6_10-data-download-002.PNG)

5. From the Frequency drop-down menu, select one of the following backup intervals:

   * Every 5 minutes (default)
   
   * Once per Hour

   * Once per Day

6. In the Share Path field, enter the path to the shared folder using the following format:

   //hostname-or-IP/share-name

7. Enter the username and password for an account authorized to write to the shared folder. If required by the destination server, enter the applicable workgroup or domain in the Domain field.

8. From the Version drop-down menu, select an SMB protocol version supported by the destination server.

9. Select **Save** at the bottom of the Menu Bar to save the settings.
 

## 6.11 Accessory & EWC V4.1 Power Management

The Accessory page displays operating-time information and provides controls for the HMI screensaver and EWC V4.1 power management.

The Hour Meter at the top of the page displays the accumulated operating time of the chamber instrumentation in hours and minutes. The HMI Screensaver Timeout setting specifies how long the HMI can remain inactive before the screensaver starts. This setting must be configured directly from the EWC V4.1 HMI. When the Accessory page is accessed through the Web-based UI, the screensaver setting cannot be changed remotely, as shown below.

![HMI setting restriction on Web-based UI](https://espec.com/ewcimg/gwc/figures/S6_11-Accessory-WebUI-001.png)

The Controller Power area provides access to EWC V4.1 power-management controls. The following figure shows the Screensaver page displayed on the HMI. 

![Accessory page with HMI screensaver and power management options](https://espec.com/ewcimg/gl/figures/1616749110-S5_11-accessory-001ab.PNG)

| No. | Name  | Description    |
|---| ---------- | ----------------------------- |
| 1   | Hour Meter  | Displays the accumulated operating time of the chamber instrumentation in hours and minutes.   |
| 2   | HMI Screensaver Timeout | Specifies the period of HMI inactivity before the screensaver starts. This setting must be configured directly from the EWC V4.1 HMI and cannot be changed through the Web-based UI. |
| 3   | Controller Power   | Provides access to EWC V4.1 power-management controls.  |


### 6.11.1 HMI Screensaver 

The HMI Screensaver Timeout setting determines how long the EWC V4.1 HMI can remain inactive before the screensaver starts. This setting affects only the HMI display; it does not stop chamber operation or turn off the EWC V4.1.

The screensaver timeout must be configured directly from the EWC V4.1 HMI. When the Accessory page is accessed through the Web-based UI, the setting is unavailable for modification and the message Must be configured from the HMI directly is displayed.

### 6.11.2 Restart Services or Reboot EWC V4.1 

Sometimes, certain services of the EWC V4.1 related to the chamber may stop working due to a momentary disruption, such as a network was unplugged; and that service refuses to restart automatically. The **Restart Services** button can be used to manually restart those services. 

Sometimes, a certain setting may require rebooting the EWC V4.1. For example, if a firmware update is performed manually via the HMI on a GL chamber, rebooting the system is required. This action will reboot the operating system of the EWC V4.1, while the chamber and its components remain powered on. 

During a reboot process, the operating system starts all processes to reconnect communication and verify the configuration on the GL Controller and the chamber operation. Within in a minute, the HMI display comes on. The GL Controller System automatically logs the localhost user in for operation.

## 6.12 Display Customization: Home and Submonitor Pages 

The display and layout of Home and Submonitor Page 2 and Page 3 are customizable by manipulating the elements of the UI, called *widgets*, via the edit button in the secondary menu. With this feature, the user can personalize the widgets on these pages to streamline the operation and functionality, such as creating a shortcut. The entire layout of the Home and Submonitor Page 2 is customizable; only a few elements or widgets on Submonitor Page 3 are customizable. 

**Home:** The following figure depicts the Home page in edit mode. All customizable widgets are indicated by the edit button (see arrow). **_Note:_** Submonitor Page 2 and 3 are similar.

![Home page in edit mode](https://espec.com/ewcimg/gl/figures/251006935-S6_12-home-003a.PNG)

| No. | Name | Description |
|---|------------------|---------------------------------------------------|
| 1   | Add/Create | Create a new widget; a new widget is placed at the bottom of the current page. |
| 2   | Save | Apply the changes to the current page | 
| 3   | Back | Cancel; select this **Back** button, followed by Yes, to cancel the current settings and return to default setting.| 

A widget selection window appears when any widget button is activated (see arrows), as depicted in the following figure.

![S6_12-home-003bba.PNG](https://espec.com/ewcimg/gl/figures/2901153180-S6_12-home-003bba.PNG)

### 6.12.1 Widget Page and Selection Options

Four separate menus (**Links**, **Monitor**, **Start/Stop** and **Color**) of the widget page provide different options to customize the functionality of Home, Submonitor Page 2 and Page 3.   

![Widget selection and its menus](https://espec.com/ewcimg/gl/figures/3176247319-S6_12-widget-selection-page-001a.PNG)

| No. | Name | Description | 
|---|------------------|---------------------------------------------------|
| 1   | Links | This menu provides four different categories to select and link a widget for the shortcut: *General Links*, *Monitor Links*, *Setup Links* and *Configuration Links*.  |
| 2   | Monitor | Displays and provides widget selection options related to the **Monitor** menu, including *Chamber Status Items*, *Temperature*, *Humidity*, *Time Signals* and *General Items*. | 
| 3   | Start/Stop | Displays and provides widget selection options related to the **Operation Mode** menu, namely *Constant Run* and *Program Run*.  | 
| 4   | Color Options | Displays a list of color options for personalization and customization. |
| 5   | Active Widget  | Displays the active widget of the menu buttons (*Operation Mode*, *Monitor*, *Set Mode*, *Setup*)--the widget on which the edit button was activated; this widget will be replaced with the selected one. |
| 6   | Delete  | Delete button; this button deletes the current widget. |
| 7   | Close   | This button closes the current page (the widget page). |

**General Links:** The general links page consists of widget selection options from four different categories as depicted in the figure. 

![General Link page](https://espec.com/ewcimg/gl/figures/1849484488-S6_12_1-links-001.PNG)

**Monitor Links:** The monitor links page consists of four separate display categories for monitoring options, as depicted in the figure.  

![Monitor Link page](https://espec.com/ewcimg/gl/figures/313774186-S6_12_1-monitor-001.PNG)

**Operation Links:** The operation links page consists of two separate categories related to *Constant Run* and *Program Run* options. 

![Operation Link page](https://espec.com/ewcimg/gl/figures/1969713226-S6_12_1-startstop-001.PNG)

**Color Options:** The color option page consists of a list of different color selection used for decoration or personalization, as depicted in the figure. 

![Color selection options](https://espec.com/ewcimg/gl/figures/2953613789-S6_12_1-colors-001.PNG)

### 6.12.2 General Widget Editing Procedure

The following procedure outlines the general steps to edit the links on the Home page. The procedure can be applied to Submonitor Page 2 or Page 3. 

**_Procedure_**:

1. Decide on what shortcut or widget to edit (e.g., menu or operation button, or display panel).

2. Access the Home menu. 

3. Select the edit button in the secondary menu (see arrow).

    ![Set the Home page in edit mode](https://espec.com/ewcimg/gl/figures/1006079423-S6_12_2-step3-001a.PNG)

4. Select the edit button of the desired widget to be edited (see arrow). Example: Edit the *Start Prog. 1* widget.   

    ![Select a widget or link for editing](https://espec.com/ewcimg/gl/figures/4269976903-S6_12_2-step4-001a.PNG)

5. Select a new widget to replace the current one. Example: Select *Set Sampling* (see arrow). **_Note:_** Program 2 or 3, etc., may be selected. This example illustrates that any widget can be used as a replacement. To remove the selected (current) widget, select **Delete**; to close the widget selection window, select **Close**. 

    ![Select a new widget or delete the current one](https://espec.com/ewcimg/gl/figures/4259717268-S6_12_2-step5-001aa.PNG)

6. Select the check button, followed by Yes (in dialog box), to save the setting. Or, select the back button followed by Yes to cancel the editing task.

    ![Save new settings or cancel entire operration](https://espec.com/ewcimg/gl/figures/4111005989-S6_12_2-step6-001a.PNG)

### 6.12.3 General Widget Creating Procedure

The following procedure outlines the general steps to create a new link on the Home page. The procedure can be applied to Submonitor Page 2 or Page 3. 

**_Procedure_**:

1. Decide on what shortcut or widget to create (e.g., menu or operation button, or display panel).

2. Access the Home menu.

3. Select the edit button in the secondary menu (see arrow).

    ![Set the Home page in edit mode](https://espec.com/ewcimg/gl/figures/1006079423-S6_12_2-step3-001a.PNG)

4. Select the plus (+) button to create a new widget (see arrow). 

    ![Creating a new widget](https://espec.com/ewcimg/gl/figures/1671121483-S6_12_3-step4-001a.PNG)

5. The new widget is placed at the bottom of the display area (scroll down if necessary to access it).

6. Select (or Click) and drag the widget to a desired location. 

    ![Positioning the widget in the layout](https://espec.com/ewcimg/gl/figures/2751405702-S6_12_3-step6-001a.PNG)

7. Select the edit button of the widget to create a new link (see arrow). 

    ![Editing the new widget](https://espec.com/ewcimg/gl/figures/2095987255-S6_12_3-step7-001a.PNG)

8. Repeat steps 4 through 6 in Section 6.12.2. 


# 7 Configuration Menu 

The Configuration menu is part of the Setup menu described in Chapter 6. It provides administrative settings for configuring the EWC V4.1 and the connected chamber controller. Because changes to these settings can affect chamber communication, control, and operation, access should be limited to authorized users. Access privileges can be assigned through Users (Register User Password). Refer to Section 7.4 for details.

The Configuration menu contains the following options:

* Set Communication
* Operation Process
* Control Attainment Range
* Time Signal Names
* Display Setup
* Set Language
* Set Sound
* Macros
* Set Date/Time
* Users (Register User Password)
* Sensor Offset
* Set Chamber Details
* Set Option
* Email
* Service

The available options may vary depending on the connected chamber controller, chamber configuration, and user privileges.

## 7.1 Set Communication 

The **Set Communication** page contains two distinct areas:

- **Communication Type**, which configures direct communication with the GL Controller in a GL Controller System.
- **LAN/Network Status**, which displays network information for the EWC V4.1.

**Communication Type:**

The Communication Type area with four available communication options applies only to a GL Controller System. Because the GL Controller is software-based and runs on the EWC V4.1, it uses the EWC V4.1 hardware interfaces to communicate directly with external devices. TCP/IP is provided by default. Serial communication through RS-232 or RS-485 is also available when the required serial hardware is installed.

This area does not configure communication interfaces provided directly by a separate chamber controller. For example, the serial communication interfaces of a P300 controller are provided by the serial ports on the P300. Similarly, serial communication with a Watlow F4T is provided through the communication module installed in the F4T. These controller-provided interfaces are configured separately and are not controlled by the Communication Type selections on this page.

The Communication Type area also displays GPIB; however, GPIB is not currently supported by the EWC V4.1.

**LAN/Network Status:**

The LAN/Network Status area applies to all supported chamber controllers. It displays network identification and configuration information for the EWC V4.1, including:

* IP address
* Subnet mask
* MAC address
* Hostname
* Default gateway
* DNS server addresses
* User Network (eth0) information
* Internal Network (eth1) information, when configured

The use of the EWC V4.1 Ethernet ports depends on the connected chamber controller and system configuration.

| Controller | Communication Interface | Internal Network (**eth1**) |
|------|----------|-------------------------|
| **GL** | Internal software interface | Not used |
| **T-Series** | Ethernet TCP/IP | Used  |
| **P300** | RS-422 (default); RS-232 | Not used |
| **Watlow F4T (TCP/IP)** | Modbus TCP/IP | Used  |
| **Watlow F4T (Serial)** | Modbus RTU over RS-232 | Not used |
| **Watlow F4 (Serial)** | Modbus RTU over RS-232 | Not used |
| **SCP220** | RS-232 | Not used |
| **ES102** | RS-232 | Not used |

An Ethernet interface that is not configured may display its MAC address without displaying an IP address or subnet mask.

The following three figures show the **Set Communication** pages for the GL Controller System, SCP220 Controller System, and T-Series Controller System, respectively.

![Set Communication page for the GL Controller System](https://espec.com/ewcimg/gwc/figures/S7_1-GL-set-communication-page-001.png)

![Set Communication page for the SCP220 Controller System](https://espec.com/ewcimg/gwc/figures/S7_1-scp220-set-communication-page-001.png)

![Set Communication page for the T-Series Controller System](https://espec.com/ewcimg/gwc/figures/S7_1-T-series-set-communication-page-001.png)

The **Set Communication** pages for the SCP220 and T-Series Controller Systems have similar layouts. However, the SCP220 Controller System uses only **eth0** for EWC V4.1 network communication, whereas the T-Series Controller System uses **eth0** for the user network and **eth1** for the internal Ethernet connection between the EWC V4.1 and the T-Series controller.

The **Set Communication** page for the GL Controller System includes the **Communication Type** selections and an additional button (**LAN Communication Test**) on the right side of the page, as shown in the following figure. This button provides access to an interface for sending native commands directly to the GL Controller for testing (discussed in Section 7.1.5). Because the GL page contains all the major components of the **Set Communication** page, it is used in the following figure to identify and describe those components.

![Components of the GL Set Communication page](https://espec.com/ewcimg/gwc/figures/S7_1-GL-set-communication-page-001a.png)

| No.    |Name               | Description             |
|---|--------------|---------------------------------------------------|
| 1 | Path Indicator | Displays the current navigation path to the **Set Communication** page within the EWC V4.1 UI. |
| 2 | Communication Type | Provides the communication selections for direct communication with the GL Controller: **RS-485**, **RS-232**, **GPIB**, and **LAN**. Selecting a supported interface makes the applicable configuration button available. Refer to Sections 7.1.1 through 7.1.4 for details. **GPIB** is displayed but is not currently supported. |
| 3 | LAN Communication Test | Opens an interface for sending native text commands directly to the GL Controller and viewing the responses. Refer to Section 7.1.5. |
| 4 | Network Status | Displays the EWC V4.1 network interfaces and their current configuration information, including the IP address, subnet mask, MAC address, hostname, default gateway, and DNS server addresses. |

Sections 7.1.1 through 7.1.4 describe the communication interfaces and their configuration settings. Section 7.1.5 describes how to use LAN Communication Test to send native text commands directly to the GL Controller.

### 7.1.1 RS-485 Interface

RS-485 (Recommended Standard 485) is a serial interface standard developed for multipoint communication. It allows multiple chambers or other devices to communicate over the same serial communication line.

The following figure shows the RS-485 configuration page. To communicate through the RS-485 interface, configure the client device with communication parameters that match those specified on this page. The available parameters are described in the accompanying table.

***Note:*** The GL standard communication protocol is used for RS-485 communication. Therefore, the **Protocol** and **Echo Back** settings are fixed and cannot be changed.

![RS-485 configuration settings](https://espec.com/ewcimg/gl/figures/3989606209-S6_1-RS485-cfg-002a.PNG)

| No. | Name | Description |
|---|------------|---------------------------------------------------|
| 1 | Address | Specifies the chamber address from 1 through 16. Each chamber connected to the same multipoint communication line must have a unique address. |
| 2 | Delimiter | Specifies the character or character sequence that terminates each command: **CR**, **LF**, or **CR+LF**. The default setting is **CR+LF**. |
| 3 | Baud Rate | Specifies the communication speed: **4800**, **9600**, or **19200** baud. The default setting is **9600** baud. |
| 4 | Parity | Specifies the parity setting: **None**, **Odd**, or **Even**. The default setting is **None**. |
| 5 | Data Bits | Specifies a data length of **7** or **8** bits. The default setting is **8** bits. |
| 6 | Stop Bits | Specifies **1** or **2** stop bits. The default setting is **1** stop bit. |

### 7.1.2 RS-232C Interface

RS-232C is a standard for point-to-point serial communication between devices.

The Set RS-232C Interface page provides settings similar to those of the RS-485 interface, except that RS-232C does not require a chamber address. The available settings include the communication mode, delimiter, baud rate, parity, data bits, and stop bits.

To communicate through the RS-232C interface, configure the client device with communication parameters that match those specified on this page, as shown in the following figure.

![RS-232C configuration settings](https://espec.com/ewcimg/gwc/figures/S7_1_2-GL-RS232C-setting-001.png)

### 7.1.3 GPIB Interface 

The General Purpose Interface Bus or GPIB is a standard parallel interface used for attaching sensors and programmable instruments to a computer. It is officially known as IEEE-488 (Standard No. 488 of the Institute of Electrical and Electronic Engineers [USA]) which was based on the HP-IB (Hewlett-Packard Interface Bus) standard of Hewlett-Packard Company, often referred to as GI-IB (IEEE-488/HP-IB). 

This communication option is currently unsupported on the GL Controller System. 

### 7.1.4 Set LAN (Network Setup)

The Set LAN (Network Setup) page contains settings for the EWC V4.1 network connection, native text-command communication with the GL Controller, and authentication for the legacy RESTful API.

The Network Configuration settings determine how the EWC V4.1 connects to the User Network (eth0). When the EWC V4.1 is connected to the network, the EWC V4.1 UI can be accessed remotely through a Web browser using the EWC V4.1 hostname or IP address.

By default, the EWC V4.1 uses DHCP to obtain its network configuration from a DHCP server. If the EWC V4.1 cannot obtain a DHCP lease, it uses the configured fallback IP address, subnet mask, and gateway. Alternatively, DHCP can be disabled, in which case these values are used as the static network configuration. The following figure shows the fallback network settings displayed when DHCP is enabled.

![Fallback network settings used when a DHCP lease cannot be obtained](https://espec.com/ewcimg/gwc/figures/S7_1_4-GWC-DHCP-fallIP-001.png)

The Communication Setup settings configure access to the native text-command interface of the GL Controller. These settings specify the communication mode, command delimiter, and TCP port. TCP port 57732 is used for direct TCP/IP command communication with the GL Controller. TCP port 10001 is used when the EWC V4.1 provides network access to the GL serial communication interface.

The available Communication Mode settings are Disabled, Monitor Only, and Monitor and Control. Disabled blocks native command communication. Monitor Only permits commands that retrieve chamber information but prevents commands that change chamber settings or operation. Monitor and Control permits both monitoring and control commands.

The **Legacy RESTful API** setting specifies the authentication mode for the legacy RESTful API used with ESPEC North America Web Controller versions 2.1 through 2.5.

***Note:*** For instructions on editing the EWC V4.1 network configuration, refer to Chapter 8.

![Set LAN (Network Setup) page of GL Controller System using static network](https://espec.com/ewcimg/gl/figures/3124032764-S7_1_4N-LAN-network-001a.PNG)

| No. | Name | Description |
|---|-----------|----------------------------------------|
| 1 | Hostname | Displays the EWC V4.1 hostname. The hostname can be used to access the EWC V4.1 UI through a Web browser. |
| 2 | DHCP | Enables or disables DHCP. When DHCP is enabled, the network settings are assigned by a DHCP server. When DHCP is disabled, a static network configuration can be entered. Refer to Chapter 8 for details. |
| 3 | IP Address | Displays or specifies the IP address assigned to the EWC V4.1 User Network interface. |
| 4 | Subnet Mask | Displays or specifies the subnet mask for the User Network. |
| 5 | Gateway | Displays or specifies the default gateway used to communicate with devices outside the local subnet. |
| 6 | DNS1 | Displays or specifies the primary DNS server address. |
| 7 | DNS2 | Displays or specifies the secondary DNS server address. |
| 8 | Communication Mode | Specifies the operating mode for TCP/IP communication with the native command interface of the GL Controller. |
| 9 | Delimiter | Specifies the character or character sequence used to terminate each native text command. |
| 10 | TCP Port | Specifies the TCP port used for native-command communication with the GL Controller. |
| 11 | Authentication Mode | Specifies the authentication mode for the legacy RESTful API used with ESPEC North America Web Controller versions 2.1 through 2.5. |

### 7.1.5 LAN Communication Test: HMI or Web-based UI

The LAN Communication Test page provides an interface for sending native text commands directly to the GL Controller and viewing the returned responses. The page can be accessed locally through the EWC V4.1 HMI or remotely through the Web-based UI.

Commands sent from this page use the native command interface configured on the Set LAN (Network Setup) page. The applicable command syntax and delimiter must be used.

![Command prompt and response buffer of LAN Communication Test page](https://espec.com/ewcimg/gl/figures/3641070169-S6_1_5-cmd-prompt-001a.PNG)

| No.  | Name  | Description  | 
|---|------------------|---------------------------------------------------|
| 1   | Command Prompt | Provides an entry field for native text commands. Each command must use the correct syntax and delimiter. Previously entered commands can be recalled with the up-arrow key, edited, and submitted again. |
| 2   | Response Data  | Displays responses returned by the GL Controller. A previously submitted command can be selected to submit it again.                                                                                      |


The following procedure outlines the steps to open the command prompt to issues raw text commands to the GL Controller, locally or remotely from within the GL Controller UI.   

**_Procedure_**: LAN Communication Test on HMI or Web Display 

1. Select **Setup** (in the Menu Bar or main Home page); select Configuration; select Set Communication; select LAN Communication Test (see arrow).  

    ![Command prompt and response buffer](https://espec.com/ewcimg/gl/figures/911988068-S6_1_5-cmd-hmi-001a.PNG)

2. In the command prompt (see arrow), enter: **date?** and select Enter; enter: **rom?** and select Enter; enter: **temp?** and select Enter. Results are shown as follows. 

    ![Command data and response data](https://espec.com/ewcimg/gl/figures/609353641-S6_1_5-step2-001a.PNG)

3. To exit the LAN Communication Test page, access any menu outside of this page. 


### 7.1.6 LAN Communication Test: PuTTY 

The most practical approach is via a terminal emulator, such  as Termite or PuTTY,  where raw text commands can be issued directly to the GL Controller.  Refer to GL Controller Communications Manual for details on GL Controller native text commands and its instruction set.  

Examples of GL Controller text commands issued on the LAN Communication Test page and via PuTTY terminal emulator are provided as follows.

**_Procedure_**:  Remote control via PuTTY 


1. Download the executable or installable package for the desired platform from the PuTTY official website: https://www.putty.org. 

2. Look up the IP address of the GL Controller on the Set Communication page, indicated by the IPv4 Address field, under the **eth0** column (see arrow).  

    ![How to locate IP address of GL Controller System](https://espec.com/ewcimg/gl/figures/3188314483-S6_1_5-network-status-001a.PNG)

3. Launch PuTTY on your PC and follow the procedure  in the diagram to connect to the GL Controller.
    - Enter IP address found in (2). Example: 10.30.200.247
    - Enter port number 10001 in the "Port" field (in place of default 22)
    - Select **Raw** for connection type 
    - Click Open to start the communication session

    ![Network configuration on PuTTY](https://espec.com/ewcimg/gl/figures/2258019861-S6_1_5-putty-comm-001.PNG) 
 
4. Enter "date?" and select Enter; enter "rom?" and select Enter; enter "temp?" and select Enter. Results are shown below.

    ![PuTTY input commands and output responses](https://espec.com/ewcimg/gl/figures/1264660407-S6_1_5-putty-cmds-001.PNG) 
 
5. To end communication, click X and confirm the exit. 

## 7.2 Set Date/Time 

Accurate date and time settings are required to ensure that data logs, alarms, operations, and other recorded events receive the correct timestamps.

By default, the EWC V4.1 synchronizes its date and time through Network Time Protocol (NTP) servers in the Debian NTP pool. This synchronization requires access to those servers through the Internet. If Internet access is unavailable, the system clock may gradually drift from the correct time.

If the local network provides an NTP server, its address can be entered on the Set Date/Time page. Up to four NTP servers can be configured. The EWC V4.1 attempts to use the configured servers to maintain the correct system time.

The date and time can also be set from the EWC V4.1 UI. The page displays the date, time, and time zone obtained from the device accessing the EWC V4.1 UI and provides an option to apply them to the controller. Before applying the settings, verify that the displayed time zone is correct. Applying an incorrect time zone can result in incorrect timestamps.

The HMI Time Zone must be configured directly from the EWC V4.1 HMI. It cannot be changed remotely through the Web-based UI.
 
### 7.2.1 Set Date/Time on HMI 

On the HMI, date/time information of the GL Controller is displayed on the status bar, next to the login status icon. This information is also found on the Set Date/Time page, as depicted in the following figure.  

![Date/Time setting on HMI](https://espec.com/ewcimg/gl/figures/138463195-S6_2-datetime-hmi-002aa.PNG)

| No.    | Name          | Description   |
|---|------------------|---------------------------------------------------|
| 1      | Set Date/Time | Displays date/time setting options   |
| 2      | Time Zone | Displays selected time zone currently used by the GL Controller; apply radio button to select a desired time zone from the list. | 
| 3      | NTP Setup | Lists current NTP server |
| 4      | Add       | Additional NTP can be added via this button | 

The following procedure outlines the steps to adjust date/time and local time zone. 


**_Procedure_**:  Date/Time and local time zone adjustment on HMI

1. To adjust the date, select the calendar icon (see item 1) and select a new date.  
2. To adjust the time, select the clock icon (see item 1) and select a new time. 
3. To adjust local time zone, select the radio button (see item 2) and select a desired time zone on the list. 
4. select the Save button in the secondary menu to apply the new setting. 


### 7.2.2 Set Date/Time on Web-based UI 

On a WEb-based UI, this information can be found on the Set Date/Time page itself, as depicted in the figure. 

![Date/Time setting on Web display](https://espec.com/ewcimg/gl/figures/4068765571-S6_2-datetime-web-002a.PNG)

| No.    | Name | Description |
|---|------------------|---------------------------------------------------|
| 1      | Set Date/Time | Displays date/time setting options: Automatic or Manual.  |
| 2      | NTP Setup | Displays list of current NTP servers with priority queue from top to bottom; each can be removed via its trash bin icon. |
| 3      | Add | Additional NTP server can be added via this button; it is added to the bottom of the list, acting as the last queue on the list. | 

The following procedure outlines the steps to adjust date and time manually. 

![Manually adjusting date/time](https://espec.com/ewcimg/gl/figures/2307331095-S6_2_2-manual-datetime-setting-001bb.PNG)

**_Procedure_**: Manual Date/Time Setting 

**_Note:_** The calendar and clock inputs are Web browser dependent. Each Web browser provides calendar and clock drop-down pickers differently. For example, Firefox does not support the clock picker. The screenshot in the above figure was based on Google Chrome.  

1. Click the **Manual** button (see arrow 1) to turn on calendar and clock options. 
2. Enter new month/date/year values in the field (see arrow 2) or click the calendar icon (see arrow 3) to adjust the month (year) and date using the drop-down calendar.  
3. Enter new hour:min:sec values in the time field (see arrow 4) or click the clock icon (see arrow 5) to adjust the time using the drop-down clock values.   
4. Apply the setting using the Save button in the secondary buttons.  


### 7.2.3 NTP Server Setup: Local Time Server

If the EWC V4.1 does not have access to the Internet, its clock will drift and eventually be out of sync with the real clock. In order to apply autonomous date/time and synchronization, the EWC V4.1 must have access to a local time server. This local time server can be added to the top of the NTP list to take priority.      

![NTP setting and adjustment](https://espec.com/ewcimg/gl/figures/3188116534-S6_2_3-ntp-001a.PNG)

| No.    | Name          | Description |
|---|------------------|---------------------------------------------------|
| 1      | NTP | Displays NTP hostname or IP address   |
| 2      | Delete | Use the trash bin icon to remove NTP from the list |
| 3      | Add | Add additional NTP to the bottom of the list |
| 4      | Save | Apply and store the current setting with the save button |  

The following procedure outlines the steps how to use a local time server. 

**_Procedure_**: 

1. Edit the top NTP entry with your local timer server using either its IP address or its hostname. 
2. Remove the rest of the Debian NTP server using the trash bin. This procedure ensures that the system will not attempt to access Debian NTP server to apply date/time synchronization. 
3. Save the setting via the Save button.

### 7.2.4 Restore Debian NTP Server

To restore the NTP server using Debian date/time protocol, apply the following steps. To ensure successful date/time synchronization, four different Debian NTP servers are used, numbered from 0 to 3. For instance, if the first NTP server does not respond, the second one will be used, and the process continues to the last one on the list. 

| NTP Server # | NTP Hostname or IP Address | 
|--------------|-------------------------------|
| 1            | 0.debian.pool.ntp.org |
| 2            | 1.debian.pool.ntp.org |
| 3            | 2.debian.pool.ntp.org |
| 4            | 3.debian.pool.ntp.org | 

## 7.3 Operation Process 

The **Operation Process** page provides options to manage and control the chamber operation when it is interrupted abruptly. In default setting, the chamber will stop any test after resuming from a power outage (that occurred during testing); test operation continues uninterrupted when door is open; door open warning is set to Off.  These three default settings are depicted in the following configure. However, all of them are customizable. 

![Operation Process options](https://espec.com/ewcimg/gl/figures/834206548-S6_3-op-process-001a.PNG)

| No. | Name                | Description  | 
|---|------------------|---------------------------------------------------|
| 1    | Power Fail Recovery | Chamber operation after power failure recovery. Two options are available: (1) Continue Test, (2) Stop Test. Default setting is Stop Test. | 
| 2    | Door Open Action | Displays available options with Continue, Pause and Stop Test. The Pause and Stop Test options can be adjusted with delay time in x minutes. | 
| 3    | Door Open Warning | Displays available options with On and Off. The On option can be adjusted with delay time in x minutes. | 
| 4   | Save | Use the **Save** button to apply and store new settings on alarm or warning beeper. | 
| 5   | Back | Use the Back button to exit the current page.   |
  
The following procedure outlines the steps to set the chamber to stop test after x minutes when the door is open.

**_Procedure_**: 

1. Select the **Stop Test** button
2. Enter x minutes in the minute field. Refer to Sections 2.4.4 and 2.4.5 on how to turn on the keyboard/keypad when operating on the HMI.   
3. Select the **Save** icon/button to save the setting.
4. Select the **Back** icon/button to exit. 


## 7.4 Users (Register User Password) 

The Users (Register User Password(s)) page is used to create and manage user accounts and assign access levels to EWC V4.1 functions. Separate accounts can be created for operators who require different levels of access to chamber monitoring, operation, and configuration.

The page includes the following predefined entries:

* admin is the administrator account.
* localhost is the account used for local operation through the EWC V4.1 HMI or a monitor connected directly to the EWC V4.1.
* Guest (No user logged in) defines the access available when no user is logged in.

The localhost account is available only through the EWC V4.1 HMI or a directly connected monitor. To access the EWC V4.1 remotely through the Web-based UI, an operator must log in with a registered user account. The functions available to the operator depend on the access levels assigned to that account. 

![Users settings page](https://espec.com/ewcimg/gl/figures/795481158-S6_4-user-accnt-001a.PNG)

Each entry can be assigned one of the following access levels for each EWC V4.1 function:

* NA (No Access) prevents access to the function.
* RO (Read Only) permits the function or its information to be viewed but prevents operational or configuration changes.
* RW (Read/Write) permits the function to be viewed and operated or modified.

![The nomenclature of the User Settings submenu](https://espec.com/ewcimg/gl/figures/1045510844-S6_4-user-accnt-002a.PNG)

| No. | Name | Description | 
|---|------------------|---------------------------------------------------|
| 1   | Account Properties   | Provides fields for entering the **User Name**, **Password**, and **Repeat Password**.   |
| 2   | Access Properties   | Assigns **NA**, **RO**, or **RW** access to **Home Monitor**, **Start Stop**, **Features**, **Set-Mode Constant**, **Set-Mode Program**, and **Setup**. |
| 3   | admin   | Identifies the administrator account. The default user name and password are both **admin**. By default, this account has access to all EWC V4.1 functions.  |
| 4   | localhost    | Identifies the account used for local operation through the EWC V4.1 HMI or a monitor connected directly to the EWC V4.1.                                         |
| 5   | Add   | Adds a user account.    |
| 6   | Delete    | Marks the associated user account for deletion. Select **Save** to complete the deletion.    |

**_Note:_**  **Guest (No user logged in)** (not identified in the table) specifies the access levels applied when no user is logged in. In general, this user has no access privilege to operate the EWC V4.1. 

**_Note:_** Refer to Section 2.6.2 for details on the localhost and how to log in or out of the account. 

### 7.4.1 Add User Account

The following procedure outlines the steps to create a user account (called technician) and set certain access privileges to the menu properties. The user can access all operation menus except **Setup**.  

![Creating or Adding a new user account](https://espec.com/ewcimg/gl/figures/260381379-S6_4_1-add-user-002a.PNG)

**_Procedure_**:

1. **Add**: Click the **add** button (callout 1). Refer to the callout in the above figure.  
2. **Username**: Enter username under the **Username** column.    
3. **Password**: Enter the password for this user in the **Password** fields (twice).
4. **Access Privileges**: Click and select access privilege (No Access, Read Only, Read Write) for each menu. Repeat the process for the rest of the menus. 
5. **Save**: Click the **Save** button at the upper-right corner to save the settings. 

This new account will be available for use immediately after the **Save** button is applied. 

### 7.4.2 Delete or Remove User Account 

The following procedure outlines the steps to remove a user account from the GL Controller System. 

**_Procedure_**: 

1. Ensure that the user has logged out. 
2. Locate the user account to be deleted.
3. Click the trash bin next to the account to be deleted.
4. **Save**: Click the **Save** button at the upper-right corner to save the settings.


## 7.5 Control Attainment Range 

Conditions of the attainment range and the attainment time can be used to determine whether the chamber has reached the exposure temperature (i.e., set points). The status where the process value falls within the attainment range of the set point for a certain period of time or longer is considered as a set point attainment; that the control is being attained.

![Attainment range settings](https://espec.com/ewcimg/gl/figures/2858873299-S6_5-attainment-range-001.PNG)

The processing of controlling attainment range is active in the following conditions. 

- Soak control of a program step
- Temperature attainment output (optional) 
- Humidity attainment output (optional)

The attainment range must be smaller than the upper and lower deviations, as depicted in the following graph. 

![Temp/Humi attainment range setup](https://espec.com/ewcimg/german/figures/S7_5-attaintment-setpoint-de001.png)

**_Procedure_**: 

1. Set the attainment range (temperature, humidity). Input range: Temperature: 0.1 &deg;C to 100.0 &deg;C; humidity: 1 %RH to 100 %RH
2. Set the attainment time. Set the attainment time for each of temperature and humidity. Input range: 0 to 9999 seconds.
3. Set the attainment range and attainment time of the product temperature (only when option is installed). Input range: 0.1 &deg;C to 100.0 &deg;C; 0 to 9999 seconds.   

## 7.6 Sensor Offset (calibration) 

Set the correction values of the install temperature input sensor.
By setting the correction values for the sensors input value, you can compensate for changes over time and adjust the differences between the chamber and other measuring instruments. Therefore, the goal of sensor calibration is to match the values with those of a calibrated device (the reference device) at all times, not to correct for control errors. Also, these correction values are enabled for all measured values such as the monitor screen and the trend graph.  

Perform correction for the input value of the temperature (dry-bulb) sensor, humidity (web-bulb) sensor, specimen temperature control sensor (optional) for measuring the temperature and humidity in the test area. 

The purpose of this offset adjustment is to adjust the process values for the already calibrated instruments and not to correct control system errors.  In addition, the correction is reflected in all process values, such as the monitor screen, trend graph, and monitor output (optional output terminal for temperature recorder).

**_Procedure_**: 

1. Set the correction value of the offset adjustment. 
2. Set the correction value to be added to or subtracted from the sensor in the range of +/- 5 &deg;C. 
3. After entering the value, the value corrected to the sensor input value is displayed at the Process Value.

**_Procedure_**:

1. select Set/Calibrate sensor on the Configuration screen. 
2. Enter the correction values. select an entered value to display a numeric keypad, and then enter the correction value. After you entered the value, the corrected sensor input value will be displayed under the 

| **Reference** | 
|---------------|
| If precise calibration is required, contact ESPEC. |


## 7.7 Time Signal Names

The names of time signals may be defined by the user. As depicted in the following figure, both the full and short name can defined, along with the On/Off labels. 

**_Note:_** The number of available time signals depend on the options and/or specifications of the chamber. 

![Names and labels of time signals](https://espec.com/ewcimg/gl/figures/3557207195-S6_7-TS-005a.PNG)

| No. | Name | Description | 
|---|------------------|---------------------------------------------------|
| 1   | Full | Displays full name of time signal. |
| 2   | Short | Displays short name of time signal | 
| 3   | On | Displays On label; it can be defined with descriptive name/label |
| 4   | Off | Displays Off label; it can be defined with descriptive name/label |

Once defined, time signal names and labels will appear in the display monitor, Constant and Program setup pages. 

![Effects of time signal names and labels](https://espec.com/ewcimg/gl/figures/4168980682-S6_7-TS-006-eg01-eg02a.PNG)

The following procedure outlines the steps to customize the time signal names and their On/Off properties (labels), using Time Signal 1 as an example. 

**_Procedure_**:

1. Access the **Time Signal Names** page based on the menu sequence: Setup > Configuration > Time Signal Names. If this performance is done via the HMI, refer to Section 2.4.4 and 2.4.5 on how to enable the keyboard/keypad for input.  
2. Enter "Dry Air Purge" in the field indicated by callout 1; enter "DAP" indicated by callout 2, "Start" by callout 3 and "Stop" by callout 4. 

    ![Example: Customizing Time Signal 1 with descriptive names](https://espec.com/ewcimg/gl/figures/3022334899-S6_7-step2-002a.PNG)

3. Save the setting using the **Save** icon (callout 5) and confirm the action in the pop-up dialog. 

## 7.8 Set Chamber Details 

The **Set Chamber Details** page is not available via the GL Controller software system; hence, it is grayed out. 

## 7.9 Display Setup 

**Display Setup** allows users to customize the EWC V4.1 interface, including the startup display tab, sub-tab position retention, top-bar details, and user interface theme. User Interface Zoom and HMI Screensaver Timeout must be configured directly from the HMI.

**_Note:_** Customization options differ slightly between the HMI display and the remote Web display.  Only three options--startup display tab, user interface theme and sub-tab position memorization--are available for customization via the remote operation on the Web display (see Section 7.9.2). 

### 7.9.1 Display Setup on HMI 

Each button is labeled to identify its setting or function. Highlighted buttons indicate the currently selected options. To change a setting, select the desired button.

The User Interface Theme setting allows users to change the colors and overall appearance of the interface. Refer to Section 2.13 for the available themes. The following figure shows the Display Setup page with the Retro theme selected.

![Display options on HMI setting](https://espec.com/ewcimg/gwc/figures/ewcv4-S791-002.png)

### 7.9.2 Display Setup on Web Display  

The label associated with each button indicates its specific setting and behavior. As depicted in the following figure, the highligted buttons indicate the selected options. To customize the setting, select the desired button. 

![Display options on Web display setting](https://espec.com/ewcimg/gl/figures/1505897642-S6_3-web-001.PNG)

## 7.10 Set Option 

The **Set Option** has a few setting options on proportional band, integral and derivative.  

![GL Controller set option](https://espec.com/ewcimg/gl/figures/3355872501-S6_10-set-option-001.PNG)

## 7.11 Set Language 

The EWC V4.1 supports multiple languages. The following list outlines the different languages currently available in the EWC V4.1 user interface: *English*, *Spanish*, *Italian*, *Korean*, *Portuguese*, *Simplified Chinese*, *Traditional Chinese*, *German*, *French*, *Japanese*, *Polish*, *Vietnamese*. 

The default language is English. The list of available and supported languages on the EWC V4.1 for any Controller System is under the **Set Language** submenu, as depicted in the following figure: **Setup** -> **Configuration** -> **Set Language**. 

![List of supported language on ESPEC Web Controller System](https://espec.com/ewcimg/gl/figures/380079532-S2_12-language-selection-001.png)

Several options are available for selecting a language. The following procedures outline the steps to set and select a desired language for the GL Controller System. Language selection can be set under any user account and via HMI or remote Web access. 

### 7.11.1 Using the Set Language Button

Select a language from within the Home page.

**_Procedure 1:_**  

1. Select the **Set Language** button in the Home page (see arrow). 

     ![Accessing the Set Language page](https://espec.com/ewcimg/gl/figures/602983469-S2_12-step1-Set-Language-button-001a.png)

2. Select the desired language from the list (in the **Set Language** page). 

### 7.11.2 Set Language via the Setup Menu

Select a language via the Menu Bar.

**_Procedure 2:_**  

1. Select **Setup** in the Menu Bar.

2. Select **Configuration**

3. Select **Set Language**

4. Select the desired language from the list.


### 7.11.3 Set Language via the System Menu

Select a language via the Menu button. 

**_Procedure 3:_** 

1. Select the Menu button (see callout 1); select **Configuration** (callout 2), followed by **Set Language** (callout 3)

    ![Accessing Set Language under the system menu](https://espec.com/ewcimg/gl/figures/2719949474-S2_12-procedure3a.png)

2. Select the desired language from the list (in the **Set Language** page).

## 7.12 Set Email 

Two most important features in the **Set Email** page, among other things, are the **admin** password recovery (i.e., revert to factory setting) and automatic alert emails sent to authorized users. Both features require that the EWC V4.1 has access to the Internet. 

![Email configuration page](https://espec.com/ewcimg/gl/figures/1708017426-S6_12-set-email-001ab.PNG)

| No. | Name | Description | 
|---|------------------|---------------------------------------------------|
| 1   | Host | Displays the hostname or IP address of the email server | 
| 2   | Port | Displays the port number used by the email server|
| 3   | Send As| Displays default sender name as **chamber_controller** | 
| 4   | Authentication | Allows options to authenticate outbound email; authentication is set by default. |
| 5   | SSL/TLS | Allows options to use encryption for outbound email |
| 6   | User | Displays user for mail server authentication |
| 7   | Password | Password field for outbound email authentication | 
| 8   | Recovery email | Email address used for recovering administration password of the GL Controller System | 
| 9   | Alarm recipient | Enter email for each recipient to receive email alert from the GL controller | 
| 10  | Save | Save and apply new settings using the **Save** icon in the secondary buttons | 
| 11  | Test Email | Select the button to test sending email alert; it requires access to SMTP Office365 on the Internet | 
| 12  | Back | Returns to the previous page, thus exiting the current email page. | 

### 7.12.1 Account Recovery

Account recovery is an EWC V4.1 feature available regardless of the connected chamber controller, including GL, T-Series, P300, SCP220, and other supported controllers.

If the administrator password is forgotten or the account is compromised, EWC V4.1 provides a reset option that restores the administrator password to its factory default.

To configure this feature, enter the email address of the administrator or owner responsible for managing EWC V4.1 in the Account Recovery E-Mail field. When a password reset is requested, EWC V4.1 sends a one-time reset link to this address. Using the link resets the administrator password to its factory default; it does not retrieve or reveal the existing password. The administrator can then log in using the factory-default credentials and set a new password.

Keep the designated email account secure, as anyone with access to it could use the reset link to gain access to the administrator account.

To open the Email setup page, log in as admin (see Section 2.6.3), select the System Menu button on the Status Bar, and then select Configuration → Email. The figure below shows the Email setup page.

**_Note:_** Section 2.11 discusses account recovery in detail and provides step-by-step setup instructions.

![Enter the admin email for password recovery](https://espec.com/ewcimg/gl/figures/512749482-S6_12_1-password-recovery-002a.PNG)

**_Procedure_**: 

1. Enter the admin's email address in the **Account Recovery E-Mail** field (see callout 1, figure above). 

2. Select the **Save** icon (callout 2) to save the settings. 

### 7.12.2 Set Email Alerts 

EWC V4.1 can send email notifications to designated recipients when a chamber alarm occurs. These notifications help operators respond promptly, assess the problem, and take appropriate action, such as stopping chamber operation remotely when necessary.

Use the following procedure to configure recipients and test email delivery.

**_Procedure_**: 

1. Select **Add** in the **Alarm Recipient** field.

2. Enter the recipient's email address. 

3. To add more recipients, select **Add* again and enter each additional email address. 

    ![Setting alert email options](https://espec.com/ewcimg/gl/figures/40339246-S6_12_2-step4-email-setting-001a.PNG)
 
4. To remove a recipient, select the **X** button next to the email address.  

5. Select Save (see callout 1), then select **Yes** in the confirmation dialog. 

6. Select the Test Email icon (callout 2). EWC V4.1 sends a test message to all recipients in the list. Verify that each recipient receives the message.

**_Note:_** If EWC V4.1 cannot connect to the Office 365 mail server, the email test will fail. The settings can still be saved, but successful email delivery should be verified before relying on alarm notifications.

### 7.12.3 How to Recover Admin Account and Password

This section outlines the steps to recover the admin account and password. It should be noted that the actual process of account recovery is to reset the admin account to factory setting; and from there you can change the admin password to something more secure. For this reason, Section 12.1 (also see Section 2.11.1) should be done first and foremost to limit security breach. Once an e-mail address has been set and stored in the system, the recovery procedure will be sent to that e-mail address.    

**_Procedure:_** 

1. Follow the procedure in Section 2.11.1, Step 1 through Step 3.   
2. Enter the admin username (admin), then select the **Admin Account Recovery** button (see arrow). 

    ![Accessing the account recovery page](https://espec.com/ewcimg/gl/figures/1890319025-S2_11_2-step2-001a.png) 

3. (a) If you have set up an account recovery in Section 2.11.1 with your e-mail address, and your GL system is connected to the main network, select the **Send Recovery E-Mail** button (see callout 1). A link to reset the admin account is sent to your e-mail account; open the e-mail and select on the link to access the GL system and set the admin password. (b) If you did not set up an account recovery in Section 2.11.1, copy the contents in the **Message** box (see callout 2) and compose an e-mail based on the given instruction for **To** and **Subject**, ESPEC will respond with a link to access your GL system. (c) Or, with your smartphone, you can use the QR code (see callout 3) to send a message to ESPEC for account recovery. 
      
    ![Resetting the admin account based on the three options available to you](https://espec.com/ewcimg/gl/figures/2696323673-S2_11_2-step3-reset-admin-account-002a.png)


## 7.13 Set Sound 

The **Set Sound** page allows you to adjust the alarm volume and select from three beep sounds. The alarm volume is set to maximum by default.

![Alarm beep level](https://espec.com/ewcimg/german/figures/S7_13-alarm-volume-options-de001.png)

Use the alarm volume slider to adjust the volume. Select the speaker icon beside the slider to mute the alarm sound or restore it to maximum volume.

![Volume control and adjustment](https://espec.com/ewcimg/german/figures/S7_13-alarm-volume-setting-de001a.png)

| No. | Name | Description |
|---|------------------|---------------------------------------------------|
| 1   | On/Off button | Select the speaker icon to turn Off/On the volume.  |
| 2   | Slider Bar | Use the slider bar to adjust the volume level to a desired setting. |
| 3   | Sound Selection | Three beep sounds are available for selection. | 
| 4   | Play button | Use the Play button to preview each sound, then select the one you prefer. |
| 5   | Save | Select the **Save** button to save the setting. | 
| 6   | Back | Use the Back button to exit the current page.   |


| CAUTION |
|---------|
|**Keep the alarm sound enabled whenever possible to help ensure alarms are noticed promptly.**  <br><br> If the alarm sound is muted, alarms are indicated only by the blinking red operation lamp and the alarm screen. <br><br> **Adjust the alarm volume to suit the ambient noise level.** |

## 7.14 Service

The **Service** page is password protected. It is intended for use by authorized ESPEC North America service personnel.  

| CAUTION |
|---------|
|**Do not use attempt to change settings in the Service page.**  <br><br> Changing parameters at yours discretion may cause an accident. This function is used by our service representatives to make various adjustments. ESPEC is not liable for any accident and injury that may be caused by the change of parameters at your discretion.  |

## 7.15 Macros 

**Note:** The **Macros** page cannot be accessed or operated from the HMI, where its menu option is grayed out. To access the page and manage or manually run macros, use the EWC V4.1 Web-based UI through a Web browser, as shown in the following figure.

Macros automate frequently performed tasks using a series of scripted commands. They can be triggered automatically by chamber conditions or run manually by an authorized operator. Examples include sending email notifications when a test is completed and synchronizing operation between multiple chambers.

![Macros menu and its accessibility](https://espec.com/ewcimg/gl/figures/1027942748-S6_15-macros-web-001a.PNG)

Selecting Macros opens the Macros page within the main display area of the EWC V4.1 Web-based UI. This page retains its classic user interface, as shown in the following figure. 

![Macros operation page](https://espec.com/ewcimg/gl/figures/3442052129-S6_15-macros-ui-002.PNG) 

The following figure shows the Macros page with the default Alarm Emails script selected. The lock symbol indicates that this script is generated by EWC V4.1 and cannot be modified.

![Macros main display page](https://espec.com/ewcimg/gl/figures/3517169944-macros-main-page-001a.PNG)

The submenu of **Macros** consists of four main operation buttons for managing and manipulating the macro scripted profiles.

**_Procedure_**: 

1. **Create New**: Opens the macro editor to create a new macro script.

2. **List of Macro Actions**: Lists the macro scripts stored on the system. Select a script name to display its contents in the macro editor (item 3).

3. **Macro Scripts**: Displays the selected script in the macro editor. By default, the first script in the List of Macro Actions (item 2) is displayed.

4. **Import from local file**:  Imports a macro script from the computer used to access the Web-based UI and opens it in the macro editor. Select Save As to save the imported script to EWC V4.1. Once saved, its name appears in the List of Macro Actions (item 2).

**_Note:_** Macro actions that communicate with Internet-based services require EWC V4.1 to have Internet access.

### 7.15.1 Macro Editor and Trigger Options

A macro script can be created to contain various trigger options. The **Create New** button, when selected, launches the macro editor, within which the operator can compose the macro scripts to set different alert and trigger options. The components of the macro editor are listed as follows: 

![Macro trigger modes/options](https://espec.com/ewcimg/gl/figures/3811481287-P300-macro-editor-trigger-type-001a.PNG)

1. **Name**: A macro has a unique name to identify its action or task. 

2. **Enable**: The macro action can be enabled or disabled. When enabled, trigger will take effect based on the chamber condition specified in the macro script.

3. **Trigger**: A macro may be triggered by any of the following types:

    * **Always**: The macro will run every time. This type of trigger is not recommended.

         ![Trigger mode with always option](https://espec.com/ewcimg/gl/figures/81948110-P300-trigger-always-001.PNG)

    * **Never (Manual Only)**: The macro must be manually triggered by an authorized operator or an API request.

         ![Trigger mode with manual](https://espec.com/ewcimg/gl/figures/3306130436-P300-macro-manual-trigger-001.PNG)

    * **Program State**: The macro script will run when an execution state in the selected program has changed based on the parameters listed in the following figure.

         ![P300-macro-prog-state-001a.PNG](https://espec.com/ewcimg/gl/figures/2155600691-P300-macro-prog-state-001a.PNG)

         * **Program State**: Under the Program State options (drop-down menu in the above figure), a trigger alert can happen when there is a change in the program execution (designated as Program Changed), when a program has started or stopped (Program Started, Program Stopped); or a step within the executed program has changed (Step Changed), or a step has started or stopped (Step Started, Step Stopped). All of these options can be incorporated into the Program State trigger type. 
         * **Program**: A specific program may be selected to trigger the effect if the condition is met. If **Any** (default setting) is selected, any program will cause the trigger effect if the trigger condition during execution is met. 
         * **Step Number**: A specific step in the selected program can be used to trip the trigger effect if the condition is met, such as when step 5 in the selected program has completed its execution. 

    * **Alarm State**: The macro will run when the state of an alarm has changed. The parameters that specify the alarm state are listed in the drop-down menu shown in the following figure. The alarm list is chamber and PLC dependent. 

         ![Trigger alarm options](https://espec.com/ewcimg/gl/figures/2246722414-P300-trigger-alarm-state-001a.PNG)
   
    * **Date/Time Trigger**: The macro will run at a specified time or date and time with periodic operation. When the date/time matches the configured "Month", "Day of the Month", "Year", "Day of the Week", "Hour", "Minute", and "Second" the macro will fire. This operation can be configured for a one-time trigger or a periodic trigger, as depicted in the following figures. 

         ![One-shot trigger based on date/time settings](https://espec.com/ewcimg/gl/figures/4216476246-P300-macro-date-time-trigger-one-shot-002.PNG)
         ![Periodic trigger based on date/time settings](https://espec.com/ewcimg/gl/figures/3675414021-P300-trigger-datetime-periodic-001.PNG)

    * Additional trigger types can be selected from the trigger list that include time signals, loop temperature, custom expression and logical operations. All of which have the same programming or scripting paradigm based on specific parameters and trigger conditions. A single macro script can be created to monitor a list of programs, their status or conditions, using a set of complex logical operations selected from the list of trigger types (such as, **and**, **or**, **not**). 

4. **Multiple Trigger Types**: Additional trigger types can be added via the (+/-) button, with options to insert additional trigger type using **Insert Before** or **Insert After** buttons. Trigger type can be removed from the list via the **Delete** button.

    ![Three trigger types in macro script](https://espec.com/ewcimg/gl/figures/3590729099-P300-macro-3-trigger-001.PNG)

5. **APPEND**: The action or actions of the trigger (item 3, above) can be implemented in the body of the **Operations** template. The **APPEND** button can be applied to add and compose the trigger operations. The components of the trigger operations are outlined as follows: 

    ![Components of trigger oeprations](https://espec.com/ewcimg/gl/figures/4157574869-P300-macro-operations-002a.PNG)

     | Label | Name   | Description |
     |------|-----------------|------------------------------------------------|
     | a      | Conditional Statement | The conditional statements of trigger operations consist of **If**, **Else If**, **Else** and **Wait For**. These conditional statements can be used to check the type(s) of trigger operation. |
     | b      | Type of Condition | The type of trigger used in the conditional statement. |
     | c      | Additional Conditions | Additional conditions can be added via (+/-) button. The available options are: Insert Before (current type), Insert After (current type), Delete. |
     | d      | Alert Method | Available alert methods for the trigger operation. Default option is: Mail: Send a custom e-mail.  | 
     | e      | E-mail Address | The operator's e-mail address in this block will be used to send an alert e-mail. Multiple e-mail addresses can used, one e-mail address per line. | 
     | f      | Subject title | A descriptive subject title is important in an alert e-mail.  |
     | g      | Message | The message in the e-mail should be brief and descriptive.  | 
     | h      | Manage Trigger Operations Steps | With this button, management of trigger operations steps is possible with the **Inset After**, **Insert Before** or **Delete** options. | 
     | i      | Add Trigger Operations Step | The **APPEND** button appends an additional step at the bottom of the step list.  | 

6. **Operations**: Components of the trigger **Operations** are outlined in the previous and the following figure. The default operation type is **E-Mail: Send a custom email**. Different operation types can be selected from the list. Each selected type is used in the conditional statement to trip the operation. Multiple types can be implemented by applying the (+/-) button. The operation type thus consists of three fields: (1) who to send the alert, (2) subject of the alert, (3) message of the alert.  Multiple operations can be added using the **APPEND** button to create additional or multiple operations. 

    ![Options of trigger components](https://espec.com/ewcimg/gl/figures/2901991376-P300-macro-operation-001c.PNG)

7. **File Manipulation**: Three file manipulation options are available in the main macro editor when the **Create New** option is applied. These are **Export to local file**, **Import from local file** and **Save**. 

    ![File manipulation buttons](https://espec.com/ewcimg/gl/figures/4293313447-P300-macro-file-buttons-001.PNG)

    After the macro script has been composed and saved, additional options are available as follows: 

    ![File manipulation options for macro editing](https://espec.com/ewcimg/gl/figures/2811041385-P300-macro-file-buttons-002.PNG)

    The current macro script can be deleted from the macro editor with the **Delete** button (trash bin). A warning appears to reconfirm the action. 

    ![Reconfirm the deletion of macro script](https://espec.com/ewcimg/gl/figures/2949811339-macro-delete-001.PNG)

    This script can be invoked to test its operation by applying the **person** icon. If the macro operation involves sending out an alert e-mail, the recipient on the e-mail list will immediately receive the e-mail alert. The EWC V4.1 can send out e-mail alerts only if it has access to the Internet because, by default, it uses SMTP Office 365 for the email protocol. 

### 7.15.2 Example: Macro Script with Alarm Alert

The following example illustrates a simple macro script to send out an e-mail alert when the chamber trips an alarm (any alarm). In order for the macro setup to work, the EWC V4.1 must have access to the Internet. The procedure for this example is outlined as follows.

**_Procedure_**: 

1. Select **Macros** in the **Settings** submenu.

2. Select **Create New**.

3. Select the Name field in the macro editor, enter **ALARM01** for the macro name. Confirm that the trigger is enabled (with its box checked). 

4. Select the type field under the **Trigger** type and select **Alarm State** from the list (as shown).

    ![Select Alarm State type from the list](https://espec.com/ewcimg/gl/figures/3382272209-P300-alarm-state-type-001.PNG)

5. Select the **Alarm State** field and select **Tripped** from the drop-down list as its parameter (as shown). 

    ![Set trip parameter for the Alarm State](https://espec.com/ewcimg/gl/figures/1086519463-P300-alarm-state-type-002.PNG)

6. Confirm that **Any** is selected under the Alarms option. The complete selection type, state and alarms options is depicted below.  

    ![Parameters of alarm trigger type](https://espec.com/ewcimg/gl/figures/3946241683-P300-alarm-state-type-003.PNG)

7. Select **APPEND** to add the operations instructions. 

8. Confirm that the logic **If** is selected by default to check the condition, and the condition type **Always** is select. This is to ensure that an alert will be sent out whenever an alarm is tripped.

9. Confirm, under the Operation Type, that "E-Mail: Send a custom email" has been selected.

10. In the **Recipients** block, enter the operator's e-mail address. Multiple e-mail addresses can be used, with one e-mail address per line.

11. Enter the subject title of the e-mail in the **Subject**.

12. Enter the message to be included in the e-mail in the **Message body** box. 

13. Select the **Save** button. The macro list now has the macro script listed by its file name. If you attempt to exit the macro editor (by selecting other submenus or menus), a warning message will appear (as shown below).

    ![Macro script must be save before exiting the pane](https://espec.com/ewcimg/gl/figures/235526585-const-temp-setting-f4t-warning-00.PNG)

14. To test the macro script, select the **person** icon. The operator should receive an e-mail alert from the EWC V4.1. 

The complete macro script is depicted in the following figure. 

![Macro profile with Alarm alert](https://espec.com/ewcimg/gl/figures/2534645778-P300-macro-operation-002a.PNG)

### 7.15.3 Example: Macro Script with Program State and Alarm Alert

Here is an example of the use of two logical **Or** conditions of the trigger type to monitor two specific programs (**PROGTEST001** and **PROG3TEST**) and trigger the e-mail operation. Two logical **If** conditions monitor the program state and alarms; an alert is sent out accordingly. The first **If** condition is set up to monitor the program activity; the second **If** condition monitors any alarm occurrences. **_Note:_** This sample macro script is presented to illustrate the flexibility of the macro editor. There are numerous ways to achieve the same the task noted here. 

**_Procedure_**: To construct the macro script, proceed as follows. 

1. Select **Create New** on the **Macro** submenu.

2. Select the Name field and enter **ALARM02**. 

3. Confirm that the trigger is enabled (with its box checked). 

4. Under **Trigger**:
    * Select the Type field and select **Program State** from the drop-down list.
    * Select the Program State field and select **Program Started** from the drop-down list.
    * Select the Program field and select **PROG2TEST** on slot 2. **_Note:_**: **PROG2TEST** must be made available on the program list. 
    * The last option on step number is set as default for the trigger to apply at any step. 
    * Select the (+/-) and select **Insert After** to add a new trigger type, as shown in the figure. 

        ![Inserting additional trigger type](https://espec.com/ewcimg/gl/figures/1688259577-macro-example-002a.PNG)

    * Select the Type field and select **Or** from the drop-down list.
    * Select the Type field and select **Program State** from the drop-down list.
    * Select the Program State field and select **Program Started** from the drop-down list.
    * Select the Program field and select **PROG3TEST** on slot 3. **_Note:_** **PROG3TEST** must be created and is available on the program list. 
    * The last option on step number is set as default for the trigger to apply at any step.
    * Apply the (+/-) button to add two more trigger type steps to contain the logical **Or** and **Alarm State** as depicted in the following figure which depicts the complete configuration of the conditional statements in the trigger logic:

        ![Trigger setup logic](https://espec.com/ewcimg/gl/figures/1707337315-macro-example-003.PNG)

5. Select **APPEND** under the **Operations** block to create the first step of the trigger operation. 
    * Confirm that **If** condition is selected (by default).
    * Select the Type field and select **Always** from the list. This is to ensure that an e-mail alert will be sent out if the state of a specified program occurs. 
    * Confirm that **E-Mail: Send a custom email** is selected (by default) for Operation Type.
    * Enter the recipient's e-mail address in the Recipients block, one e-mail address per line.
    * Enter subject title in the Subject block.
    * Enter a brief message in the Message Body block. The complete configuration is illustrated as follows:

        ![Conditions for trigger actions](https://espec.com/ewcimg/gl/figures/2572712087-macro-example-step2-002.PNG)
    
6.  Select the operation step number (number 1 in the circle, as shown below) and select **Insert After** to add a new step to the trigger operation.  

    ![Inserting additional step of trigger operation](https://espec.com/ewcimg/gl/figures/786399888-macro-example-step2-003a.PNG)

    * Confirm that **If** condition is selected (by default).
    * Select the Type field and select **Alarm State** from the list.
    * Select the Program State field and select **Tripped** from the list.
    * Confirm that **Any** is selected by default under the Alarms field; it is to ensure any alarm will trigger this action. 
    * Confirm that **E-Mail: Send a custom email** is selected (by default) for Operation Type.
    * Enter the recipient's e-mail address in the Recipients block, one e-mail address per line.
    * Enter subject title in the Subject block.
    * Enter a brief message in the Message Body block to indicate alarm has been tripped. The complete configuration is illustrated as follows:

    ![Conditions for step trigger operation](https://espec.com/ewcimg/gl/figures/3090880437-macro-example-step2-003.PNG)
    
7. Select **Save** to save this macro scripted profile. 
8. **Testing the Macro Script**: Select the **person** icon to test and run the macro script. 

    * If the run is successful (that is, no errors are found in the script), a **Successful** message appears and an e-mail alert is sent to the recipient(s) listed in the Recipients block.

        ![A macro script ran successfully](https://espec.com/ewcimg/gl/figures/4092544407-run-macro-003.PNG)

    * If the run failed, an error message appears as shown below. The macro script does not work.  

        ![A macro script failed, errors found in the script](https://espec.com/ewcimg/gl/figures/349251575-run-macro-error-003.PNG)


# 8 Network Configuration

This chapter explains how to connect the EWC V4.1 to the User Network through its eth0 interface and access the EWC V4.1 UI remotely through a Web browser. It describes compatible Web browsers and explains how to locate and use the EWC V4.1 hostname or IP address.

The chapter also provides procedures for connecting the EWC V4.1 to a DHCP network, using the fallback network configuration when a DHCP lease cannot be obtained, and configuring a custom static network connection. For a direct or private network connection, it explains how to configure a computer to communicate with the EWC V4.1.

## 8.1 Network Access Overview

As described in Section 2.1, the EWC V4.1 can operate as part of a standalone or networked system. In a standalone system, the EWC V4.1 UI is accessed locally through the EWC V4.1 HMI or a directly connected monitor. In a networked system, the EWC V4.1 connects to the User Network through its eth0 interface, allowing the EWC V4.1 UI to be accessed remotely through a Web browser.

The Web-based UI can be opened from a supported device that has network access to the EWC V4.1 by entering the EWC V4.1 hostname or IP address in a Web browser. The monitoring, operation, and configuration functions available to the user depend on the access privileges assigned to the logged-in account. These network-access capabilities apply to all supported chamber-controller configurations connected to the EWC V4.1.

The following figure shows an example of the EWC V4.1 Web-based UI for a GL chamber accessed through a Web browser using the EWC V4.1 IP address.

![GL Chmaber as a networked system](https://espec.com/ewcimg/gwc/figures/S2_1_1-gl-ctrl-network-diagram-en001a.png)

By default, the EWC V4.1 uses DHCP, as defined in Section 1.6, to obtain its network configuration from a DHCP server. If the EWC V4.1 cannot obtain a DHCP lease, it uses its preconfigured fallback IP address. Alternatively, DHCP can be disabled and a custom static network configuration can be entered. The following table summarizes these network configuration methods.

| Network configuration | Description  |
|-------|-----------------------|
| DHCP  | The EWC V4.1 requests its IP address and other network settings from a DHCP server. This is the default configuration. Refer to Section 8.3. |
| Fallback IP | If the EWC V4.1 cannot obtain a DHCP lease, it uses its preconfigured fallback IP address, **192.168.0.83**. Refer to Section 8.4.           |
| Custom Static | DHCP is disabled, and an IP address and other network settings are entered manually. Refer to Section 8.5.                              |

Connecting the EWC V4.1 to a network provides the following capabilities:

* Authorized users can remotely monitor and operate the chamber through the Web-based UI.
* Multiple users can simultaneously view the chamber operating status.
* Data logs can be downloaded to a computer for storage and analysis.
* A computer keyboard can be used for data entry instead of the floating keyboard or keypad displayed on the EWC V4.1 HMI.
* User accounts and access privileges can be used to control access to monitoring, operation, and configuration functions.
* Email notifications can be sent to designated recipients when specified chamber events, warnings, or alarms occur.
* Firmware updates can be obtained through the Mender.IO cloud service when Internet access is available.

## 8.2 Supported Web Browsers

The EWC V4.1 Web-based UI supports current versions of the following Web browsers:

* Chromium
* Google Chrome
* Mozilla Firefox
* Microsoft Edge
* Safari
* Opera

Microsoft Internet Explorer 11 is not supported.

## 8.3 Connecting to a DHCP Network

The following procedure explains how to connect the EWC V4.1 to a DHCP network, locate its hostname and assigned IP address, and access the EWC V4.1 Web-based UI from a computer on the network.

**_Procedure_**: 

1. Connect a Category 5 or Category 6 Ethernet cable to the RJ-45 Ethernet port for the EWC V4.1 User Network at the rear of the chamber. The cable may be connected while the EWC V4.1 is operating.

    ![Connecting Ethernet cable](https://espec.com/ewcimg/gl/figures/4166753972-S7-step2-001a.PNG)

2. Connect the other end of the cable to a network switch, network wall outlet, or LAN port that provides access to the DHCP network.

    ![DHCP network setup](https://espec.com/ewcimg/gwc/figures/S8_3_1-gl-chamber-step2-en001.png)
    

3. Allow approximately 30 seconds for the EWC V4.1 to obtain its network configuration from the DHCP server.

4. On the EWC V4.1 HMI, select the Menu button in the Status Bar (1), select Configuration (2), and then select Set Communication (3), as shown in the following figure.

    ![Looking up GL Controller System hostname and IP address](https://espec.com/ewcimg/gl/figures/2575102693-S7_3_1-step3-002a.PNG)

5. Locate the EWC V4.1 hostname and IP address on the Set Communication page. In the following example:

   * The IP address is 10.30.200.247 (**eth0**), indicated by callout (1).
   * The hostname is GL-EPL-3-RD, indicated by callout (2). Each EWC V4.1 on aproduction unit has a unique hostname associated with its registered serial number.

    ![Set Communication page for the GL Controller System](https://espec.com/ewcimg/gwc/figures/S8_3-step4-001a.png)

6. Confirm that the computer has network access to the EWC V4.1, and then open a supported Web browser.

7. Enter either of the following addresses in the browser address bar:

   * Using the IP address: http://10.30.200.247/
   * Using the hostname: http://GL-EPL-3-RD.local/

   Replace the example IP address or hostname with the value displayed for the EWC V4.1. The EWC V4.1 Login page appears.

The general address formats are:

* http://IP-address/
* http://hostname.local/


## 8.4 Using the Fallback IP Address

This section outlines the steps to set up a private static network connection between the EWC V4.1 and a PC or a group of PC's via a network hub where no DHCP is available. The goal is that the EWC V4.1 UI can be accessed from any PC on the network. 

### 8.4.1 Direct Connection to a Computer

By default, the network configuration fields contain the fallback IP address 192.168.0.83 and its associated network parameters. When DHCP is enabled, the EWC V4.1 first attempts to obtain its network configuration from a DHCP server. If a DHCP lease cannot be obtained, the EWC V4.1 uses the parameters displayed in these fields as its fallback network configuration.

When DHCP is disabled, the EWC V4.1 immediately uses the parameters displayed in these fields as its static network configuration. If the default values have not been changed, the EWC V4.1 uses 192.168.0.83 as its static IP address. Alternatively, custom network parameters can be entered, as described in Section 8.5.

This dual-purpose configuration allows the EWC V4.1 to remain accessible at 192.168.0.83 when connected directly to a computer, whether DHCP is enabled and no lease is available or DHCP has been disabled without changing the default network parameters.

![Fallback IP address](https://espec.com/ewcimg/gl/figures/2985967273-S7_4_1-gl-fallback-cfg-001a.PNG)

| No. | Item  | Description                   |
|---|------------------|---------------------------------------------------|
| 1   | DHCP    | Enables or disables DHCP. When enabled, the EWC V4.1 requests its network configuration from a DHCP server and uses the displayed network settings if a lease cannot be obtained. When disabled, the EWC V4.1 immediately applies the displayed settings as its static network configuration. |
| 2   | Network configuration | Displays the IP address, subnet mask, gateway, and DNS settings used as the fallback configuration when DHCP is enabled and as the static configuration when DHCP is disabled. The default IP address is **192.168.0.83**. Refer to Section 8.5 to enter custom network settings.   |
| 3   | Fallback status    | Indicates that DHCP is enabled but a lease could not be obtained and that the EWC V4.1 is using the displayed network configuration.    |

For a direct connection, the computer must be assigned an IP address on the same IPv4 subnet as the EWC V4.1. The following settings are used in this procedure:

| Netowrk Setting  | Value    |
|-----|---------------|
| IP address           | `192.168.0.84` (recommended) |
| Subnet mask          | `255.255.255.0`              |
| Default gateway      | `192.168.0.1`                |
| Preferred DNS server | `8.8.8.8`                    |
| Alternate DNS server | `8.8.4.4`                    |

The following procedure explains how to configure a static IPv4 address on a computer running Windows 8/10/11. 

**_Procedure_**:

1. Connect an Ethernet cable to the EWC V4.1 User Network port as described in step 1 of Section 8.3. 

2. Connect the other end of the cable directly to the computer, as shown in the following diagram.

    ![Static network configuration](https://espec.com/ewcimg/gwc/figures/S8_4_1-gl-chamber-step2-en001.png)

3. On the computer, select Windows+R to open the Run dialog box.

4. Enter ncpa.cpl in the Open field, and then select OK or select Enter.

5. Right-click the network connection connected to the EWC V4.1, and then select Properties.

   **_Note:_** Depending on the Windows version, the connection may be identified as Ethernet or Local Area Connection. If the computer has multiple network interfaces, verify that the correct connection is selected.

    ![Selecting the right Local Area Connection](https://espec.com/ewcimg/gl/figures/316319689-static-cfg-1a.PNG)

6.  In the connection properties, select Internet Protocol Version 4 (TCP/IPv4), and then select Properties.

    ![Setting TCP/IPv4 properties](https://espec.com/ewcimg/gl/figures/2493799905-static-cfg-2a.PNG)

7. Select Use the following IP address, and enter:

   * IP address: 192.168.0.84
   * Subnet mask: 255.255.255.0
   * Default gateway: 192.168.0.1

8. Select Use the following DNS server addresses, and enter:

   * Preferred DNS server: 8.8.8.8
   * Alternate DNS server: 8.8.4.4

9. Select Validate settings upon exit, and then select OK.

    ![The complete static IP config on the TCP/IPv4 connection](https://espec.com/ewcimg/gl/figures/2958266862-static-cfg-3a.PNG)

10. Select OK to close the connection properties, and then close the Network Connections window.

11. On the EWC V4.1 HMI, select the Menu button in the Status Bar (1), select Configuration (2), and then select Set Communication (3).

    ![Looking up EWC V4.1 hostname and IP address](https://espec.com/ewcimg/gl/figures/3032867281-S7_4_1-step11-001a.PNG)

12. Confirm that 192.168.0.83 is displayed as the IPv4 address under eth0.

    The IPv4 address under eth0 is the address used to access the EWC V4.1 through the User Network. In the illustration, the address under eth1 is assigned to the controller-side Ethernet network used for communication between the GL Controller software and the Ethernet-based GL I/O board. The eth1 address is not used for User Network access.

    ![Fallback IP address used by GL](https://espec.com/ewcimg/gl/figures/993438973-S7_4_1-fallback-ip-001a.PNG)

13. On the computer, open a supported Web browser and enter:

   http://192.168.0.83/

The EWC V4.1 Login page appears.


### 8.4.2 Connection through a Network Switch

To provide access to EWC V4.1 from multiple computers, connect EWC V4.1 and the computers to the same network switch, as shown in the following diagram. This configuration assumes that no DHCP server is available and that EWC V4.1 uses its fallback IP address, 192.168.0.83.

Configure each computer with a unique static IP address on the 192.168.0.0/24 network, using the subnet mask 255.255.255.0. For example, the first computer can use 192.168.0.84, the second can use 192.168.0.85, and so forth. Do not assign 192.168.0.83 to any computer, as this address is used by EWC V4.1.

The chamber functions available to each user depend on the access privileges assigned to the logged-in account.

![GL controller static network with multiple PCs](https://espec.com/ewcimg/gwc/figures/S8_4_2-gl-chamber-en001.png)

**_Procedure_**:

1. Connect the EWC V4.1 User Network port and each computer to the network switch, as shown in the preceding diagram.

2. Follow Steps 3 through 10 in Section 8.4.1 to configure each computer with a unique static IP address. Use the subnet mask, gateway, and DNS settings specified in that section.

3. On each computer, open a supported Web browser and enter http://192.168.0.83/ to access the EWC V4.1 Web-based UI.

The EWC V4.1 Login page appears.

## 8.5 Configuring a Custom Static IP Address

Your organization’s IT team may require approval before EWC V4.1 can be connected to the network. If a static IP address is required, obtain a unique IP address and the associated network settings from IT before proceeding.

EWC V4.1 can be configured with these settings regardless of the connected chamber controller. The following table describes the required parameters and provides example values. 

| Parameter | Description | Example |
|-------|-----------------------|-----------|
| IP Address | Unique IP address assigned to EWC V4.1 by IT. | 10.30.200.247 | 
| Subnet Mask | Defines the network and host portions of the IP address. | 255.255.0.0 | 
| Gateway | IP address of the router used to communicate with devices outside the local subnet. | 10.30.0.1 | 
| DNS1 | Primary DNS server used by EWC V4.1 to resolve hostnames. | 10.30.30.31 | 
| DNS2 | Secondary DNS server used when the primary server is unavailable. | 10.30.30.23 | 

**_Note:_** Use the DNS server addresses provided by your IT team. Public DNS servers, such as **1.1.1.1** or **8.8.8.8**, may be used if permitted by IT and accessible from the network, but they generally cannot resolve internal company hostnames.

DNS settings are not required to access EWC V4.1 directly by its IP address. However, they may be needed for EWC V4.1 features that communicate with services by hostname, such as email.

The following procedure uses the example values above. Replace them with the settings provided by your IT team. Once saved, the custom static IP configuration becomes the active configuration in place of the fallback address. 

**_Procedure_**:

1. Complete Step 1 in Section 8.3. 

2. Connect EWC V4.1 to the network as shown in the following diagram.

    ![Static network configuration](https://espec.com/ewcimg/gwc/figures/S8_5-gl-chamber-network-step2-en001.png)

3. On the HMI, select the System Menu button on the Status Bar (callout 1). Confirm that the floating keyboard is enabled. A diagonal bar over the keyboard icon indicates that it is disabled; select the icon (callout 2) to enable it. Then select Configuration (callout 3), followed by Set Communication (callout 4).

    ![Looking up GL controller hostname and IP address](https://espec.com/ewcimg/gl/figures/956115099-S7_5-step3-002a.PNG)

   Note: If the system does not have an HMI, access these settings through the Web-based UI using the current IP address. After changing the address, reconnect using the new address.

4. Open the Set LAN (Network Setup) page and clear the DHCP checkbox (arrow 1). Enter 10.30.200.247 in the IP Address field (arrow 2), then enter the remaining network settings from the table above. Select Save (arrow 3) and confirm the action.

    ![Configure custom static IP](https://espec.com/ewcimg/gl/figures/3913041737-S7_5-step4-custom-static-001aa.PNG)

5. Return to the Set Communication page and confirm that the new IP address appears under eth0, the User Network interface. 

    ![Confirming static IP address](https://espec.com/ewcimg/gl/figures/1286559998-S7_5-step5-001a.PNG)

6. Confirm that the computer is connected to the same subnet or to a network with a route to EWC V4.1. Open a supported Web browser and use one of the following methods to display the EWC V4.1 Home page:

    - By IP address: Enter http://10.30.200.247/, replacing the example address with the static IP address assigned to EWC V4.1.
    
    - By hostname: Enter the hostname address provided by IT if a DNS record has been configured for EWC V4.1. Where multicast DNS (mDNS) is supported and permitted on the local network, you may also enter http://hostname.local/, replacing hostname with the EWC V4.1 hostname.


# 9 Network Monitor

**_Note:_** **Network Monitor** is available only through the Web-based UI accessed from a computer on the network. It is not available on the EWC V4.1 HMI or on a monitor connected directly to the EWC V4.1 hardware, even when the system is connected to the local network.

**Network Monitor** supports ESPEC Web Controller versions 2.4+, 3.x, and 4.1, including subsequent releases of version 4.1. It provides access to supported EWC systems detected on the local network, regardless of their connected chamber controllers. These may include GL Controller Systems and EWC systems connected to SCP220, P300, ES102, Watlow F4/F4T, or T/EXT chamber controllers.

![Network Monitor page displaying all EWC devices on the local network](https://espec.com/ewcimg/gl/figures/3981361552-network-monitor-001aa.PNG)

Throughout this chapter, these systems are referred to as EWC devices, regardless of their software version or connected chamber controller.

In the Web-based UI, the EWC V4.1 hostname on the Status Bar serves as the Network Monitor button. The Network Monitor button of the EWC V3.x system is on the ESPEC E logo on the Status Bar. The Network Monitor button of EWC V2.4+ system is the dedicated Network tab on the Menu Bar. 

**_Procedure_**: 

To access the Network Monitor link and view the list of detected EWC devices:

1. Access your EWC device through a Web browser and log in as admin or as a user with permission to access Network Monitor.

2. Open the network drop-down menu using the control for your EWC version:

   * EWC V4.1: Select the EWC hostname on the Status Bar.

   * EWC V3.x: Select the E logo on the Status Bar.

   * EWC V2.4+: Select the Network tab on the Menu Bar. 

The following figure shows the EWC V4.1 network drop-down panel. The numbered callouts identify the Network Monitor link and the list of detected EWC devices, as described in the table below.

![List of GL Controller on the local network](https://espec.com/ewcimg/gwc/figures/S9-status-bar-network-page-002a.png)

| No. | Name | Description | 
|---|------------------|---------------------------------------------------|
| 1   | Network Monitor | Opens a separate page displaying detected EWC devices in individual panels. Each panel shows the device’s identification and operating information and provides a link to its Web-based UI. Access depends on the privileges assigned to the logged-in account. |
| 2   | Detected EWC Systems | Lists the hostname and IP address of each EWC device detected on the local network. Select a hostname or IP address to open that device’s Web-based UI in the current browser tab, replacing the system currently displayed. To return to the previous EWC device, open Network Monitor from the currently displayed system and select the previous device from the list. |

The following sections describe the features and use of the Network Monitor page on EWC V3.x. The operating procedures are the same for EWC V4.1.

## 9.1 Network Monitor Page

The Network Monitor page provides a centralized interface for monitoring and accessing EWC devices detected on the local network. It displays multiple device panels on a single screen, allowing an authorized operator to monitor chamber status and open each device’s Web-based UI for operation. 

The following figure identifies the seven main controls and display areas of the Network Monitor page.  

![Components and menu options of the Network Monitor page](https://espec.com/ewcimg/gwc/figures/S9_1-network-monitor-page-003b.png)

| No.  | Name  |   Description                                   |
|----|------------|------------------------| 
| 1    | **Home button** | Returns to the Home page of the EWC device used to open Network Monitor. |
| 2    | **Refresh button** | Refreshes the information displayed on the Network Monitor page.  |
| 3    | **Monitor Tab** | The default tab, ALL CHAMBERS, displays all detected EWC devices. Additional tabs with descriptive names can be created to display selected groups of devices. |
| 4 | **EWC Device Panel** | Displays an EWC device’s identification and operating information. By default, the device is identified by its hostname; a custom display name can be assigned. The panel color indicates the chamber’s operating status, such as Standby, Constant, or Program. Select the panel to open the device’s Web-based UI. |
| 5  | **Available Display Area** | Unoccupied space available for displaying additional EWC device panels. The available space depends on the browser window size and the arrangement of existing panels. |
| 6  | **Edit Layout** | Opens the layout editor for creating or editing tabs and selecting the EWC devices displayed on each tab. See Section 9.2 for details. |
| 7  | User | Displays the name of the currently logged-in user. | 

Selecting the EWC device panel identified by callout 4 opens that device’s Web-based UI in the current browser tab, replacing the previously displayed EWC system. The selected device becomes the current system for monitoring and operation, subject to the logged-in user’s permissions. To return to the previous EWC device, open the network drop-down panel on the current system and select the previous device from the list of detected EWC devices.

The following figure shows the selected device’s Web-based UI.

![EWC displayed inside the Network Monitor tab](https://espec.com/ewcimg/gwc/figures/ewcv4_1-device-001.png) 

## 9.2 Managing Network Monitor

When Network Monitor page is open for the first time, it has an empty tab with default tab name **ALL CHAMBERS**. 

![Empty network monitor tab](https://espec.com/ewcimg/gl/figures/3569009129-network-monitor-tab-001.PNG)  

The **Edit Layout** (pen icon) button can be used to edit or create new tabs to populate and display EWC devices. The four buttons in the menu (labeled in the figure) can be used to manage and edit the layout. 

![Edit Layout features](https://espec.com/ewcimg/gwc/figures/ewc-device-edit-menu-001b.png)

| No. | Name  | Description | 
|----|----------|-----------------------|
| 1 |Revert    | Discards unsaved changes and restores the previously saved layout. |
| 2  |  Save   |  Saves changes to the current Network Monitor tab. |
| 3  |  Add Device  | Opens a list of EWC devices to select and add to the current tab.  |
| 4  |  Create/Edit Tab | Creates a new Network Monitor tab or edits an existing tab. |   
    
These four buttons are illustrated as follows: 

1. **Edit Tab**: The default tab name **All Chambers** can be edited via this button. Additional tabs can be added via the **+** button. Any tab on the list can be removed with the trash bin button. The up/down arrows on the right can be used to select a tab to be edited.  

    ![Editing network tabs](https://espec.com/ewcimg/gl/figures/2734111444-edit-menu-001a2.PNG)

2. **Add Chamber/Device**: A new EWC device can be selected to add into the display tab via (1) the **Create New** button or (2) the EWC list as shown in the following figure. The first option permits manual configuration, while the second option applies the default settings for the selected EWC device which includes hostname, IP address, type of EWC and its version, as depicted in the following figure (for WebDev25). 

    ![Adding new EWC devices](https://espec.com/ewcimg/gl/figures/1416981892-edit-menu-001a1.PNG)

3. **Save**: To apply all settings made in the network tab, the **Save** button must be applied. 
4. **Revert**: This is the back button to exit the **Edit Layout**.

In the following section, we provide an example how to set up the Network Monitor page. 

## 9.3 Example 1

In this section, we provide a step-by-step example how to set up and configure a network monitor page to display three EWC devices in the default Monitor tab. This example can be completed only if you have at least two EWC devices, one as a host and the other as a client on your network. **_Note:_** All EWC device hostnames and IP addresses used in this example are for illustration purposes only. You must use the hostnames and IP address of your EWC devices found on your network. 

1. Select one EWC on the network to host a Network Monitor page. 
2. Log in as admin or as a user with Network Monitor privilege. 
3. Select the E logo or the hostname of EWC. 

    ![Accessing the Network Monitor page](https://espec.com/ewcimg/gl/figures/3817190245-example1-001.PNG)

4. Select the **Network Monitor** link on the drop-down menu.
5. Select **Edit Layout** (pen icon) in the Network Monitor page.

    ![Accessing the Edit Layout option](https://espec.com/ewcimg/gl/figures/756686761-ex1-step5.PNG)

6. Select the **Add Chamber/Device** button. Two options are available for adding the EWC device into the Monitor tab: (1) Create New and (2) Select from the drop-down list. The first option is for a manual configuration; the second option applies the default configuration. Option 2 will be used for this example. From the drop-down menu, select to select the desired EWC to populate the Monitor tab. 

    ![Selecting EWC to populate the Monitor tab](https://espec.com/ewcimg/gl/figures/3877497672-ex-2-step6.PNG)
    
    Default configuration of the selected EWC has been applied as shown in the pop-up window, which includes hostname, IP address, type of EWC and version. 
    
    ![Accept default setting](https://espec.com/ewcimg/gl/figures/3454823858-ex-2a-step6.PNG)
    
    select **ACCEPT** to populate this device in the Monitor tab. 

    ![First EWC populated in the Monitor tab](https://espec.com/ewcimg/gl/figures/3453184212-ex-2b-step6.PNG)

7. Apply step 6 again to add two additional EWC devices from the list. The selected EWC devices will be populated below the first one in a single-column profile. The check mark in each box indicates the device selection.  

    ![Adding a second EWC](https://espec.com/ewcimg/gl/figures/460455672-ex-2-step7.PNG)

8. The pen icon appearing in each EWC object indicates that the Monitor tab is still in edit mode. select and drag to relocate or arrange each EWC in the Monitor tab, as shown below.    

    ![Rearranging EWC devices in the Monitor tab](https://espec.com/ewcimg/gl/figures/3732380629-ex-2-step8.PNG)

9. Select **Save** to apply the settings. The Network Monitor page configuration is complete with three EWC devices in the Monitor tab (called **ALL CHAMBERS**). 

    ![Selected EWC devices in the Monitor tab](https://espec.com/ewcimg/gl/figures/4243869309-ex-2-step9.PNG)

10. Each EWC in the Monitor tab is a clickable link that, when selected, opens the selected EWC inside the Network Monitor page, as depicted below. 

    ![EWC opened inside the Monitor tab](https://espec.com/ewcimg/gl/figures/2251353925-scp220-001.PNG)

    The expand button (1) next to the hostname can be used to open WebDemoSCP220 in a new Web browser tab so that the Network Monitor page is free to manage other EWC devices. The X button (2) can be used to exit and close WebDemoSCP220 to get back to the Network Monitor page. 

11. The back button (indicated by the arrow) can be used to return to the host EWC for its chamber control and operation. 

    ![Returning to the **Overview** page](https://espec.com/ewcimg/gl/figures/3640026851-ex2-step11.PNG)

    ![The host EWC in **Overview** Home page](https://espec.com/ewcimg/gl/figures/3504587795-original-ewc-001.PNG)

    The E logo (in the **Overview** page) and the back button (in the Network Monitor page) can be used to toggle back and forth between the EWC's Overview page and its Network Monitor page to monitor other EWC devices on the network. The toggle operation can be performed during any operating mode of the host EWC, not just in Standby as shown in the figure. 

## 9.4 Example 2

In this section, four more examples are given to illustrate the practical application of the Network Monitor page. The EWC device in Example 1 will be used as the host EWC in following examples.  

### 9.4.1 Adding a new Monitor tab

This short example illustrates how to create and add a new Monitor tab (called **TESTS**). It is then populated with two EWC devices. 

1. Log into EWC as admin or as a user with Network Monitor privilege.
2. Select the E logo (or the hostname). 
3. Select **Network Monitor** link on the drop-down menu.
4. Select **Edit Layout** (pen icon).

    ![Access the Edit Layout option](https://espec.com/ewcimg/gl/figures/3613019116-ex2-step4.PNG)

5. Select **Edit Tabs**; then, select **+** in the **Tab Editor** window and edit the Display Name field with **TESTS**, and select **CLOSE**.

    ![Creating TESTS in Tab Editor](https://espec.com/ewcimg/gl/figures/2058622900-ex2-step4b.PNG)

6. Select the **TESTS** tab, then select **Add Chamber/Device** to select and populate two EWC devices. 

    ![Populating two EWC devices in TESTS](https://espec.com/ewcimg/gl/figures/3482745320-ex2-step6.PNG)

    Rearrange the layout and select **Save** to complete the configuration.  
    
7. **TESTS** tab and **ALL CHAMBERS** tab can be toggled to display two groups of EWC devices, as illustrated in the following figure. An active tab is highlighted and underlined in blue (as indicated by the arrows). 

    ![Toggling between two Monitor tabs](https://espec.com/ewcimg/gl/figures/3398004567-ex2-step7abc.PNG)

8. Additional tabs may be created and added into the tab bar by repeating steps 5-7, as depicted in the following figure. 

    ![Multiple Monitor tabs in the tab bar](https://espec.com/ewcimg/gl/figures/1525972342-ex2-step8a.PNG)

### 9.4.2 Removing an EWC Device

This short example illustrates how to remove an EWC device from a Monitor tab. As a concrete example, WebDev25 will be removed from the **ALL CHAMBERS** tab.

1. Starting from the Network Monitor page, select the **ALL CHAMBERS** tab.
2. Select the **Edit Layout** (pen icon).
3. Select the pen icon of the WebDev25 object, then select **DELETE** in the Chamber/Device Editor window as shown in the following figure. 

    ![Deleting WebDev25](https://espec.com/ewcimg/gl/figures/1239063280-ex3-step3.PNG)

4. Select **Save** to apply new settings to this tab. Only two EWC devices remain in this tab.

### 9.4.3 Adding a New EWC Device

This short example illustrates how to manually add a new EWC device (using WebDev25 as an example) to the **TESTS** tab using the **Create New** button. 

1. Starting from the Network Monitor page, select the **ALL CHAMBERS** tab. **_Note:_** It is not necessary to select **ALL CHAMBERS**, but selecting it allows a complete manual configuration (as will be apparent at step 4).  
2. Select the **Edit Layout** (pen icon).
3. Select the **Add Chamber/Device** button and select **Create New**.
4. Apply the following steps to the Chamber/Device Editor: 

    ![Editing the Monito Tab](https://espec.com/ewcimg/gl/figures/1146931544-ex4-step4.PNG)

    * Select the **Show on Tab** spin button to select **TESTS** from the list.

    * Enter **MyWebDev25** in the Display Name field. **_Note:_** To display the EWC device by its hostname, **WebDev25** may be entered here. This field cannot be left blank or an **INVALID NAME** will be displayed. 

    * Enter hostname as "webdev25.local".

    * Enter its IP address (10.30.200.239).

    * Select the Device Version field to select 2.?.? from the list. The selected EWC is known to have version 2.x.x. The correct version must be selected or an error will occur. 

    * Select **ACCEPT**. 

5. Select **Save**.
6. Select the **TESTS** tab to view its new display and notice that WebDev25 is now identified as **MyWebDev25**. 

    ![Viewing new display of TESTS tab](https://espec.com/ewcimg/gl/figures/356898404-ex4-step11.PNG)

Warning! At step 4 above, it is crucial to enter the correct IP address, since the system tries to locate the device based on that IP address on its network. A wrong IP address would produce an EWC error as depicted in the following figure. Here, steps 1-5 were repeated to create a new EWC device with a non-existing IP address.  

![Unknown EWC device](https://espec.com/ewcimg/gl/figures/1775694629-ex4-step12.PNG) 

To remove a misconfigured EWC device, such as **MYTEST2**, refer to the previous example on **Removing an EWC Device**. 

### 9.4.4 Removing a Monitor Tab

This short example illustrates how to remove **TESTS** from the Monitor tab.  

1. Starting from the Network Monitor page, select the **Edit Layout** button (from within any active tab).
3. Select **Edit Tabs**.
4. In the Tab Editor window, select to select **TESTS** in the tab list, then select the trash bin (to remove it) and select CLOSE. 

    ![Removing TESTS tab from the list](https://espec.com/ewcimg/gl/figures/402015291-ex3-step4-5.PNG)
  
5. Select **Save** to apply the changes. **TESTS** tab is now removed from the Monitor tab and no longer appears in the tab bar.


# 10 About/License Terms

**About/License Terms** is the submenu accessible only via the System Menu button on the Status Bar. It contains important information about the EWC V4.1 and GL Controller software version, License and Terms of Agreements for end-users and a link to ESPEC online support page. The following procedure outlines the steps to access **About/License Terms**.

**_Procedure_**: 

1. Select the Menu button(see arrow) to access the System Menu.
2. Select the **About/License Terms** submenu (see arrow)
3. The first subpage of **About/License Terms** appears and the System Menu collapses (refer to Figure in Section 10.1).

![Accessing About/License Terms in the status bar](https://espec.com/ewcimg/gl/figures/3073468097-gl-status-bar-sys-menu-000a.PNG)

This submenu provides three subpages, as depicted in the following figure, with the System Menu shown as a pre-access action. Details of these subpages are discussed in the following sections. 

![Subpage 1: Software Information of GL Controller](https://espec.com/ewcimg/gl/figures/3200454759-system-menu-firmware-002a.PNG)

## 10.1 EWC V4.1 System Information Page

The System Information page displays chamber identification details and the installed firmware and software versions. These include the overall firmware version, firmware artifact name, operating system, backend, Front End / HMI, and PLC program. Version control commit identifiers provide additional information for identifying software revisions during troubleshooting. The page also provides a link to the Web Controller Support Page.

![EWC V4.1 and Chamber Information](https://espec.com/ewcimg/gwc/figures/S10_2-about-page-001a.png)

| No. | Description |
|----|-------------------------|
| 1  | Displays the current firmware version of the GL Controller System.   |
| 2  | Identifies the chamber type based on its installed controller, such as a GL chamber or P300 chamber.  |
| 3  | Opens the ESPEC Web Controller Support Page, which provides online and PDF versions of the GL Controller User’s Manual and additional chamber support resources. Note: This link is available only through the Web-based UI on a device with Internet access. It is disabled on the HMI.  |
| 4  | Lists the installed firmware and software components, including the firmware artifact name, operating system, backend, Front End / HMI, and PLC program, along with their versions and associated version control commit identifiers. |

Compare the installed firmware version with the latest available EWC V4.1 release to determine whether a newer version is available. Comparing it with the version originally shipped with the chamber can also help establish the system’s update history. Review the applicable release notes to determine whether an update is needed.

When accessing EWC V4.1 through a Web browser on a PC with Internet access, select the Web Controller Support Page link (No. 3) to open the ESPEC support website shown below. The website provides software downloads and support resources for chamber operation and software-related questions. Use the browser’s Back button to return to the EWC V4.1 interface.

![ESPEC customer support page](https://espec.com/ewcimg/gl/figures/254095340-system-menu-support-page-001.PNG)

**_Note:_** On the HMI, *Web Controller Support Page* link is blocked (inoperative), even when the GL Controller System has access to the Internet. 

## 10.2 End-User Agreement and Copyright Notice

By default, subpage 2 opens and displays the overview of the software license, its legal aspect, and its practical application and usage that all end-users must acknowledge and abide to in order to use the product. 

![End-User's Agreement & Copy Right Notice](https://espec.com/ewcimg/gwc/figures/2924605868-system-menu-p2-copyright-end-user-001a.PNG)

The main focus of this page is on end-user agreement and terms of service. It lists different modules and functions used in the GL controller software which are governed by various license terms and copyrights. End-users are encouraged to view this page in its entirety, including the respective licenses applied to each of them. This page implies that, by using this software (i.e., GL controller software), end-users have read, understood and accepted all the terms outlined herein.

## 10.3 Embedded EWC V4.1 USer's Manual

The EWC V4.1 User’s Manual is available online and as a downloadable PDF through the Web Controller Support Page described in Section 10.1. A PDF copy is also stored on the EWC V4.1 system. This embedded copy can be accessed through the Web-based UI without an Internet connection, provided the PC is connected to EWC V4.1.

Note: The embedded PDF manual is displayed by the PC’s Web browser or PDF viewer. It cannot be viewed on the HMI.

**_Procedure_**: 

1. Access EWC V4.1 through a Web browser on a PC.

2. Select the document menu button indicated by the arrow.

3. Select the About/License Terms submenu.

4. Select subpage 3, indicated by the red arrow in the following figure.

![Embedded ESPEC GL Controller Software, User's Manual](https://espec.com/ewcimg/gl/figures/2864348590-system-menu-p3-embedded-manual-001b.PNG)

The manual initially opens to its title page (callout No. 1). To navigate to a specific chapter or section, open the table of contents (callout No. 2) and select the desired entry.

# APPENDIX

## A.1 Program Creation Sheet 

Sometimes, it is helpful to construct a table to outline the steps of the program before entering them into the program editor (see Section 5.3). The following table illustrates an example how to prepare these steps. This program conducts *test* on temperature fluctuation.

| Step No. | Temp SP | Temp Mode |  Humi SP | Humid Mode |  Time (hr:min) | Refrig  |TS 1 | TS 2 | Counter Step | Counter Count | 
|----------|------|-----------|-------|-------|--------------|---------|-----|------|----|----| 
|1         | -30  | Soak Ctrl | 5 | Off   | 1:00:00      | Auto    |     |      |   | 0 |
|2         |  20  | Soak Ctrl | 5 | Off   | 1:00:00      | Auto    |     |      |   | 0 |
|3         |  55  | Soak Ctrl | 5 | Off   | 1:00:00      | Auto    |     |      |   | 0 |
|4         |  65  | Soak Ctrl | 5 | Off   | 1:00:00      | Auto    |     |      |   | 0 |
|5         |  180 | Soak Ctrl | 5 | Off   | 1:00:00      | Auto    |     |      |   | 0 |
|6         |  23  | On        | 5 | Off   | 1:00:00      | Auto    |     |      |   | 0 |

Here is another program that performs Low Humidity test. This program requires a chamber with humidity option. As illustrated in the following Table, deviation soak between plus and minus 10 have been utilized. Both temperature and humidity have been controlled via *soak*. Time signal TS 9 and TS 10 have been utilized. **_Note:_** TS 1 and 2 are generally the default time signals.

| Step No. | Temp Mode | Temp SP | Dev(+) | Dev(-) | Humi Mode | Humi SP | Duration | Refrig | TS9 | Ts10 | Counter Step | Counter Loop | 
|----------|-----------|---------|--------|--------|-----------|---------|---------|--------|------|------|-------------|--------------|
|1| Soak | 60 | 10 | -10 | Soak | 10  | 2:00|  Auto | On| On | | |
|2| Soak | 40| 10 | -10 | Soak | 15 |  2:00|  Auto | On| On | | |
|3| Soak | 20|  10 | -10 | Soak | 15 |  2:00|  Auto | On| On | | |
|4| Soak | 10| 10 | -10 | Soak | 15 |  2:00|  Auto | On| On | | |
|5| Soak | 40| 10 | -10 | Soak | 20 |   2:00|  Auto | On | On | || 
|6| Soak | 20| 10 | -10 | Soak | 30 |   2:00|  Auto | On| On | | |
|7| Soak | 40| 10 | -10 |  Soak | 40 |   2:00|  Auto | On| On | | |
|8| Soak | 10|  10 | -10 | Soak | 20 |  2:00|  Auto | On|  | | |
|9| Soak | 20|  10 | -10 | Soak | 30 | 2:00|  Auto | On|  | | |
|10| Soak | 10| 10 | -10 | Soak | 40 |   2:00|  Auto | On| | | |
|11| Soak | 40|  10 | -10 | Soak | 20 |  2:00|  Auto | On|  | | |
|12| Soak | 20| 10 | -10 | Soak | 45 |   2:00|  Auto | On|  | | |
|13| Soak | 10|10 | -10 |  Soak | 80 |  2:00|  Auto | On|  | | |


## A.2 Program Creation Sheet 

Copy and use the following programming table to prepare a program. 

| Step | Temp | Humi | Time | Soak | Refrig | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| |   |  |   |  |  |  |  |  |  |  |  |  |  |  |  |  | |
| |   |  |   |  |  |  |  |  |  |  |  |  |  |  |  |  | |
| |   |  |   |  |  |  |  |  |  |  |  |  |  |  |  |  | |
| |   |  |   |  |  |  |  |  |  |  |  |  |  |  |  |  | |
| |   |  |   |  |  |  |  |  |  |  |  |  |  |  |  |  | |
| |   |  |   |  |  |  |  |  |  |  |  |  |  |  |  |  | |
| |   |  |   |  |  |  |  |  |  |  |  |  |  |  |  |  | |
| |   |  |   |  |  |  |  |  |  |  |  |  |  |  |  |  | |
| |   |  |   |  |  |  |  |  |  |  |  |  |  |  |  |  | |
| |   |  |   |  |  |  |  |  |  |  |  |  |  |  |  |  | |
| |   |  |   |  |  |  |  |  |  |  |  |  |  |  |  |  | |

Programming optional features. 

<table>
  <tr>
    <th>Processing at End of Operation</th>
    <td>&#9744; Stop;   &#9744; Power OFF; &#9744; Hold Last Step. </br> &#9744; Constant Operation (No. 1)(No. 2)(No. 3) </br> &#9744; Operate Next Program No. ( ), Step ( ) </br> Example: &#9745; Stop </td>
  </tr>
  <tr>
    <th>Counter A</th>
    <td>Repeat Cycle: </br> Repeating Start Step ( ) Step ; Repeating End Step ( ) Step </td>
  </tr>
    <tr>
    <th>Counter B</th>
    <td>Repeat Cycle: </br> Repeating Start Step ( ) Step ; Repeating End Step ( ) Step </td>
  </tr>
    <tr>
    <th>Start Setting </br> (Ramp Operation)</th>
    <td>&#9744; Process Value </br> &#9744; Set Point (  &deg;C) (   %RH) </br> Example: &#9745; Ste Point (35&deg;C) (25%RH) </td>
  </tr>
</table> 

**_Note:_** GL Controller supports multiple counters which therefore will not be limited to just Counter A and Counter B. Each counter and its loop can be invoked by entering the loop number under the *Counter* column (refer to the first table in this Appendix) and then set the start step. Multiple counters can be created by manipulating the start/stop step. The following table illustrates how counters are manipulated in a program. 

| Step No. | Temp SP | Temp Mode |  Humi SP | Humid Mode |  Time (hr:min) | Refrig  |TS 1 | TS 2 | Counter Step | Counter Count | 
|----------|---------|-----------|-------|-------|--------------|---------|-----|------|----|----| 
|1         | -30     | Soak Ctrl | 5     | Off   | 1:00:00      | Auto    |     |      | 1  | 0  |
|2         |  20     | Soak Ctrl | 5     | Off   | 1:00:00      | Auto    |     |      | 1  | 0  |
|3         |  55     | Soak Ctrl | 5     | Off   | 1:00:00      | Auto    |     |      | 2  | 3  |
|4         |  65     | Soak Ctrl | 5     | Off   | 1:00:00      | Auto    |     |      | 3  | 2  |
|5         |  180    | Soak Ctrl | 5     | Off   | 1:00:00      | Auto    |     |      | 1  | 4  |
|6         |  23     | On        | 5     | Off   | 1:00:00      | Auto    |     |      | 4  | 4  |

The following figure depicts the loops created by the program in the above table. 

![Program with multiple looped counters](https://espec.com/ewcimg/gl/figures/3818980958-appdxa-2-3.PNG) 


## B.1 Specification of HMI (Touch Screen Display) 

| Item | Specification        | Application| 
|------|----------------------|---------|
| HMI / Display | 10.1-inch High Resolution Capacitive Touch Display </br> Display Panel: IPS </br> Resolution: 1280x800 pixels </br> View Angle: 178 &deg; </br> Hi-Fi Speakers: 8 Ohms 1 Watt </br> High brightness: 350 cd/m<sup>2</sup> </br> Refresh Rate: 60 Hz </br> Video Interface: HDMI </br> Touch Panel Interface: USB-C </br> Power Supply: Power Jack (DC 7.0V - 14.0V) |User Interface for GL Controller and Chamber Operation     |

## C.1 Specification of AAEON Up2Board 

The EWC V4.1 uses embedded computer hardware based on an x86-64 system board called the AAEON UP2 Board. The hardware runs Debian GNU/Linux as its operating system, which provides the platform for the EWC V4.1. The following figure shows a top view of the system board.

![Top view of the AAEON Up2Square Board](https://espec.com/ewcimg/gl/figures/3394677708-up2board.PNG)

The following hardware specifications are taken from the manufacturer/vendor website: The specs listed in the above table may be found here: [AEEON](https://www.aaeon.com/en/product/detail/iot-gateway-maker-boards-up-squared/specification).

| Component | Details |
|---------|--------------------|
| CPU  | Intel® Celeron® Processor N3350 |
| Graphics | Intel® HD Graphics |
| Memory | Up to 8GB onboard LPDDR4 |
| Storage | Up to 128GB onboard eMMC |
| I/O | HDMI 1.4b x 1; DP 1.2 x 1 |
| Camera | MIPI-CSI via 21 Pin FPC connector x 1; MIPI-CSI via 31 Pin FPC connector x 1 |
| USB | USB 2.0 x 2 (via 10 Pin Header x 1); USB 3.2 Gen 1 x 3 (Type-A); USB 3.2 Gen 1 OTG x 1 (Micro B) |
| Expansion | 40-pin GPIO x 1; Full-sized mPCIe x 1 (PCIe & SATA [x1], USB2.0 [x1]); M.2 2230 E-Key x 1 (PCIe [x1], USB2.0 [x1]); SATA III x 1; 60 Pin EXHAT x 1 |
| Display Interface | HDMI 1.4b x 1; DP 1.2 x 1; eDP 1.3 x 1|
| Ethernet | GbE x 2 (Realtek 8111H CG) |
|Security | fTPM|
| RTC | Yes |
| OS support | Windows® 10 IoT Enterprise LTSC 2021; Windows IoT Core Linux Ubuntu 20.04 LTS; Linux Yocto 3.1 | 
| Power | DC 5V / 4-6A |
| Dimension | 856 mm x 900 mm | 

For reference, the following figure depicts the Up2Board installed inside the electrical box of the test chamber. 

![AEEON Up2Board inside the electrical box of GL chamber](https://espec.com/ewcimg/gl/figures/4146339678-up2board-inst-002.jpg)

## D.1 FAQ

Answers to frequently asked questions (FAQ) are compiled, summarized and displayed in the following table. **_Note:_** As more FAQ and answers become available, they will be appended in the table for future release.

| No. | Question | Answer | Reference |
|---|-----------|------------|------|
| 1   |I want to change the buzzer operation in the event of the occurrence of an "alarm or warning." | ON/OFF switch can be controlled via [Setup] → [Configuration] → [Set Sound]. If the beep is turned off, alarm and warning are indicated only with red notifications on the HMI.  | 2.8 Setting the Alarm and Warning Buzzer |
| 2   | What should I do when a system abnormality has occurred? | Notify the sales representative or customer support for assistance. |     |  
| 3   | I want to turn off the HMI immediately. | To turn off the HMI immediately, select [Setup] → [Configuration] → [Display Setup], then select **Turn Off Display**. To turn it back on, tab your finger on the screen. | 7.9.1 Display Setup on HMI |
| 4   | I want to set the HMI in sleep mode. | Several options are available for setting the HMI in sleep mode. Select [Setup] → [Configuration] → [Display Setup], then select **HMI Screensaver timeout**. To turn it back on, tab your finger on the screen. | 7.9.1 Display Setup on HMI |
| 5   | "OFF" is displayed for a setup value. | When the equipment is stopped or the humidity control is set to OFF, "OFF" is displayed. | 2.3.3 Monitor     |
| 6   | "---" is displayed as the temperature (humidity) process value. | If the temperature (humidity) process value is abnormal or the humidity control is set to OFF, "---" is displayed. | 2.3.3 Monitor   |
| 7   | I want to change the refrigeration setup from Auto to Manual (arbitrary state). | Access [Set Mode], select a Constant setup, then apply refrigeration manual setting as needed. When you want to change the mode from Auto to Manual during operation, make the manual setting first. | 4.3 Refrigeration Setting |
| 8     | When is the setting of time enabled? | At the moment when the time signal is set, the contact output in question changes Contact rating: 250VAC, 5A |    |
| 9     | Is the trend graph data erased when the circuit breaker is turned off or when power failure occurs? | Data are stored in the non-volatile memory of the GL Controller System; they cannot not be erased by power failure or shutdown. | 4.9.7 Monitor: Trend; 4.9.8 Trend Graph Manipulation buttons |
| 10     | What is the ramp operation? | The ramp operation is to control the temperatures from the set point of the previous step to that of the present step at a certain ramp. | 5.3.1 Step-Wise Programming |
| 11 | What is the soak time control? | After the operation of the step is started, the equipment waits until the process value attains the attainment range of the set point, and then starts the counting of time. Thus, the soak time in the temperature set point is the same as the setup time. | 5.3.1 Step-Wise Programming |
| 12 | Can the soak time and ramp control be set simultaneously? | The ramp control and soak time cannot be set simultaneously. | 5.3.1 Step-Wise Programming |
| 13 | Can the program in operation be edited or saved? | During program execution, that program can be loaded into the program editor for editing, but the edited version cannot be saved back in the same slot that was loaded from for execution; it can however be saved in a different slot (and under a different name). | 5.6.4 Manipulating a Program during its Execution |
| 14 | Can the program in operation be deleted? | During program execution, that program cannot be deleted. | 5.6.4 Manipulating a Program during its Execution |
| 15 | Can the program contain loops (counters) to reduce the number of steps? | Program may contain multiple loops (i.e., counters) to repeat steps or groups of steps.|  5.3.1 Step-Wise programming; 5.3.6 Example 6: Setting Multiple Counters in a Program | 
| 16 | Can I connect my GL chamber to my main network and access it remotely? | Your GL chamber can join the main network using DHCP or static. The UI can be accessed via a Web browser. | 8 Network Setup & Remote Access | 
| 17 | Can I set my GL chamber to use a static IP address on the network? | Your GL chamber can use a static IP address on a static network | 8.5 Custom Static Network | 
| 18 | Can I access other GL chambers on the network? | Working with multiple GL chambers on the network, you can choose one GL controller (on the network) to monitor other GL chambers on the network. | 2.1 GL Controller Operation Options; 9 Network Monitor |
| 19 | When I issue set command to set a new temp value via TCP/IP communication, the system responds with PROTECT ON. | If remote TCP/IP communication was set to Monitor only, set command cannot be issued. Enable remote TCP/IP communication with Monitor and Control. | 2.10.1 Remote Communication Options; 6.5 Set Protection |
| 20 | How do I enter the password to log in on the HMI? | To enter the password to log in on the HMI, the floating input keyboard must be enabled via the system menu. | 2.6.3 How to Log in via HMI |
| 21 | What is the maximum number of test profiles (programs) can I store? | The controller manages program storage and limits the maximum number of programs it can hold. | 5.2.1 Program Storage Space |
| 22 | What is the maximum number of steps in each test profile? | The controller manages the maximum number of steps in each test profile. For the GL, each test profile can have a maximum number of 500 steps. | 5.2.1 Program Storage Space |
| 23 | How to determine what type of chamber we have? | The firmware page display information about the chamber and its controller type. | 10.1 EWC V4.1 and Chamber Information |