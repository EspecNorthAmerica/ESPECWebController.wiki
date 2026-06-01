This guide provides instructions for installing, configuring, and using Termite to communicate with and control ESPEC chambers equipped with GL, P300, SCP220, and ES102 controllers via an RS-232C serial connection on MS Windows. Termite is free software that may be used for both personal and commercial applications. For illustration purposes, the communication setup uses ESPEC P300 controller connected to a ChipiX USB-to-RS232 converter and a straight-through cable, as depicted in the figure below. 

![USB-to-RS232 and straight-through serial cable](https://espec.com/ewcimg/remote-comm/figures/usb-to-rs232c.jpg)

# 1 Download and Install Termite 

The following procedure outlines the steps to download and install Termite on your PC or execute it from the download folder. 

**_Procedure_**: 

1. Open a web browser.
2. Go to the official CompuPhase Termite webpage: 

   <https://www.compuphase.com/software_termite.htm>

3. Under Downloads & license, select one of the following:
   - Termite version 3.4 – complete setup (recommended). **_Note:_** To install on your PC, select this one.
   - Termite version 3.4 (program only). **_Note:_** Termite does not require installation; you can simply execute and use it from within the folder. Although, it is more convenient to install it on your PC (first option), in case the download folder is accidentally removed.

4. Download the file. **_Note:_** As of this writing, Termite Version 3.4 was the latest available release; newer versions may be downloaded if released.

5. If you downloaded the **complete setup**:
   - Double-click the downloaded .exe file.
   - Follow the installation prompts.
   - Accept the default installation settings unless changes are required.

6. If you downloaded the **program only** ZIP archive:
   - Right-click the ZIP file and select Extract All.
   - Open the extracted folder.
   - Double-click Termite.exe to launch the program.
   - No installation is required.

# 2 Determine Communications Port on Host OS 

To determine which communications port (COM port number) the host operating system (OS) assigns to the RS-232-to-USB adapter, use the Windows Command Prompt or PowerShell with the **chgport** command. This command simply lists the COM port(s) being assigned to each device currently connected to the system. The **mode** command may be used to list the connection parameters available to each device. 

**_Procedure_**: 

1.  On Windows 10/11, enter "cmd" in the Search bar and press Enter; on Windows 8, press the Windows key and type "cmd" and press Enter.

2.  At the command prompt, issue: ```chgport``` and study the list in the output. The following figure shows the first output with COM3.  

3.  Plug in your RS232-to-USB adapter, then issue ```chgport``` again and study the new list in the output. A new COM? (where ? is the new number) in the output is the one assigned to the RS232-to-USB adapter. The following figure shows the second output with COM4 added to the list, which is assigned to my RS232-to-USB adapter. This COM4 will be used in the Termite setting (in the following section).

    ![List of COM's assigned by the host OS](https://espec.com/ewcimg/remote-comm/figures/chgport_COM4.PNG)

# 3 Launch Termite and Configure its Settings 

The COM port number identified in the previous section will be used in the Termite serial port settings. Other communication parameters can be configured as required.

**_Procedure_**: 

1.  Launch Termite. Its UI is depicted as follows:

    ![Termite User Interface and
        Settings](https://espec.com/ewcimg/remote-comm/figures/termite-000a.PNG)

2.  Click the Settings button to open the Serial Port Settings dialog box (see the arrow in the figure below). Select the COM port number identified in the previous section. In this example, COM4 is used. Configure the **Baud rate**, **Data bits**, **Stop bits**, **Parity**, **Flow control** and **Forward** as shown in the figure. Under the **Transmitted Text** section, make sure **Append CR-LF** is selected. For best results, configure all settings exactly as depicted in the figure. **_Note:_** This example uses "no handshake" communication; therefore, "none" is selected for **Flow Control**. If hardware flow control is required, select RTS/CTS.

    ![Configure proper settings on Termite for RS232
        communication](https://espec.com/ewcimg/remote-comm/figures/termite-001b-cfg.PNG)

3.  Click **OK** (see arrow) 

# 4 Issue Commands on Termite 

The command prompt at the bottom of the Termite UI is used to send commands to the controller. Responses returned by the controller are displayed in the main buffer at the top (see figure below). 

![Termite command-respose buffer](https://espec.com/ewcimg/remote-comm/figures/termite-UI-001.PNG)

**_Procedure_**: 

1.  Enter command: To read the chamber's ROM information, enter the command ROM? and press Enter. The following figures illustrate how to enter the command and how the chamber's response is displayed in the terminal window.

    ![ROM? is entered but not yet issued to the device](https://espec.com/ewcimg/remote-comm/figures/termite-cmd-001.PNG)

    ![Main buffer now displays both the command (ROM?) and response from the device](https://espec.com/ewcimg/remote-comm/figures/termite-cmd-001-rom.PNG)

    

2.  Commands may be entered using either lowercase or uppercase letters. The following figures show how to read the chamber temperature, vibration and operating mode.

    ![ROM? and TEMP? commands have been issued, vib? is next to be issued](https://espec.com/ewcimg/remote-comm/figures/termite-cmd-003-vib.PNG)

    ![Four commands have been issued and responded by the device](https://espec.com/ewcimg/remote-comm/figures/termite-cmd-004-mode.PNG)

    Refer to the P300 Communications Manual for details on interpreting the chamber's response and how to issue other commands.