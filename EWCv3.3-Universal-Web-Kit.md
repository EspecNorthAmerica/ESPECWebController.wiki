[TOC]

# Purpose #

This document outlines the steps to configure the Universal Web Kit (U-Web kit) based on ESPEC Web Controller (EWC), Version 3, to connect to your existing chamber for control and instrumentation. EWC V3 is capable of communicating and controlling the following controllers: ESPEC P300, SCP220, ES102, Watlow F4 and F4T, Allen Bradley CompactLogix, ControlLogix and Micro8xx series.

Communication between EWC V3 and the existing chamber is accomplished via TCP/IP or USB-to-Serial interface. TCP/IP is the default communication protocol for Watlow F4T and HALT/HASS T-series chambers. Setup procedure for HALT/HASS T-series chambers is discussed in a separate document. The USB-to-Serial interface is for any chamber with ESPEC P300, SCP220, ES102 or Watlow F4.

The U-Web kit consists of the embedded computer in a black box, a DC power adapter, and an Ethernet cable and/or USB-to-Serial converter, as depicted in the following figure. In the setup process, the U-Web kit will be connected to your chamber using the TCP/IP or USB-to-Serial interface and the control PC via a DHCP or static network. The control PC will be used to access EWC via a Web browser to control and operate your chamber.

![The EWC U-Web kit](https://bitbucket.org/repo/kMrjrgg/images/2489991415-ewc-kit-ETH-serial-001a.PNG)


# 1 USB-to-Serial Connection

This section outlines the necessary steps to connect the U-Web kit to your chamber (equipped with P300, SCP220, ES102 or Watlow F4) using the USB-to-Serial adapter provided in the kit. 

## 1.1 U-Web and Chamber Setup

The setup involves four separate stages: (1) connecting the U-Web hardware (black box) to the chamber, (2) configuring the RS-232 communication protocol on the controller (Section 1.2), (3) configuring network connection (Section 3), (4) completing the Setup Wizard in the EWC software (Section 4).

1. Remove power to the chamber before servicing. 

2. Ensure that the U-Web box is also disconnected from the DC power. 

3. Connect the serial cable from the chamber to the USB-to-Serial interface, as depicted in the following figure. 

   ![Connecting ports](https://bitbucket.org/repo/87eopek/images/3278292493-ewc-chamber-serial-n-network-conenct-001c.PNG)

4. Plug the USB cable into an open USB port on the U-Web box (marked USB0), as depicted in the following diagram.

   ![USB-to-Serial connection between EWC and chamber](https://bitbucket.org/repo/87eopek/images/935341461-ewc-uweb-USB-to-Serial-001a.PNG)

5. Proceed to Section 1.2, 1.3, 1.4 or 1.5 that applies to the controller in your chamber.

## 1.2 P300 and RS-232 Configuration 

To establish communication between EWC and P300, the RS-232 interface must have the correct settings. Complete the following steps to configure the RS-232 communication on the P300 controller.

1.  Apply power to the chamber

2.  Press **Chamber Setup**

3.  Press **Configuration**

4.  Press **Set Communication**

5.  Press **Set RS-232C Interface** (option 2). Note: It may require enabling the RS-232C port via the **Service** menu option, if RS-232C communication port option does not appear on the <span>**<span>Set Communication</span>**</span> menu as depicted in Figure \[fig:p300a\].

    ![P300 RS-232C communication](https://bitbucket.org/repo/kMrjrgg/images/4185863315-p300-rs232-setting-001.PNG)

    1.  Press **Chamber Setup**

    2.  Press **Configuration**

    3.  Press **Service**, enter the password <span>**<span>335</span>**</span>, twice. Note: The first attempt results in “invalid password” or “entered password is incorrect.” Ignore the message and enter **335** again.

    4.  Press **System Configuration**

    5.  Press **Menu** (at the bottom)

    6.  Select the “OP 3” option.

    7.  Select the “RS-232C” button.

    8.  Set the “LAN” option to <span>**<span>ON</span>**</span>.

    9.  Press **Close** at the bottom of the screen; cycle power to the chamber.

    ![RS-232C COMM setting options on P300](https://bitbucket.org/repo/kMrjrgg/images/1916761563-p300-RS232-setting.png)

6.  Confirm that the RS-232C settings are exactly as depicted in Figure \[fig:p300b\].

7.  Press **Save**

8. Proceed to Section 3 to complete a network setup.

## 1.3 SCP220 and RS-232 Configuration 

To establish communication between EWC and SCP220, the RS-232 interface must have the correct settings. Complete the following steps to configure the RS-232 communication and Time Signals on the SCP220 controller.

### **<span>RS-232C Settings</span>**

1.  Apply power to the chamber

2.  Press **Chamber Setup**

3.  Press **Configuration**

4.  Press **Communication Setup** (option 1)

5.  Press **RS-232C Setup**

6.  Set Delimiters CR and LF to On; Transmission rate to 9600; Parity to none; Data bits to 8bit; Stop bits to 1bit; Protocol to STND. Refer to the following figure for detail.

    ![SCP-220 RS-232 setting](https://bitbucket.org/repo/kMrjrgg/images/3636542381-scp220-rs232-setup-001.PNG)

7.  Press **Prev. Screen** to save setting and return to the Main Menu.

### **<span>Time Signals Settings</span>**

1.  Apply power to the chamber

2.  Press **Chamber Setup**

3.  Press **Configuration**

4.  Press **Service** (option 11)

5.  Enter password: 3132

6.  Press **System Configuration** (option 1)

7.  Press **Time Signals** (option 7)

8.  Confirm that all Time Signals are turned on as depicted in the following figure. If number 9, 11 and 12 are not assigned to Time Signal #, leave settings on to keep current chamber operation.

    ![SCP-220 Time Signals setting](https://bitbucket.org/repo/kMrjrgg/images/2354567146-scp220-image-002.PNG)

9.  Press **Prev. Screen** to save setting and return to the Main Menu.

10. Proceed to Section 3 to complete a network setup.

## 1.4 ES102 and RS-232 Configuration

The RS-232 communication setting on ES102 uses the same baud rate as that in SCP220 controller, which is 9600. Refer to the ES102 Operations manual for detail. Proceed with the following steps to confirm the settings:

1.  Apply power to the chamber

2.  Press **SET** on the panel repeatedly until SYSTEM is lid in green and
    <span>**<span>USEr Con</span>**</span> is displayed on the HMI panel.

3.  Press **NEXT** twice to confirm the display: <span>**<span>SPEd 96</span>**</span>.

4.  Press **NEXT** again to confirm the display: <span>**<span>STop 1</span>**</span>.

5.  Press **NEXT** again to confirm the display: <span>**<span>dAtA 8</span>**</span>.

6.  Press **NEXT** again to confirm the display: <span>**<span>PrtY non</span>**</span>.

7.  Press **NEXT** again to confirm the display: <span>**<span>dEL CL</span>**</span>.

8.  Press **NEXT**again to return to the SYSTEM menu.

9.  Press **SET** several times until it returns to the MONITOR menu.

10. Proceed to Section 3 to complete a network setup.


## 1.5 Watlow F4 and RS-232 Configuration

The RS-232 communication setting on F4 uses the same baud rate as that in SCP220 controller, which 9600. Refer to Watlow F4 Operations manual for detail on the serial communication setting. 

Proceed to Section 3 to complete a network setup.

# 2 TCP/IP Connection

TCP/IP is the default communication interface between EWC and your chamber with F4T. The setup involves four separate stages: (1) connecting the U-Web hardware (black box) to the chamber (Section 2.1), (2) configuring the TCP/IP static network on the F4T (Section 2.2), (3) configuring network connection (Section 3), (4) completing the Setup Wizard in the EWC software (Section 4).

## 2.1 EWC U-Web and F4T/Chamber Setup

Complete the following steps to connect the EWC U-Web hardware (black box) to your chamber/F4T. 

1. Remove power to the chamber before servicing. 

2. Ensure that the EWC U-Web box is disconnected from the DC power. 

3. Plug the Ethernet cable (supplied with the kit) into the Ethernet port on your chamber (marked ETH-1), as depicted in the following figure.

   ![Chamber and Web Controller Ethernet ports](https://bitbucket.org/repo/87eopek/images/321577434-ewc-chamber-ETH0-ETH1-network-001a.PNG)

4. Plug the other end of the Ethernet cable into the Ethernet port on the EWC U-Web box (marked ETH-1), as depicted in the following diagram by matching the marked ports depicted in the above figure. 

   ![Ethernet connection between Chamber and EWC](https://bitbucket.org/repo/87eopek/images/1722595528-uweb-f4t-connect-001a.PNG)

5. Proceed to Section 2.2 to configure the internal network on the F4T. 

## 2.2 TCP/IP Settings on F4T 

Apply the following procedure to configure the F4T to use a static IP address to set up a special internal network between EWC U-Web and the chamber/F4T.

1.  Apply power to the chamber/F4T

2.  Press the **Menu** button on F4T to access its Main Menu.

3.  From the Main Menu, press **Settings**

4.  Press **Network**

5.  Press **Ethernet** to access IP Address Block, as depicted in the following figure.

    ![Accessing IP Address Mode](https://bitbucket.org/repo/87eopek/images/1469209763-fig4.png)

6.  Press **DHCP**  in the IP Address Mode (depicted the above figure).

7.  On the pop-up window, as depicted in the following figure, press **Fixed** to set the IP Address Mode from DHCP to Fixed. 

    ![Setting a static IP address](https://bitbucket.org/repo/87eopek/images/4251131854-fig5.png)

8.  Swipe the screen upward to get to the IP Fixed Address block and enter the following numbers in Part 1-4, as depicted in the following figure.

    -   Part 1: 10
    -   Part 2: 30
    -   Part 3: 200
    -   Part 4: 242
    
    ![Setting fixed IP address for F4T](https://bitbucket.org/repo/87eopek/images/3865332088-fig7.png)

9.  Swipe the screen upward to get to the IP Fixed Subnet block and enter the following numbers in Part 1-4, as depicted in the following figure.

    -   Part 1: 255
    -   Part 2: 255
    -   Part 3: 255
    -   Part 4: 240

     ![Setting fixed subnet block](https://bitbucket.org/repo/87eopek/images/970859933-fig8.png)

10.  Swipe the screen upward to get to the IP Fixed Gateway block and enter the following numbers in Part 1-4, as depicted in the following figure.

     -  Part 1: 10
     -  Part 2: 30
     -  Part 3: 200
     -  Part 4: 216
    
       ![Setting fixed gateway values](https://bitbucket.org/repo/87eopek/images/3194851381-fig9.png)

12.  Swipe the screen upward to the Modbus configuration section and set parameters as shown in the following figure.

     ![Modbus setting on F4T](https://bitbucket.org/repo/87eopek/images/350460208-fig10-modbus-001.PNG)

13.  Press **Save** to save the settings.

14.  Press **Done** to exit the network configuration and return to the Main Menu.

15.  Reboot the F4T to ensure the new settings are applied. <span>*<span>This power cycling allows the F4T to broadcast its new IP address to be picked up by EWC V3.</span>*</span>

16. Proceed to Section 3 to complete a network setup. 


# 3 EWC U-Web and Network Setup 

EWC U-Web can be set up to operate on a DHCP or static network. Apply one of the following procedures to configure your system.   

## 3.1 Static Network

This section outlines the steps to set up a Class C static network between EWC and your PC. This setup affords the benefit that EWC does not have to be part of a network. A PC directly connected to the EWC U-web can access EWC directly to control and operate the chamber.

### 3.1.1 EWC U-Web and Network Setup

Complete the following steps to set up a static network between the EWC U-Web and your PC. 

1. Chamber/controller may still remain on from Section 1 or Section 2. Ensure that power is applied to the chamber/controller.

2. Plug the Ethernet cable (supplied in the kit) to the Ethernet port on the EWC U-Web box (marked ETH-0), as depicted in the following diagram.

    ![Static network connection using ETH-0](https://bitbucket.org/repo/87eopek/images/1868170335-uweb-f4t-static-network-002a.PNG)

3. Plug the other end of the Ethernet cable (from ETH-0) directly into the Ethernet port on your PC (marked ETH-A). This connection establishes a direct communication between EWC and your PC. Note: Modern devices can connect directly to each other with a standard CAT 5/6 cable without the need for a cross-over cable.

    - **USB-to-Serial**: The complete setup with static network and serial communication is depicted in the following diagram. 

    ![Complete chamber/EWC and network setup](https://bitbucket.org/repo/87eopek/images/1874630894-ewc-chamber-serial-n-static-network-connect-001a.PNG)

    - **TCP/IP**: The complete setup with static network and TCP/IP communication is depicted in the following diagram. 

    ![Complete static network setup between Chamber, EWC and PC](https://bitbucket.org/repo/87eopek/images/2616487936-uweb-f4t-static-network-001a.PNG)

4. Plug the barrel jack from the DC power adapter (supplied with the EWC kit) into the EWC black box labeled <span>**<span>Power</span>**</span> to boot EWC. Boot process will complete within 2-3 minutes.

5. Proceed to Section 3.1.2 to configure a static IP address on your PC. 

### 3.1.2 Static IP on your PC

EWC is preconfigured to use a Class C static network protocol with the following settings:

         IP Address:  192.168.0.83     (called fallback static IP) 
         Subnet Mask: 255.255.255.0
         Gateway:     192.168.0.1

This protocol occurs when EWC is connected directly to a computer or a network hub without DHCP service. 

In order for the PC to communicate with EWC, it must also use a Class C static network protocol configured as follows:

         IP Address:           192.168.0.84  (recommended IP)
         Subnet Mask:          255.255.255.0
         Gateway:              192.168.0.1
         Preferred DNS server: 8.8.8.8
         Alternate DNS server: 8.8.4.4

Complete the following steps on MS Windows 8/10/11:

1.  Hold down the **Windows** key and press **R** to launch the Run
    Command dialog box.

2.  Enter **ncpa.cpl** into the Open box field and press **Enter** or
    click .

3.  Point and Right-Click the “Local Area Connection” icon, then click
    Properties from the drop-down menu (see the following figure). Verify that the correct Ethernet
    port is selected, if your PC has multiple ports.

    ![Selecting the right Local Area Connection](https://bitbucket.org/repo/kMrjrgg/images/3727941470-580270257-static-cfg-1a.PNG)

4.  In the “Local Area Connection Properties” window, confirm or place
    the check mark in front of “Internet Protocol Version
    4 (TCP/IPv4)”(see Figure below).

5.  Click to highlight “Internet Protocol Version 4 (TCP/IPv4)” and then
    click Properties in the lower-right corner.

    ![Setting TCP/IPv4 properties](https://bitbucket.org/repo/kMrjrgg/images/569839155-926576811-static-cfg-2a.PNG)

6.  In the “Internet Protocol Version (TCP/IPv4) Properties” window,
    turn on the radio button for “Use the following IP address:” and
    enter these settings (see Figure below for detail):

               IP Address:  192.168.0.84
               Subnet Mask: 255.255.255.0
               Gateway:     192.168.0.1
          

7.  In the “Use the following DNS server addresses:” section, enter the
    following settings (see Figure below):

               Preferred DNS server: 8.8.8.8
               Alternate DNS server: 8.8.4.4
          
    ![The complete static IP config on the TCP/IPv4
    connection](https://bitbucket.org/repo/kMrjrgg/images/2598798739-2137401444-static-cfg-3a.PNG)

8.  Turn on “Validate settings upon exit” with a check mark and click
    OK.

9.  Click OK to close “Local Area Connection Properties” window.

10. Close out the Network Connections window.

11. Open a Web browser and navigate to:
    <span><http://192.168.0.83/></span> to access EWC.

12. The user interface of EWC appears in the Web browser as depicted
    in the following figure.

    ![Login prompt in the Setup Wizard page](https://bitbucket.org/repo/kMrjrgg/images/531833885-ewc-p300-login-001.PNG)

13. Proceed to Section 4 to complete the initial setup of EWC and begin operating your chamber. 


## 3.2 DHCP Network 

This setup affords the benefit that EWC U-Web can be accessed from any computer on the network to control and operate the chamber. Complete the following steps to connect EWC U-Web to your DHCP network. 

1. Chamber/controller may still remain on from Section 1 or Section 2. Ensure that power is applied to the chamber/controller.

2. Plug the Ethernet cable (supplied in the kit) to the Ethernet port on the EWC U-Web box (marked ETH-0), as depicted in the following diagram.

    ![DHCP network diagram for EWC](https://bitbucket.org/repo/87eopek/images/3685665631-uweb-dhcp-network-001a.PNG)

3. Plug the other end of the Ethernet cable (from ETH-0) into an open port on the main network router, as depicted in the following figure. This Ethernet cable can be plugged directly into the Ethernet port on a PC (marked ETH-A) for a direct communication via a static network protocol.

    - **USB-to-Serial**: The complete setup with DHCP network and serial communication is depicted in the following diagram. 
    
    ![Complete chamber/EWC USB-to-Serial connection and network setting](https://bitbucket.org/repo/87eopek/images/3305610641-ewc-chamber-serial-n-network-connect-003a.PNG)

    - **TCP/IP**: The complete setup with DHCP network and TCP/IP communication is depicted in the following diagram. 

    ![Complete chamber/EWC TCP/IP connection and network setting](https://bitbucket.org/repo/87eopek/images/1029428674-uweb-kit-network-002a.PNG)

4. Plug the barrel jack from the DC power adapter (supplied with the EWC kit) into the EWC black box labeled <span>**<span>Power</span>**</span> to boot EWC. Boot process will complete within 2-3 minutes.

5.  Launch a Web browser on the control PC (or any PC on the network) and navigate to <span><http://especSN#.local/></span> to access EWC, where SN\# is the chamber serial number (see the following figure).

    ![Serial number of the chamber](https://bitbucket.org/repo/kMrjrgg/images/3615624186-791792137-serial-tag-002.PNG)

    Example: <span><http://espec1700015835.local/></span>

    If access fails, try the default hostname: <span><http://espec-default.local//></span>
    
    

6. The user interface of EWC appears in the Web browser, as depicted in the following figure.

    ![Login prompt in the Setup Wizard page.](https://bitbucket.org/repo/kMrjrgg/images/1481983447-tseries-touchscreen-login-001wiki.PNG)

7. Proceed to Section 4 to complete the initial setup of EWC and begin operating your chamber.

# 4 EWC Initial Setup: First-Time Use

When EWC is powered on for the first time, it presents a Setup Wizard for post installation that includes e-mail alert and/or password recovery, password reset and network settings.

**IMPORTANT NOTE**: If you click **SKIP** on any of the following
**Setup Wizard** pages, they will reappear every time you restart and
log into EWC.

## 4.1 Login

A log-in screen is depicted in the following figure. If an error in red appears in the background, chamber interface has not been set up properly. Section 4.3 on Chamber Configuration and Confirmation will go over the setup
procedure.

Enter username and password:

       username: admin
       password: admin 

and click to log in.

![Login prompt in the Setup Wizard page](https://bitbucket.org/repo/kMrjrgg/images/531833885-ewc-p300-login-001.PNG)

## 4.2 Terms of Service

Apply the scroll bar to read through the **Terms of Service**, then click to accept the terms.

![Terms of service and
agreement](https://bitbucket.org/repo/kMrjrgg/images/1047029204-2702957807-terms-of-service.png)

![Accepting the Terms of
service](https://bitbucket.org/repo/kMrjrgg/images/4013504997-2867914027-terms-of-service2.png)

## 4.3 Chamber Configuration and Confirmation

Chamber configuration status may display communication error in the <span>**<span>Email settings</span>**</span> page as shown in the following figure. If the <span>**<span>Email settings</span>**</span> page displays the chamber status without any errors, proceed to the next section. Otherwise, click the button to return to the <span>**<span>Chamber Setup</span>**</span> page to confirm or reconnect the chamber with the correct model, type and options. Proceed to configure the chamber interface with the following steps using the following figure as a reference. Example is shown for a Mechanical HALT chamber with P300.

![Chamber communication error](https://bitbucket.org/repo/kMrjrgg/images/980430854-ewc-p300-initial-setup-error-001.PNG)

1.  Confirm or select <span>**<span>EQ: Mechanical HALT
    Chamber</span>**</span> under the Chamber Category.

2.  Select Model/Type as shown. Refer to your chamber operation manual
    for this information.

3.  Verify and confirm that the interface type is
    <span>**<span>Serial</span>**</span> with baud rate 19200. Serial
    port should be .

4.  Under the <span>**<span>Optional Features</span>**</span> column,
    check any box that applies to your chamber.

5.  Click ACCEPT to apply the settings.

6.  Click APPLY DEFAULTS in the pop-up window.

![Selecting the correct chamber type and optional
features](https://bitbucket.org/repo/kMrjrgg/images/947105813-ewc-p300-initial-setup-halt-001a.PNG)

Once chamber connection has been established, the Setup Wizard returns (i.e., forwards) to the <span>**<span>Email Setting</span>**</span> page as depicted in following figure.

## 4.4 Email Settings

For a standalone system, this setup page can be left with its default setting. Click in Figure \[email-setting\] to continue.

For a networked system, and if this system has access to the Internet, alert e-mail and account recovery
e-mail can be configured at this time. However, these settings can be configured later using the **Settings** menu. This setup page can be left with its default setting. Click ACCEPT in the Figure to continue.

![E-mail alert and password recovery settings](https://bitbucket.org/repo/kMrjrgg/images/1374011531-ewc-p300-initial-setup-halt-001c.PNG)

## 4.5 User Settings

It is imperative that the admin password be changed to something secure to protect both your chamber and EWC. The following figure presents a first chance to reset the admin password.

1.  Enter current password: **admin**

2.  Enter new password twice.

3.  Click ACCEPT.

![Changing the administrator’s password](https://bitbucket.org/repo/kMrjrgg/images/1458439307-ewc-p300-admin-passwd-001.PNG)

**NOTE**: An error message, as depicted in Figure below, will be displayed if the admin password has not been reset. You can still use the factory password but you will put your system at high risks of security breach. This admin password can be reset later via the <span>**<span>Settings</span>**</span> menu.

![Error message for skipping admin password](https://bitbucket.org/repo/kMrjrgg/images/2564475439-ewc-p300-no-passwd-set-error-001.PNG)

## 4.6 Network Settings

The Network Settings page displays hostname and network protocol (DHCP or static) and fallback static IP settings assigned to the ETH-0 port of EWC (called eth0), as depicted in the following figure.

![Network Settings page displaying network information](https://bitbucket.org/repo/kMrjrgg/images/1565088745-ewc-p300-network-setting-001.PNG)

The DHCP box is checked by default such that EWC is ready to use DHCP when it detects one. The IP address leased by a DHCP server to EWC can be found under the Network Settings submenu (under <span>**<span>Settings</span>**</span> in the menu bar). If DHCP is not detected (or not available), EWC uses its fallback static IP address (192.168.0.83) as shown in \[network-info\]. The DHCP box is still checked when EWC uses its fallback static IP settings.

1.  Click to continue.

2.  The Setup Wizard is complete. EWC now displays its home page in **Overview** mode and is ready for chamber operation. <span>**<span>Single-User or Multi-User:</span>**</span>

1.  If multiple operators need to control and operate the chamber, they each should have a separate account on the system. Consult our ESPEC Web Controller User’s Manual which can be found in Section 5 for detail on how to create different accounts and privileges for these operators.

    Users may begin to log into EWC to operate the chamber as soon as their account has been created.

2.  If this is a single-user system, EWC is now ready for operation. Refer to Section 5 for detail on how to access the online wiki manual or the embedded PDF manual under the <span>**<span>About</span>**</span> menu.

# 5 Custom Static Network Setting

A static network other than a Class C type can be set on EWC. The configuration of such static network can be done by using either static or DHCP in Section 3 as a starting point. If your IT requires that each device on the main network must use a static IP address (even on DHCP network), the best approach would be to start from Section 3.

Complete the following steps:

1.  Obtain the complete IP information from your IT. Refer to following figure as a example.

2.  Log in as admin.

3.  Click Settings (in the menu bar).

4.  Click Network Settings (in the submenu bar).

5.  Uncheck the DHCP box.

6.  Edit the IP address field (replacing 192.168.0.83 with a new value). Refer to Figure below as an example.

7.  Enter the appropriate values for Net Mask, Gateway, DNS1 and DNS2.

8.  Click Save in upper-right corner.

9.  Open a new Web browser and navigate to EWC with the new IP address.

![Example of a static network configuration](https://bitbucket.org/repo/kMrjrgg/images/1592769248-ewc-p300-static-network-001.PNG)

<span>**<span>Warning!</span>**</span> To revert EWC to use DHCP protocol and its preconfigured static network setting, you must check the DHCP box and also enter <span>[192.168.0.83](192.168.0.83)</span> in the IP address field (and save the settings) before you reboot and connect EWC back to a DHCP or Class C static network. If you failed to
apply these settings, EWC will still be using the custom static IP address as its fallback static network protocol.

# 6 User Manual

The Operation Manual for ESPEC Web Controller is available in two formats, embedded PDF and online wiki.

1.  **Embedded PDF**: The embedded PDF is accessible from the MANUAL tab under the **About** menu, as depicted in the following figure. To view the PDF manual, access the buttons according to the numbered labels in the figure.

    ![The Manual](https://bitbucket.org/repo/kMrjrgg/images/2107944248-manual-001a.PNG)

2.  <span>**<span>Online Wiki:</span>**</span> The EWC online wiki manual is freely available and accessible at:

    -   Chamber w/ F4T:
        <span><https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-F4T-manual></span>

    -   Chamber w/ F4T (touchscreen):
        <span><https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-F4T-MIMO-manual></span>

    -   Chamber w/ F4:
        <span><https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-F4-manual></span>

    -   Chamber w/ ES102:
        <span><https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-ES102-manual></span>

    -   Chamber w/ SCP220:
        <span><https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-SCP220-manual></span>

    -   Chamber w/ P300:
        <span><https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-P300-manual></span>