[TOC]

# Purpose #

This document covers the required firmware setup procedure for ESPEC Web Controller, Version 3.3.0 and later. This procedure must be completed on all ESPEC Web Controller (EWC) devices prior to shipment. Start with Section 1 and follow instructions through Section 4.

# 1. Hardware Setup


This section describes how to connect the EWC hardware, called Up2board, to a specific chamber and controller.

## 1.1 Connecting EWC to F4T

Communication interface between F4T and EWC is TCP/IP. Perform the following steps to complete the setup.

1.  Plug the Ethernet cable into the Ethernet port labeled **F4T**, as shown in the following figure.

    ![Up2board I/O ports](https://bitbucket.org/repo/kMrjrgg/images/2479295629-up2board-io-001aa.PNG)

2.  Plug the other end of the cable into the F4T Ethernet port (see diagram below).

    ![EWC and F4T connection](https://bitbucket.org/repo/kMrjrgg/images/477098872-up2board-to-F4Taa.PNG)

3.  **Configure F4T Internal Network**: Web Controller and F4T use internal network protocol for communication. Set the F4T network to a static configuration as follows. **Note:** This procedure is similar to our previous settings for our previous Web Controller.

    1.  Press **Settings** on F4T from the Main Menu.

    2.  Press **Network** then press **Ethernet** to access the IP address block.

    3.  Set IP Address Mode to **Fixed**.

    4.  Set the IP Fixed Address Part 1-4 as shown:

        ![IP address on F4T](https://bitbucket.org/repo/kMrjrgg/images/2613030910-f4t-ip-addr-aa.png)

    5.  Set the IP Fixed Subnet Part 1-4 as shown:

        ![Setting subnet IP on F4T](https://bitbucket.org/repo/kMrjrgg/images/1130407173-f4t-subnet-ip-aa.png)

    6.  Set the IP Fixed Gateway Part 1-4 as shown:

        ![Setting gateway on F4T](https://bitbucket.org/repo/kMrjrgg/images/1602807649-f4t-gateway-aa.png)

        **NOTE:** The Gateway IP setting can be left blank. The above configuration ensures that the internal gateway exists with a specific range between the Web Controller and F4T, starting with 216.

4.  **HDMI**: The HDMI port is used to reference network Ethernet port. The two ports are adjacent to each other.

5.  **Network**: This port connects directly to our main network. **It is important that the Web Controller is connected to our main network so that the serial number can be registered properly, as described in Section 4.** The HDMI port can be used to help locate this Ethernet port on the Up2board.

6.  Press **Save**, press **Done**, and cycle power to the F4T.

7.  Proceed to Section 2 (**Flashing Firmware**)

## 1.2 Connecting Web Controller to P300, SCP220, ES102 and F4


Communication interface between ESPEC Web Controller and P300, SCP220, ES102 and Watlow F4 is based on the standard serial RS-232/RS-485 communication port. P300 uses its standard RS-485 (5-pin) communication port. SCP-220, ES102 and F4 use RS-232 communication port. **Note:** F4T can be connected via RS-232/RS-485 interface if its ModbusRTU (Module 6) is used (and specified in the work order as a setup requirement). The jumper on the serial card of Up2board must be set for RS-232 or RS-485 as follows:

1.  **Jumper PIN Configuration for P300**: Set the jumper on the serial card of Up2board for RS-485 as shown below.

    ![RS485 Jumper PIN configuration for P300](https://bitbucket.org/repo/kMrjrgg/images/4119984749-new-p300-jumper-setting-0a-aa.PNG)

2.  **Jumper PIN configuration for SCP220, ES102, F4**: Set the jumper on the serial card of Up2board for RS-232 as shown below.

    ![RS-232C Jumper PIN configuration for SCP220, ES102, F4 and F4T with ModbusRTU](https://bitbucket.org/repo/kMrjrgg/images/1658977470-new-SCP220-jumper-setting-0a-aa.PNG)

3.  Proceed to Section 2 (**Flashing Firmware**)

## 1.3 USB-to-Serial Interface


The USB-to-Serial interface is the standard communication interface used on the U-Web kit. RS-232/RS-485 will be connected via the USB-to-serial, as depicted in the following figure.

![USB-to-Serial connect on U-Web kit](https://bitbucket.org/repo/kMrjrgg/images/3217618347-u-web-kit-up2board-001-aa.PNG)

1.  Connect the USB-to-serial cable using any open USB port on the Up2board

2.  Connect the serial cable to the USB-to-serial converter and connect the other end to the target chamber/controller

3.  Proceed to Section 2 (**Flashing Firmware**)


# 2. Flashing EWC Firmware

The EWC firmware can be flashed onto the Up2board using the provided bootable USB media (depicted in the following figure). It is configured to flash the firmware automatically, which requires plugging in only the USB media followed by the power supply. This method flashes the firmware without a monitor or keyboard/mouse attached to the Up2board. Perform the following steps to flash the firmware. 

1.  Ensure that power is disconnected from the Up2board via the barrel jack.

2.  Plug in the USB thumb drive into an open USB port on the Up2board.

    ![Firmware on USB](https://bitbucket.org/repo/kMrjrgg/images/4044236716-Firmware-USB-drive-aa.png)

3.  Apply power to the Up2board by plugging in the barrel jack. The blue LED (indicated by the arrow in the figure) will light up to indicate the Up2board is powered on. The system will boot from the USB and apply the firmware flashing.

    ![Power LED on Up2board](https://bitbucket.org/repo/kMrjrgg/images/742387657-up2_power_LED-aa.png)
    
4.  Wait for the blue LED to turn off, which should take approximately five (5) minutes. If after 15 minutes the LED still remains on, there is likely a problem with the firmware flashing. Contact software engineering for assistance.

5.  Disconnect power from the Up2board via the barrel jack.

6.  Remove the USB thumb drive and plug in the USB dongle (see figure below). 

    ![Setting Up2board's BIOS via USB dongle](https://bitbucket.org/repo/kMrjrgg/images/509632748-usb-dongle-02a.PNG)

7.  Apply power to the Up2board by plugging in the barrel jack. 

8.  The system will start and the USB dongle will perform a BIOS configuration on the Up2Board for a proper startup. 

9.  The system reboots itself (twice) to check its configuration. The blue LED will blink and turn on and off twice. This process will require approximately three (3) minutes to complete. 

10. With the blue LED remains on, remove the USB dongle.

11. The Web Controller is now accessible via a setup PC. Proceed with standard chamber configuration setup as outlined in Section 3 (below) for help to locate the Web Controller.

# 3. Accessing EWC for the First Time

EWC can be accessed via its hostname or its IP address. Perform one of the following options to access your EWC.

1. Section 3.1 outlines the steps to access EWC via its hostname. 

2. Section 3.2 outlines the steps to locate your EWC using the Web Controller Locator Utility. 

3. Section 3.3 outlines the steps to access your EWC via its fallback IP address (192.168.0.83). This method allows you to connect the chamber and assign the serial number to generate a hostname. After your EWC reconnects to our main network, your can access it via its hostname to complete the registration.

## 3.1 Method 1: Accessing EWC via its Hostname

This is the most direct method to access EWC via its default hostname. 

1.  On your setup PC, open a Web browser and enter: 

    http://espec-default.local/ 

2. If successful, EWC displays its Setup Wizard as shown below: 

    ![Initial Setup home page of EWC](https://bitbucket.org/repo/kMrjrgg/images/4079782738-ewc-setup-wizard-001.PNG) 

3. If the web page displays an overview of EWC showing the status of the chamber, different from the above figure, then this EWC has already been configured by someone else (on the production floor). 

4. Try accessing your EWC again with the following hostname:

    http://espec-default-2.local/ 

    and confirm that it displays its setup page as depicted in the figure at Step 2. Proceed to Section 4 to complete the Setup Wizard and chamber configuration. Otherwise, try the next default number, such as:
    
    http://espec-default-3.local/

5. If the above attempt still fails, your EWC may not be on the network or has not started up properly. Proceed to Section 3.2 to attempt to access it via the Web Controller Locator Utility, or contact software engineering team for assistance. 

## 3.2 Method 2: Using Web Controller Locator Utility

When EWC starts up and joins the main network, its IP address gets picked up by the Locator Utility within a few minutes. The following figure depicts a typical list of all EWC found by Web Controller Locator Utility. 

![Web Controller Locator Utility](https://bitbucket.org/repo/kMrjrgg/images/358425313-weblocator3a.PNG)

1.  Launch Web Controller Locator Utility on your PC

2.  Search for **espec-default.local** or **espec-default-2.local** on the list (shown by the arrow in the above figure).

3.  Click  **espec-default.local** or **espec-default-2.local** on the list to access your EWC. Proceed to Section 4 to complete the Setup Wizard and chamber configuration. 

4.  If **espec-default.local** or **espec-default-2.local**, etc., is not on the list, your EWC is not on the network or may not start up properly. Contact software engineering team for assistance.

## 3.3 Method 3: Using a Static Network for Initial Setup

This method provides a means to access EWC via its fallback IP address (192.168.0.83) to perform only the chamber configuration and assign hostname with the chamber serial number (Phase 1). We then power down the system, reconnect EWC to the main network (Phase 2). The purpose is to set up a hostname so that we can find it on the main network as opposed to the procedure in Section 3.2. 

Once EWC is on the main network, you can access it via its hostname ``http://especSN.local/'' (where SN is the chamber serial number) to complete the registration.

![Peer-to-peer network](https://bitbucket.org/repo/kMrjrgg/images/992079943-ewc-pc-static-network.PNG)

### 3.3.1 Phase 1

1. Connect the Ethernet cable between the Web Controller and your PC (see above Figure).

2. Configure a static network on your PC with IP address: 192.168.0.84. Refer to Appendix C for detail. 

3. Apply power to the Web Controller (and chamber). 

4. Open a Web Browser on your PC and enter:

    http://192.168.0.83/

    The **Setup Wizard** of EWC appears as depicted in the figure below. Note: Ignore the error message at the bottom of the page.
  
    ![ewc-first-page-001.png](https://bitbucket.org/repo/87eopek/images/3524117923-ewc-first-page-001.png)

5. **Log in**: Log in using admin/admin 

    ![Logging into EWC for the first time](https://bitbucket.org/repo/87eopek/images/1055182928-login-001.png)

6. **Terms of Services**: Click **ACCEPT** to continue. 

    ![Accept the Terms of Service](https://bitbucket.org/repo/87eopek/images/26908884-terms-of-service-001.png)

7. **Chamber Setup**: Perform chamber configuration based on the job description. Benchtop with Watlow F4T configuration is depicted as an example. Click **ACCEPT** to continue. 

    ![Example of Benchtop chamber configuration](https://bitbucket.org/repo/87eopek/images/2438681348-chamber-cfg-f4t-001.png)

8. **Serial Number and Registration**: Click the Serial Number field and enter the chamber serial number (see Figure). Customer name (optional) can be entered as well. Click **REGISTER** to continue (see Figure). 

    ![Registering Chamber serial number](https://bitbucket.org/repo/87eopek/images/1242749013-device-reg-veri-001a.PNG)

    ![Entering the registration](https://bitbucket.org/repo/87eopek/images/2953054066-device-reg-veri-002.png)

9. At this point, EWC tries to access our registration server (opened in the second tab, see Figure below) to register itself, but it fails because this is a static private network setup. This is the last step in this Phase 1.  

    ![Unable to register...](https://bitbucket.org/repo/87eopek/images/1161199761-access-to-database-failed.png)

10. Power down the Web Controller and chamber, then proceed to Phase 2 (below).

### 3.3.2 Phase 2

1. Reconnect your EWC to join the main network.

2. Make sure your PC is also connected to the main network.

3. Cycle power to all the devices.

4. After 1 or 2 minutes, open a Web browser on your PC and navigate to:

    http://especSN.local/

    where SN is the serial number of the chamber (Phase 1, step 7). You may also use the Web Controller Locator Utility in Section 3.2 to locate your EWC via its hostname this time. 
   
5. When the **Setup Wizard** page appears, log in using the admin account. 

6. Click **ACCEPT** in the Terms of Service page to continue.  

7. When the **Device Registration and Verification** window reappears, proceed to Section 4.4.3 to re-enter the chamber serial number (see Figure) to register your Web Controller and follow the steps outlined therein to complete the configuration and registration. 

# 4. Setup Wizard: Configuring Web Controller

To ensure proper registration of the Web Controller, production must perform the Setup Wizard on all Web Controllers, including service orders, prior to shipment. This Setup Wizard includes a step to register the Web Controller using the chamber serial number. This registration number is kept and tracked by our Web Controller database system.

## 4.1 Login

Login with the following credentials.

-   User Name: “admin”

-   Password: “admin”

![Log in as admin](https://bitbucket.org/repo/p9zkek7/images/679265227-wizard-step1-login.PNG)

IMPORTANT: Production must close out the Setup Wizard (with the X button) at the Email settings page. These three options (Email, User and Network settings) must be left for customers to complete. This means production must end the Setup Wizard on the third page after completing the chamber configuration and Web Controller registration (described below). 

## 4.2 Terms of Service

Click **Accept** to accept terms of service. This is different from the previous Web Controller versions where “Terms of Service” is always present until the Setup Wizard is completed by the customer.

![Acceptance of Terms of Service](https://bitbucket.org/repo/p9zkek7/images/1133409797-wizard-step2-terms.PNG)


## 4.3 Chamber Setup

Configure your EWC based on the applicable work order:

1.  **Factory Install**: For factory setup, configure your EWC for the target chamber based on the job description using options from chamber category, model selection and controller, communication interface and options (see Figure below), and click **ACCEPT**. EWC immediately applies the configuration and restarts itself (registration window may flash momentarily). A new **Setup Wizard** reappears. Click **ACCEPT** again and proceed to Section 4.4.

2.  **Service Replacements**: For service replacements, configure your EWC based on the chamber type or information in the service job; a chamber controller prototype is required in order to complete the registration; see Paul Nong-Laolam in the software engineering team for assistance.

3.  **U-Web Kit**: For U-WEB-KIT setup, follow the same procedure outlined for service replacements. 

    ![Acceptance of Terms of Service](https://bitbucket.org/repo/p9zkek7/images/4135268778-wizard-step3-chamber-setup.PNG)


## 4.4 Device Registration and Verification

Registration of EWC must be completed before EWC leaves the factory. 

### 4.4.1 Device Registration

The **Device Registration and Verification** pop-up window (in the Figure below) indicates that chamber configuration is complete but it has not yet been registered (with serial number not yet entered). All four check marks must be completed.   

![Acceptance of Terms of Service](https://bitbucket.org/repo/87eopek/images/242403246-device-reg-v333-001.PNG)

1. If you have only the last check mark to complete (as depicted in Figure above), proceed to Section 4.4.3 to complete the registration. 

2. If you have several incomplete check marks, proceed to Section 4.4.2 to resolve them, then proceed to Section 4.4.3. 

### 4.4.2 Check List of Device Verification

The following figure shows various Device Verification issues and their description.

![Acceptance of Terms of Service](https://bitbucket.org/repo/p9zkek7/images/3778679169-verification-failed-001a.PNG)


1.  **Data logging storage drive**: If this does not have a green checkmark the possible causes are:

    -   The mSATA drive is not installed correctly.

    -   Steps 7 through 11 of the *Flashing Firmware to the Hardware* may not be performed correctly, or the SSD device may be faulty.

2.  **Chamber configuration**: If this does not have a green checkmark the possible causes are:

    -   The Web Controller is intentionally being shipped without a chamber configuration, in this case press the check mark on this list entry.

    -   The skip button was accidentally pressed on the previous screen.

        1.  Close this screen with the X button on the top right.

        2.  Press the BACK button on the setup wizard.

        3.  Configure the chamber and press ACCEPT.

    -   The web controller is having trouble connecting to the chamber:

        1.  You may press the refresh button on this line to retry the test as the errors may be related to startup delays.

        2.  Ensure the correct configuration is setup on the previous screen.

        3.  There is a communication problem between the web controller and chamber, that must be diagnosed to resolve this issue.

3.  **Chamber Controller Model/Setup**: The purpose of this checkmark is to ensure the target chamber has been configured correctly with all the required features (or options) selected. The possible causes of the red X are:

    -   Chamber configuration met the minimum requirement for this chamber when item 2 (above) has a green checkmark. Refer to the work order sheet for information about all the required features on the target chamber. For example, the chamber has a PTCON but it has not been selected.

    -   If the red X also appears on item 2 (above), the target chamber is incorrectly configured. Refer to the work order sheet for information about all the required features on the target chamber.

    -   **For F4T**: If a green checkmark is on but item 2 (above) has a red X (indicating chamber configuration error), as illustrated in the following figure, there is a possibility that the Web Controller is expecting a limit card on F4T (the error message will indicate a reading error). Contact Paul or Myles for assistance.

    ![F4T card limit errors](https://bitbucket.org/repo/p9zkek7/images/1335757519-checkmark-list-001.PNG)
    

4.  **Chamber registration**: If this does not have a green checkmark the possible causes are:

    -   The device has not been registered yet, perform that and this will resolve.

    -   The web controller is not connected to the ESPEC network and the registration must be performed manually. In this case ensure the setup was completed via scanning the QR code and press the check mark on this row to validate it.

### 4.4.3 Registering EWC on our Main Network

This section continues from Section 4.4.1 or Section 3.3.2 (Phase 2, Step 7) to complete the EWC registration.

1.  **Serial Number and Customer (Optional)**: Click the Serial Number field (shown by the arrow) and enter the chamber serial number. Click the Customer field (if required) and enter customer's name, and click **REGISTER**. 

    ![Serial number and registration](https://bitbucket.org/repo/87eopek/images/1446927843-device-reg-v333-002b.PNG)

2.  EWC accesses our registration server (opened in a new tab, see Figure below) to register itself. Click **Submit** to complete the registration. **Note:** The database server will give a warning and rejects the registration if it found a duplicate on serial number.  

    ![Device registration and verification on Database Server](https://bitbucket.org/repo/87eopek/images/126491187-device-reg-v333-002c.PNG)

    ![Device registration is complete](https://bitbucket.org/repo/87eopek/images/2019331605-device-reg-v333-002c1.PNG)

3.  Click the EWC tab as shown by the arrow (see Figure) or close out the **Web Controller Utilities** tab. 

    ![Accessing the EWC Setup Wizard page](https://bitbucket.org/repo/87eopek/images/2162025201-device-reg-v333-002c1a.PNG)

4. Click the check mark of **Chamber Registration** (indicated by the arrow) and click **ACCEPT** (indicated by the arrow).

    ![Apply the check mark to confirm registration](https://bitbucket.org/repo/87eopek/images/1724837441-click-checkmark-001.PNG)

    ![Accept the registration](https://bitbucket.org/repo/87eopek/images/2763341858-device-reg-v333-003a.PNG)

5. EWC and chamber registration is complete.  

6. **IMPORTANT**: Every time you restart EWC and after logging in, click **ACCEPT** in the **Setup Wizard**. Then click X (indicated by the arrow) to close out the **Setup Wizard** page when you get to the **Email Settings** page. **Note:** Email, User and Network Settings pages are for the customer to complete.  

    ![Exit the Setup Wizard](https://bitbucket.org/repo/87eopek/images/670288777-setup-wizard-001a.PNG)

# Appendix A: Manual Firmware Flash

Procedure used for flashing the web controller with a bootable USB drive, this requires a HDMI touch screen or HDMI monitor and mouse.

1.  Connect the touch screen to the web controller assembly via the HDMI and USB cables.

2.  Plug in the firmware USB drive.

    ![Web Controller firmware on USB](https://bitbucket.org/repo/p9zkek7/images/4206427920-Firmware-USB-drive.png)
    

3.  Apply power (or cycle power) to the web controller.

4.  Once the system fully boots you will be presented with the following menu:

    ![Firmware image](https://bitbucket.org/repo/kMrjrgg/images/966392005-main.jpg)    

5.  Select the “Write Firmware to /dev/mmcblk0 option and press OK.

6.  Now select the newest firmware (It will be pre-selected), and press OK.

    ![Manually select firmware image](https://bitbucket.org/repo/kMrjrgg/images/1449042179-image_select.jpg)
    

7.  The firmware will now be installed to the system.

    ![Manually flashing firmware image](https://bitbucket.org/repo/kMrjrgg/images/4153792474-flashing.jpg)

8.  Once the firmware is installed, select yes to shut down the system.

    ![Firmware flashing completed](https://bitbucket.org/repo/kMrjrgg/images/92253098-shutdown.jpg)
    
9.  Remove the firmware USB drive.

# Appendix B: Manual BIOS Setup

Setup procedure for the BIOS on the web controller when not using an automatic setup USB dongle. This procedure requires a HDMI monitor and USB keyboard.

1.  Ensure a keyboard is plugged into the web controller in addition to the monitor.

2.  Cycle power to the web controller.

3.  Quickly tap the DEL key repeatedly until a password prompt appears.

4.  Press the ENTER key (no password is needed).

5.  Set the mPCIe slot on the device to be used in mSATA mode:

    -   Select the “Chipset” tab by pressing the left/right arrow keys.

    -   Select “Mini PCIe / mSATA Swi” by pressing the up/down arrow keys.

    -   Press Enter

    -   Select “mSATA”

    -   Press the ENTER key.

6.  Configure the 1st boot device to the internal “Hard disk”, instead of USB:

    -   Select the “Boot” tab by pressing the left/right arrow keys.

    -   Select the “Boot option # 1” by pressing the up/down arrow keys.

    -   Press the ENTER key.

    -   Select “Hard Disk:debian”

    -   Press the ENTER key.

7.  Save the settings and quit the BIOS Setup:

    -   Press F4 key.

    -   Select “Yes” by pressing the left/right arrow keys.

# Appendix C: Static IP on your PC

In order for the PC to communicate with EWC, it must also use a Class C
static network protocol configured as follows:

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

11. Return to Section 3.3 and Open a Web browser and navigate to:
    <span><http://192.168.0.83/></span> to access EWC.