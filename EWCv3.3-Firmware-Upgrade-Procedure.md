[TOC]

# Purpose #
This document outlines the steps to upgrade Web Controller Version 2.5.x to ESPEC Web Controller (EWC), Version 3.3 and later. There are several good reasons to upgrade your Web Controller from Version 2.5.x to our current release of EWC Version 3.3. 

1. Web Controller Version 2.5.x is powered by a Debian GNU/Linux 9 which had reached its end-of-life cycle in June 2022 and will no longer receive any support on security updates.
2. EWC V3.3 is powered by the current Debian GNU/Linux 11 with support of security updates until 2026. 
3. EWC V3.3 has a completely new user interface. It incorporates many new practical features to help troubleshoot the target chamber or Web Controller itself more effectively.

EWC V3.3 carries a one-year subscription with free software updates. The registration requires that your EWC be connected to the Internet during the upgrade. This first option is strongly recommended, since the registration process is automated and simple. Section 2.1 outlines the step-by-step procedure for this option. If upgrade is performed via a static network (without Internet connection), registration must be completed manually via ESPEC customer support. This second option is discussed in Section 2.2. 

# 1. Preparation

Several items must be collected from the existing Web Controller before proceeding with the upgrade. Complete the following steps to: (1) Record the IP address of the existing Web Controller V2.5.x; (2) Record and download any custom configuration files, such as Macro Editor and/or External Source Editor; (3) Record and take screenshots of the chamber interface configuration settings for upgrade reference. 

1. Log into your Web Controller V2.5.x with the admin account.

2. Click the **Setup** menu.

3. Click the **Hostname** and **Network Configuration** tab to record the
  IP address.

    ![Hostname and IP address of Web Controller V2.5.x](https://bitbucket.org/repo/kMrjrgg/images/1336586427-ewc2_x_upgrade_ip-hostname.PNG)

4. Click the **Macro Editor** tab to check for any custom configuration
  files. Click to download the files if you don't have them on the local computer. The figure below shows no **Macro Editor** files.

    ![Check for Macro editor files](https://bitbucket.org/repo/kMrjrgg/images/2590395244-ewc2_x_upgrade_macro_editor.PNG)

5. Click the **External Source Editor** tab to check for any custom
  configuration files. Click to download the files if you don't have them on the local computer. The figure below shows no **External Source Editor** files.

    ![Check for external editor config files](https://bitbucket.org/repo/kMrjrgg/images/3318436392-ewc2_x_upgrade_external_editor.PNG)

6. Click the **Chamber Interface Configuration** tab and take screenshots of the setting on this page (to be used for reference in Section 2). 

    ![Record chamber interface communication settings](https://bitbucket.org/repo/kMrjrgg/images/3010443595-ewc2_x_upgrade_chamber-interface.PNG)

7. Proceed to Section 2.


# 2. Upgrade Options

Obtain the upgrade package from ESPEC. Example of the package name is: ENA-WC-UP2-RFS-3.3.0.mender. To perform an upgrade on a DHCP network with Internet connection, proceed to Section 2.1. Otherwise, proceed to Section 2.2.  

## 2.1 Upgrade via DHCP Network with Internet Connection

Complete the following steps to upload the package and perform the upgrade. 

1. Click **Firmware Update** submenu

    ![Firmware update menu](https://bitbucket.org/repo/kMrjrgg/images/3989818075-ewc2_x_upgrade_firmware-01.PNG)

2. Click **Upload Firmware** tab to search and select the upgrade package, click **Submit** to perform the upgrade.

    ![Search and select the update package on local PC](https://bitbucket.org/repo/kMrjrgg/images/3482498426-ewc2_x_upgrade_firmware-03.PNG)

3. When the **Success** window appears, click **Yes** to reboot the system. Wait for 2 minutes for the system to restart. 

    ![Upgrade successful](https://bitbucket.org/repo/kMrjrgg/images/2806112114-ewc2_x_upgrade_firmware-04-success.PNG)

4. ``Server is Offline'' appears in the window. Click the refresh button on the Web browser (cycle button). 

    ![Server offline error](https://bitbucket.org/repo/kMrjrgg/images/323300974-upgrade-reboot-001.PNG)

5. The 404 Not Found should appear. Edit the address in the URL field by removing the ``setup'' word and press Enter.

    ![404 reboot error to remove setup](https://bitbucket.org/repo/kMrjrgg/images/1219612592-reboot-error-404.PNG)

6. A new home page of EWC V3.3 should now appear. Click the ``Clear'' on the lower right; then click **ACCEPT**. 

    ![EWC V3.3 home page](https://bitbucket.org/repo/kMrjrgg/images/3503544040-ewc-v33-setup-wizard-001.PNG)
 
7. Confirm the chamber communication interface and click **ACCEPT**. 

    ![Confirm correct chamber interface configuration](https://bitbucket.org/repo/kMrjrgg/images/2156497306-ewc-v33-setup-wizard-002.PNG)

8. The registration windows appears briefly to reset the communication, as shown below.

    ![Chamber reset with registration window](https://bitbucket.org/repo/kMrjrgg/images/3817379398-chamber-cfg-server-reset.PNG)

9. The chamber is now connected to the new Web Controller, EWC, with its Setup Wizard as shown.

    ![Chamber connect successful](https://bitbucket.org/repo/kMrjrgg/images/1385111007-chamber-connect-successful-001.PNG)

10. Click **ACCEPT** 

11. The Device Registration and Verification appears again to complete the registration. 

    ![Chamber registration with serial number](https://bitbucket.org/repo/kMrjrgg/images/1193335030-ewc-registration-001.PNG)

12. Enter the chamber Serial Number and Customer Name (optional) as shown; do not click **REGISTER**. Click the checkmark on the "Chamber Registration" line and Click **ACCEPT**. 

    ![Register and accept](https://bitbucket.org/repo/kMrjrgg/images/3012262985-ewc-v33-setup-wizard-004.PNG) 

13. Upgrade is now complete. EWC can now be operated. Refer to Section 3 for detail on the Operation Manual of EWC. 


## 2.2 Upgrade without Internet Connection: Static Network

To perform upgrade on a static network via your Web Controller with its fallback IP address, connect a PC directly to the Web Controller and reboot both systems. The procedure is identical to that in Section 2.1 from step 1 through step 11. At which point, step 12, manual registration must be completed by ESPEC customer support team. 

Complete the following steps:

1. With this setup, use IP address 192.168.0.83 to access your Web Controller. 

2. Complete steps 1 - 4 as described in Section 2.1. 

3. The 404 Not Found should appear. Edit the address in the URL field by removing the ``setup'' word and press Enter.

    ![Reload the URL without the setup](https://bitbucket.org/repo/kMrjrgg/images/3210685884-reload-URL-001.PNG)

4. A new home page of EWC V3.3 should now appear. Click the ``Clear'' on the lower right; then click **ACCEPT**. 

    ![EWC V3.3 home page](https://bitbucket.org/repo/kMrjrgg/images/2053430359-ewc_v3.3-home-page-001.PNG)    
 
5. Confirm the chamber communication interface and click **ACCEPT**. 

    ![Confirm chamber configuration](https://bitbucket.org/repo/kMrjrgg/images/3691205410-ewc_v3.3-chamber-connect-001.PNG)

6. Observe the registration window appears briefly to reset the communication and restart EWC.

7. The chamber is now connected to the new Web Controller, EWC, with its Setup Wizard as shown.

    ![ewc_v3.3-overview-001.PNG](https://bitbucket.org/repo/kMrjrgg/images/2759488178-ewc_v3.3-overview-001.PNG)
    
8. Click **ACCEPT** 

9. The Device Registration and Verification window appears again to complete the registration, as depicted below.

    ![Device registration and verification](https://bitbucket.org/repo/87eopek/images/457054815-registration-window-001.png)

10. Click **Serial Number** field and enter chamber serial number (optional for customer name in its appropriate field) for registration; EWC displays the QR code, as shown. **Warning!** Do not click **Register** or the system will access a non-existing server and you will be brought to a blank screen. 

    ![EWC V3.3 QR code for manual registration](https://bitbucket.org/repo/kMrjrgg/images/1715066582-ewc-v3.3-QR-001a.PNG)

11. Write down the MAC addresses (of EWC) found under the Serial Number field. 

12. Scroll down and click the check mark on the fourth item (yellow circle, Chamber registration), as shown in the figure; and click **ACCEPT**. If the registration window is still open, click X to close out the registration window. Contact ESPEC customer support team and provide them your chamber serial number and EWC MAC addresses to complete the manual registration. 

    ![Accept the registration](https://bitbucket.org/repo/87eopek/images/1462785219-registration-window-accept-001.png)

13. You may now use your EWC, even without the registration. Refer to Section 3 for detail on the Operation Manual of EWC. 

    ![EWC is ready for use](https://bitbucket.org/repo/87eopek/images/3172360115-ewc-completed-001.png)

# 3 EWC Operation Manual

The Operation Manual for ESPEC Web Controller is available in two formats: (1) Embedded PDF and (2) Online wiki. 

1. **Embedded PDF**: The embedded PDF is accessible from the MANUAL tab under the **About** menu. To view the PDF manual, access the buttons according to the numbered labels in the figure. 

    ![EWC User's Manual](https://bitbucket.org/repo/kMrjrgg/images/38376478-manual-001a.PNG)

2. **Online Wiki**: The EWC online wiki manual is freely available and accessible at: 

    - **Chamber w/ F4T**: https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-F4T-manual
    
    - **Chamber w/ F4T (touchscreen)**: https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-F4T-MIMO-manual
    
    - **Chamber w/ F4**: https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-F4-manual
    
    - **Chamber w/ ES102**: https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-ES102-manual
    
    - **Chamber w/ SCP220**: https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-SCP220-manual
    
    - **Chamber w/ P300**: https://bitbucket.org/especnorthamerica/especweb/wiki/EWC_v3.3-P300-manual