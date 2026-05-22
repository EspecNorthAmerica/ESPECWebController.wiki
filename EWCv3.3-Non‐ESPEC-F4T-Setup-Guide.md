[TOC]

# Purpose #

This document outlines the steps to configure ESPEC Web Controller (EWC) to connect to a non-ESPEC chamber with F4T for control and instrumentation. TCP/IP is the default communication interface between EWC and the F4T. A USB-to-Serial interface is available as an option if a communication module is installed in the F4T.  EWC is shipped already configured to use TCP/IP for communication with the F4T. 

EWC is an embedded computer with two dedicated Ethernet ports, labeled as ETH-0 and ETH-1, each with specific assigned function (see diagram in the following section). ETH-0 is for joining EWC to the main network; ETH-1 is for internal network communication between EWC and F4T. A PC will be used to access EWC via a Web browser to control and operate the chamber.

# 1 EWC Installation and TCP/IP Connection 

EWC was shipped barebone (see diagram below) to be installed in the chamber electrical box (Ebox). 

![EWC Hardware (Up2Board)](https://bitbucket.org/repo/kMrjrgg/images/255301231-f4t_io-001.PNG)

Proceed to install EWC in the Ebox and leave the barrel jack (power cable) unplugged. 

## 1.1 TCP/IP Settings on F4T 

Complete the following steps to set up a static network protocol on the F4T.

1.  Set the main power breaker in the ON position. NOTE: This only supplies power to the chamber and F4T. The barrel jack is still unplugged on the EWC. 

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

11.  Swipe the screen upward to the Modbus configuration section and set parameters as shown in the following figure.

     ![Modbus setting on F4T](https://bitbucket.org/repo/87eopek/images/350460208-fig10-modbus-001.PNG)

12.  Press **Save** to save the settings.

13.  Press **Done** to exit the network configuration and return to the Main Menu.

14.  Reboot the F4T to ensure the new settings are applied. <span>*<span>This power cycling allows the F4T to broadcast its new IP address to be picked up by EWC V3.</span>*</span>

15.  Proceed to Section 1.2 to complete the network connection between EWC and F4T. 


## 1.2 Internal Network Connection: EWC and F4T

Complete the following steps to establish an internal network between EWC and F4T. 

1. Set the main power breaker in the OFF position before servicing. 

2. Plug the barrel jack (power cable) into the EWC power port (see diagram below). 

3. Plug the Ethernet cable into the F4T TCP/IP port. Plug the other end of the cable into the ETH-1 port of EWC (see diagram below). 


   ![ChamberF4T and EWC Ethernet ports](https://bitbucket.org/repo/kMrjrgg/images/1106604957-f4t-ewc-001.PNG)

4. Proceed to Section 2 to complete the network setup. 

# 2 EWC and Network Setup 

EWC can be set up to operate on a DHCP or static network. EWC is shipped configured using DHCP for its network connection. 

1. For DHCP setup, proceed to Section 2.1. Recommended for initial setup.
2. For static setup, proceed to Section 2.2. 

## 2.1 DHCP Network 

This setup affords the benefit that EWC can be accessed from any computer on the network to control and operate the chamber by an authorized user. Complete the following steps to connect EWC to your DHCP network. 

1. Confirm that the main power breaker is still in the OFF position (from Section 1.2).

2. Plug the Ethernet cable to the ETH-0 port of EWC (see diagram below).

    ![DHCP network diagram for EWC](https://bitbucket.org/repo/kMrjrgg/images/1096254252-network-diagram-003b.PNG)

3. Plug the other end of the Ethernet cable into an open port on the main network router. Refer to the following diagram for a complete network setup.  

    ![Complete chamber/EWC TCP/IP connection and network setting](https://bitbucket.org/repo/kMrjrgg/images/3544005278-network-setup-002a.PNG)

4. Set the main power breaker in the ON pisition. Chamber/F4T will power on and EWC will also boot. Boot process of EWC will complete within 2-3 minutes.

5.  Launch a Web browser on the control PC (see diagram above) and navigate to <span><http://especSN#.local/></span> to access EWC, where SN\# is the chamber serial number found on the **Start here...** sheet included in the shipment. 

    Example: <span><http://espec06TC124948.local/></span>

    If access fails, try the default hostname: <span><http://espec-default.local/></span>
    
    If access still fails, contact Customer Service. 
    
6. The user interface of EWC appears in the Web browser, as depicted in the following figure.

    ![Login prompt in the Setup Wizard page.](https://bitbucket.org/repo/kMrjrgg/images/235085038-ewc-login-000.PNG)

7. Proceed to Section 3 to complete the initial setup of EWC and begin operating your chamber.

## 2.2 Static Network

There are two types of static network setup: (1) Static network configured by your IT, (2) static network for a direct connect between EWC and a PC. Option (2) is not really a static network setting per se; EWC simply uses its default fallback IP address (192.168.0.83) based on Class C network protocol. If you prefer to use (or your IT requires) a static IP address for EWC, refer to Section 4. 

This section outlines the steps in option (2) to set up a Class C static network between EWC and your PC. This setup affords the benefit that EWC does not have to be part of a network. A PC directly connected to the EWC can access EWC directly to control and operate the chamber. 

### 2.2.1 EWC and Network Setup

Complete the following steps to set up a static network between EWC and your PC. 

1. Set the main power breaker in the OFF position.

2. Plug the Ethernet cable to the ETH-0 port of EWC (see diagram below).

    ![Static network connection using ETH-0](https://bitbucket.org/repo/kMrjrgg/images/1383622052-network-daagram-003a.PNG)

3. Plug the other end of the Ethernet cable (from ETH-0) directly into the Ethernet port on your PC (marked ETH-A). This connection establishes a direct communication between EWC and your PC. Note: Modern devices can connect directly to each other with a standard CAT 5/6 cable without the need for a cross-over cable.

    ![Complete static network setup between Chamber, EWC and PC](https://bitbucket.org/repo/kMrjrgg/images/2425387232-network-diagram-003aa.PNG)

4. Apply main power to the chamber. Boot process of EWC will complete within 2-3 minutes.

5. Proceed to Section 2.2.2 to configure a static IP address on your PC in order to access EWC. 

### 2.2.2 Static IP on your PC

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

    ![Login prompt in the Setup Wizard page](https://bitbucket.org/repo/kMrjrgg/images/235085038-ewc-login-000.PNG)


13. Proceed to Section 3 to complete the initial setup of EWC and begin operating your chamber. 


# 3 EWC Initial Setup: First-Time Use

When EWC is powered on for the first time, it presents a Setup Wizard for post installation that includes e-mail alert and/or password recovery, password reset and network settings.

**IMPORTANT NOTE**: If you click **SKIP** on any of the following
**Setup Wizard** pages, they will reappear every time you restart and
log into EWC.

## 3.1 Login

Enter username and password:

       username: admin
       password: admin 

and click ACCEPT  to log in.

![Login prompt in the Setup Wizard page](https://bitbucket.org/repo/kMrjrgg/images/235085038-ewc-login-000.PNG)

## 3.2 Terms of Service

Apply the scroll bar to read through the **Terms of Service**, then click to accept the terms.

![Terms of service and
agreement](https://bitbucket.org/repo/kMrjrgg/images/1047029204-2702957807-terms-of-service.png)

![Accepting the Terms of
service](https://bitbucket.org/repo/kMrjrgg/images/4013504997-2867914027-terms-of-service2.png)

## 3.3 Email Settings

Scroll down the page and enter your email address in the **Account Recovery E-Mail** field to help recover the Admin password on EWC. Click ACCEPT in the Figure to continue.

![E-mail alert and password recovery settings](https://bitbucket.org/repo/kMrjrgg/images/3164147839-email-setting-001.PNG)

For a standalone system, this setup page can be left with its default setting. Click in Figure \[email-setting\] to continue.

## 3.4 User Settings

It is imperative that the admin password be changed to something secure to protect both your chamber and EWC. The following figure presents a first chance to reset the admin password.

1.  Enter current password: **admin**

2.  Enter new password twice.

3.  Click ACCEPT.

![Changing the administrator’s password](https://bitbucket.org/repo/kMrjrgg/images/3669289611-password-001.PNG)

**NOTE**: An error message, as depicted in Figure below, will be displayed if the admin password has not been reset. You can still use the factory password but you will put your system at high risks of security breach. This admin password can be reset later via the <span>**<span>Settings</span>**</span> menu.

![Error message for skipping admin password](https://bitbucket.org/repo/kMrjrgg/images/2564475439-ewc-p300-no-passwd-set-error-001.PNG)

## 3.5 Network Settings

The Network Settings page displays hostname and network protocol (DHCP or static) and fallback static IP settings assigned to the ETH-0 port of EWC (called eth0), as depicted in the following figure.

![Network Settings page displaying network information](https://bitbucket.org/repo/kMrjrgg/images/1565088745-ewc-p300-network-setting-001.PNG)

The DHCP box is checked by default such that EWC is ready to use DHCP when it detects one. The IP address leased by a DHCP server to EWC can be found under the Network Settings submenu (under <span>**<span>Settings</span>**</span> in the menu bar). If DHCP is not detected (or not available), EWC uses its fallback static IP address (192.168.0.83) as shown in \[network-info\]. The DHCP box is still checked when EWC uses its fallback static IP settings.

1.  Click to continue.

2.  The Setup Wizard is complete. EWC now displays its home page in **Overview** mode and is ready for chamber operation. <span>**<span>Single-User or Multi-User:</span>**</span>

1.  If multiple operators need to control and operate the chamber, they each should have a separate account on the system. Consult our ESPEC Web Controller User’s Manual which can be found in Section 5 for detail on how to create different accounts and privileges for these operators.

    Users may begin to log into EWC to operate the chamber as soon as their account has been created.

2.  If this is a single-user system, EWC is now ready for operation. Refer to Section 5 for detail on how to access the online wiki manual or the embedded PDF manual under the <span>**<span>About</span>**</span> menu.

# 4 Custom Static Network Setting

A static network other than a Class C type can be set on EWC. The configuration of such static network can be done by using either static or DHCP in Section 3 as a starting point. If your IT requires that each device on the main network must use a static IP address (even on DHCP network), the best approach would be to start from Section 3.

Complete the following steps:

1.  Obtain the complete IP information from your IT. Refer to following figure as a example.

2.  Log in as admin.

3.  Click Settings (in the menu bar).

4.  Click Network Settings (in the submenu bar).

5.  Uncheck the DHCP box.

6.  Edit the IP address field (replacing 192.168.0.83 with a new value). Refer to Figure below as an example.

7.  Enter the appropriate values for Net Mask, Gateway, DNS1 and DNS2.

8.  Click Save in upper-right corner.

9.  Open a new Web browser and navigate to EWC with the new IP address.

![Example of a static network configuration](https://bitbucket.org/repo/kMrjrgg/images/1592769248-ewc-p300-static-network-001.PNG)

<span>**<span>Warning!</span>**</span> To revert EWC to use DHCP protocol and its preconfigured static network setting, you must check the DHCP box and also enter <span>[192.168.0.83](192.168.0.83)</span> in the IP address field (and save the settings) before you reboot and connect EWC back to a DHCP or Class C static network. If you failed to
apply these settings, EWC will still be using the custom static IP address as its fallback static network protocol.

# 5 User Manual

The Operation Manual for ESPEC Web Controller is available in two formats, embedded PDF and online wiki.

1.  **Embedded PDF**: The embedded PDF is accessible from the MANUAL tab under the **About** menu, as depicted in the following figure. To view the PDF manual, access the buttons according to the numbered labels in the figure.

    ![The Manual](https://bitbucket.org/repo/kMrjrgg/images/3921625684-user-manual-f4t-001a.PNG)

2.  <span>**<span>Online Wiki:</span>**</span> The EWC online wiki manual is freely available and accessible at GitHub:

    -   [ESPEC Web Controller Manual for Watlow F4T](https://github.com/EspecNorthAmerica/ESPECWebController/wiki/EWCv3.3-Manual-for-F4T)