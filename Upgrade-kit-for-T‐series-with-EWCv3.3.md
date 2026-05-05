[TOC]

# Purpose #

This document provides a step-by-step procedure to upgrade your T-series
chamber with our ESPEC Web Controller Upgrade kit (or EWC kit). The EWC
kit is based on ESPEC Web Controller (EWC), Version 3, capable of
communicating with the integrated programmable logic controller (PLC)
that directly controls the chamber. The EWC kit therefore provides
control and instrumentation of your T-series chamber in place of the
Typhoon Manager (TM) software. It can operate as a standalone system for
security and isolation or it can operate as a networked system to
provide a secure and remote access for chamber operation.

The EWC kit consists of the embedded computer in a black box, a DC power
adapter, and an Ethernet cable, as depicted in the following figure. In the upgrade process, the EWC kit will be integrated with the T-series and control PC system. The control PC will be used to access EWC via a Web browser to control and operate the chamber.

![EWC kit with embedded computer in black box, DC power cord and Ethernet cable](https://bitbucket.org/repo/kMrjrgg/images/2821719666-ewc-dc-eth-001.PNG)

The EWC operation manual is available online:
<span><https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-Tseries-manual></span>.
It is also available as an embedded PDF manual in the EWC software
itself, found under the <span>**<span>About</span>**</span> menu.

# 1. Upgrade Option: Standalone System

The upgrade procedure involves two separate stages: (1) hardware
integration and (2) software configuration. The first stage involves
integrating the EWC kit as part of the T-series chamber system
(Section 1.1) and setting a static network on the
control PC (Section 1.2). The second stage
involves completing the Setup Wizard in the EWC software
(Section 3).

![Setup diagram to T-series chamber](https://bitbucket.org/repo/kMrjrgg/images/1763001185-ewc-upgrade-opt1-001.PNG)

## 1.1 EWC and T-series Setup

This section outlines a step-by-step instruction to connect the EWC kit
to your existing T-series chamber and control PC, as depicted in
the foregoing figure.

1.  Exit and close the TM session on the control PC.

2.  Turn off the chamber. Note: It is not necessary to turn off the
    chamber since Ethernet connection is hot pluggable. However, turning
    off the chamber is the safety protocol. Refer to the chamber
    operation manual for detail.

3.  Unplug the PLC Ethernet cable from the control PC (labeled
    as TM/PLC) in the following figure, and plug it
    into ETH-1 on the EWC black box
    (see Figure below).

4.  Verify that T-series chamber and EWC are connected using this
    Ethernet cable via their ETH-1 ports, as depicted
    in the following figure.

5.  Connect EWC and control PC via their ETH-0 ports, as depicted
    the following figure, using the Ethernet cable
    supplied with the EWC kit.

    ![Network setting diagram](https://bitbucket.org/repo/kMrjrgg/images/2595187013-ewc-plc-network-connect-001.PNG)

6.  Apply power to the chamber (optional if step 2 was skipped).

7.  Plug the barrel jack from the DC power adapter (supplied with the
    EWC kit) into the EWC black box labeled
    <span>**<span>Power</span>**</span>
    (see Figure above) to boot EWC. Boot
    process will complete within 2-3 minutes.

8.  Proceed to Section 1.2 (below) to complete
    the static IP configuration on the control PC.

## 1.2 Static IP on EWC and Control PC

When EWC detects a network signal on its ETH-0 port, it first applies
DHCP protocol to obtain an IP address from the DHCP server to join that
network. If that fails–no DHCP service available, EWC uses its
preconfigured Class C static network configurations:

         IP Address: 192.168.0.83
         Subnet Mask: 255.255.255.0
         Gateway: 192.168.0.1

This static network protocol occurs when EWC is connected directly to
the control PC (or a static network). Modern devices can connect
directly to each other with a standard CAT 5/6 cable without the need
for a cross-over cable.

In order for the control PC to communicate with EWC, it must also use a
Class C static network protocol configured as follows:

         IP Address: 192.168.0.84    (recommended IP)
         Subnet Mask: 255.255.255.0
         Gateway: 192.168.0.1
         Preferred DNS server: 8.8.8.8
         Alternate DNS server: 8.8.4.4

Complete the following steps on the control PC:

1.  Hold down the key (the key between and ) and press to launch the Run
    Command dialog box.

2.  In the Run dialog box, enter **ncpa.cpl** into the Open box field
    and press <Enter>. Two network devices are listed in the Network Connection
    window, as depicted in the following figure.

    ![Selecting the right Ethernet device](https://bitbucket.org/repo/kMrjrgg/images/307485765-controlPC-network-001a.png)

3.  Point and right-click the “Ethernet Connection 2” icon, then click
    Properties from the drop-down menu (see the following figure).
    Note: The second network device “Qualmark Connection” is the network
    device used for communicating with the T-series chamber/PLC
    (see Figure below). It is to be
    left alone.

    ![Accessing the Ethernet device properties](https://bitbucket.org/repo/kMrjrgg/images/25317399-controlPC-network-001b2.PNG)

4.  In the “Ethernet Connection 2 Properties” window, confirm that there
    is a check mark placed in front of “Internet Protocol Version
    4 (TCP/IPv4)”, as depicted in following figure. If not, check it.
    Click to highlight “Internet Protocol Version 4 (TCP/IPv4)” and then
    click Properties in the lower-right corner.

    ![Setting TCP/IPv4 properties for Ethernet Connection 2](https://bitbucket.org/repo/kMrjrgg/images/2493799905-static-cfg-2a.PNG)

5.  In the “Internet Protocol Version (TCP/IPv4) Properties” window,
    turn on the radio button for “Use the following IP address:”
    (Figure below) and enter these settings (see Figure below):

             IP Address: 192.168.0.84
             Subnet Mask: 255.255.255.0
             Gateway: 192.168.0.1
           

6.  In the “Use the following DNS server addresses:” section, apply the
    following DNS values (see Figure below):

             Preferred DNS server: 8.8.8.8
             Alternate DNS server: 8.8.4.4
          

7.  Turn on the “Validate settings upon exit” with a check mark and
    click OK (refer to the following figure).

    ![Complete the static IP setting](https://bitbucket.org/repo/kMrjrgg/images/2958266862-static-cfg-3a.PNG)

8.  Click OK to close “Ethernet Connection 2 Properties” window.

9.  Close out the Network Connections window.

10. Open a Web browser and navigate to
    <span><http://192.168.0.83/></span> to access EWC.

11. The user interface of EWC appears in the Web browser, as depicted
    in the figure below.

    ![Login prompt in the Setup Wizard](https://bitbucket.org/repo/kMrjrgg/images/45601074-tseries-touchscreen-login-001.PNG)

12. Proceed to Section 3 to complete
    the initial setup of EWC.

# 2. Upgrade Option: Networked System

This section outlines a step-by-step instruction to connect the EWC kit
to your existing T-series chamber and control PC, as depicted in the following figure.

![A typical diagram of the T-series chamber and
control PC setup as a networked system prior to an EWC upgrade.](https://bitbucket.org/repo/kMrjrgg/images/2331111923-tseries-network-001.PNG)

The upgrade procedure involves two separate stages: (1) integrating the
EWC kit as part of the chamber system, as depicted in the following figure, (2) software configuration. The
setup in the first stage requires an additional Ethernet port for EWC to
join the main network using a DHCP protocol but static configuration
also is possible. The control PC is presumed to be using the same
protocol. The second stage involves completing the Setup Wizard in the
EWC software (Section 3).

![The complete setup of T-series chamber and control
PC with EWC kit as a networked system.](https://bitbucket.org/repo/kMrjrgg/images/2495258835-ewc-kit-tseries-network-001.PNG)

## 2.1 EWC and T-series Setup

This section provides a step-by-step instruction to connect the EWC kit
to your existing T-series chamber and control PC, as depicted in
the foregoing figure, starting with the first one.

1.  Exit and close the TM session on the control PC.

2.  Turn off the chamber. Note: It is not necessary to turn off the
    chamber since Ethernet connection is hot pluggable. However, turning
    off the chamber is the safety protocol. Refer to the chamber
    operation manual for detail.

3.  Unplug the PLC Ethernet cable from the control PC (labeled
    as TM/PLC) in the following figure, and plug it
    into ETH-1 on the EWC black box. 

4.  Verify that T-series chamber and EWC are connected using this
    Ethernet cable via their ETH-1 ports, as depicted in
    the following two figures.

    ![Ethernet ports on T-series chamber and EWC
    with the matching labels. Note: ETH-0 of EWC is adjacent to the HDMI
    port.](https://bitbucket.org/repo/kMrjrgg/images/3455475321-ewc-main-network-connect-001.PNG)

5.  Using the Ethernet cable supplied with the EWC kit, connect EWC to
    the main network using the ETH-0 port, as depicted
    the foregoing figure and the following figure.

6.  Verify that control PC is connected to the main network using its
    ETH-A port as depicted in as depicted
    the foregoing figure and the following figure.

    ![Ethernet ports on T-series chamber, EWC and
    control PC. The labels indicate the matching connection between the
    ports on each device.](https://bitbucket.org/repo/kMrjrgg/images/1535705264-ewc-tseries-main-network-001.PNG)

7.  Apply power to the chamber (optional if step 2 was skipped).

8.  Plug the barrel jack from the DC power adapter (supplied with the
    EWC kit) into the EWC black box labeled
    <span>**<span>Power</span>**</span>
    (see Figure \[ewc-main-network-connect-001\]) to boot EWC. Boot
    process will complete within 2-3 minutes.

9.  Launch a Web browser on the control PC (or any PC on the network)
    and navigate to <span><http://especSN#.local/></span> to access EWC,
    where SN\# is the chamber serial number
    (see the following figure).

    ![T-series serial number can be found on the
    serial tag.](https://bitbucket.org/repo/kMrjrgg/images/3944195600-tseries-SN-001.PNG)

    Example: <span><http://espec40T12211665.local/></span>

10. The user interface of EWC appears in the Web browser, as depicted
    in the following figure.

    ![Login prompt in the Setup Wizard page.](https://bitbucket.org/repo/kMrjrgg/images/1481983447-tseries-touchscreen-login-001wiki.PNG)

11. Proceed to Section 3 to complete
    the Setup Wizard of EWC.

# 3. EWC Initial Setup: First-Time Use

When EWC is powered on for the first time, it presents a Setup Wizard
for post installation that includes e-mail alert and/or password
recovery, password reset and network settings.

The following steps continue from Step 12 of
Section 1.2 or Step 11 of 2.1.

**IMPORTANT NOTE**: If you click **SKIP** on any of the following
**Setup Wizard** pages, they will reappear every time you restart and
log into EWC.

## 3.1 Login

At the login screen depicted in Figure \[ewc-login-001\], enter username
and password:

       username: admin
       password: admin 

and click to log in.

![Login prompt in the Setup Wizard page.](https://bitbucket.org/repo/kMrjrgg/images/1481983447-tseries-touchscreen-login-001wiki.PNG)

## 3.2 Terms of Service

Apply the scroll bar to read through the **Terms of Service**, then
click to accept the terms (see the two following figures).

![Terms of service and
agreement.](https://bitbucket.org/repo/kMrjrgg/images/3119755834-terms-of-service-wiki1.png)

![Accepting the Terms of
service.](https://bitbucket.org/repo/kMrjrgg/images/124728511-terms-of-service2-wiki2.png)

## 3.3 Chamber Configuration and Confirmation

Chamber configuration status may display communication error in the
<span>**<span>Email settings</span>**</span> page as depicted in the following figure. 
If this is the case, click the BACK button to return
to the <span>**<span>Chamber Setup</span>**</span> page (see
the following two figures) to confirm or reconnect the chamber with the
correct configuration for model, type and features (consult the chamber
operation manual for that information). If the <span>**<span>Email
settings</span>**</span> page displays chamber status as depicted in the
figure in the next section, proceed to the next section
(<span>**<span>Email Settings</span>**</span>).

![Chamber communication error](https://bitbucket.org/repo/kMrjrgg/images/2176753287-typ-setup-001.PNG)

Refer to the following figure to connect the chamber with the
following steps:

1.  Confirm or select <span>**<span>T-Series Chamber</span>**</span>.

2.  Select Model/Type (e.g., T2.5, T4.0) from the spin button. Refer to
    your chamber operation manual for this information. Check the
    Vibration box if applicable.

3.  Under the <span>**<span>Optional Features</span>**</span> column,
    check any box that applies to your chamber.

4.  Click to apply the settings.

![Selecting the correct chamber type and optional
features.](https://bitbucket.org/repo/kMrjrgg/images/537715089-t-series-cfg-002b1.PNG)

Once chamber connection has been established, the Setup Wizard returns
(i.e., forwards) to the <span>**<span>Email Setting</span>**</span> page
as depicted in the following figure.

## 3.4 Email Settings

For a standalone system (Section 1), this setup
page can be left with its default setting. Click ACCEPT in
the following figure to continue.

For a networked system (Section 2), and if this
system has access to the Internet, account recovery e-mail and alert
e-mail can be configured at this time. However, these settings can be
configured later using the **Settings** menu. This setup page can be
left with its default setting. Click ACCEPT in the following figure to
continue.

![E-mail alert and password recovery settings.](https://bitbucket.org/repo/kMrjrgg/images/1720638954-tseries-touchscreen-email-setup-002-wiki.PNG)

## 3.5 User Settings

It is imperative that the admin password be changed to something secure
to protect both your chamber and EWC. The following figure presents a
first chance to reset the admin password.

1.  Enter current password: **admin**

2.  Enter new password twice.

3.  Click .

![Changing the administrator’s password.](https://bitbucket.org/repo/kMrjrgg/images/3506139624-tseries-touchscreen-psswd-setting-001-wiki.PNG)

**NOTE**: An error message, as depicted in the following figure,
will be displayed if the admin password has not been reset. You can
still use the factory password but you will put your system at high
risks of security breach. This admin password can be reset later via the
<span>**<span>Settings</span>**</span> menu.

![Error message for skipping admin password.](https://bitbucket.org/repo/kMrjrgg/images/3626152839-admin-passwd-001-empty-error-001-wiki.PNG)

## 3.6 Network Settings

The Network Settings page displays hostname and network protocol (DHCP
or static) and fallback static IP settings assigned to the ETH-0 port of
EWC (called eth0), as depicted in the following figure.

![Network Settings page displaying network information.](https://bitbucket.org/repo/kMrjrgg/images/200911612-setup-wizard-network-001-wiki.PNG)

The DHCP box is checked by default such that EWC is ready to use DHCP
when it detects one. The IP address leased by a DHCP server to EWC can
be found under the Network Settings submenu (under the Settings menu).
For a standalone system, this DHCP box is also checked when EWC uses its
fallback static IP settings.

1.  Click ACCEPT to continue.

2.  The Setup Wizard is complete.

3.  EWC now displays its home page in **Overview** mode and is ready for
    chamber operation.

4.  Single-User or Multi-User:

    1.  If multiple operators need to control and operate the chamber,
        they each should have a separate account on the system. Consult
        our ESPEC Web Controller User’s Manual at
        <span><https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-Tseries-manual></span>
        for detail on how to create different accounts and privileges
        for these operators.

        Users may begin to log into EWC to operate the chamber as soon
        as their account has been created.

    2.  If this is a single-user system, EWC is now ready for operation.
        Refer to our User’s Manual in the above URL link for detail. The
        embedded online User’s Manual is also available under the
        <span>**<span>About</span>**</span> menu.

## 3.7 Custom Static Network Setting

A static IP address can be set on EWC. If a different static network
configuration is needed, log into EWC using the admin account and
configure the desired static network under the
<span>**<span>Settings</span>**</span> menu via the
<span>**<span>Network Settings</span>**</span> submenu shown in
the following figure.

![Example of a static network configuration.](https://bitbucket.org/repo/kMrjrgg/images/1160064880-static-network-setting-001-wiki.PNG)

Complete the following steps:

1.  Log in as admin.

2.  Click Settings (in the menu bar).

3.  Click Network Settings (in the submenu bar).

4.  Uncheck the DHCP box.

5.  Edit the IP address field (replacing 192.168.0.83 with a new value).

6.  Enter the appropriate values for Net Mask, Gateway, DNS1 and DNS2.

7.  Click Save in upper-right corner.

8.  Open a new Web browser and navigate to EWC with the new IP address.

<span>**<span>Warning!</span>**</span> To revert EWC to use DHCP
protocol and its preconfigured static network setting, you must check
the DHCP box and also enter <span>[192.168.0.83](192.168.0.83)</span> in
the IP address field before you reboot and connect EWC back to a DHCP or
Class C static network. If you failed to apply these settings, EWC will
still be using the custom static IP address as its fallback static
network protocol.

# 4. User Manual 

The Operation Manual for ESPEC Web Controller is available in two
formats, embedded PDF and online wiki.

1.  <span>**<span>Embedded PDF:</span>**</span> The embedded PDF is
    accessible from the MANUAL tab under the
    <span>**<span>About</span>**</span> menu, as depicted
    in Figure \[embedded-manual\]. To view the PDF manual, access the
    buttons according to the numbered labels in the figure.

    ![embedded-manual-001a.PNG](https://bitbucket.org/repo/kMrjrgg/images/1775822699-embedded-manual-001a.PNG)

2.  <span>**<span>Online Wiki:</span>**</span> The EWC online wiki
    manual is freely available and accessible at:
    <https://bitbucket.org/especnorthamerica/especweb/wiki/Web%20Controller%20V3%20User%20Manual%20for%20T-Series>