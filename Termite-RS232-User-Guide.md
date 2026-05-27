This guide provides instructions for configuring Termite to communicate with and control ESPEC chambers equipped with GL, P300, SCP220, and ES102 controllers using an RS-232C serial connection.

1.  Download and install Termite on your PC or execute it from the
    download folder.

    1.  Go to: <https://www.compuphase.com/software_termite.htm> to
        download Termite Version 3.4. Similar to PuTTY, Termite is a
        free software for personal or commercial application.

    2.  Download Termite Version 3.4, "Complete Setup".

    3.  Install it on your PC. Note: Termite does not require
        installation; you can simply execute and use it from within the
        folder. But it is more convenient to install and use it.

2.  Determine what COM number is being assigned to your RS232-to-USB
    interface. One quick way to check this is as follows:

    1.  Open an MS DOS command prompt (in the Search bar, enter cmd and
        press ).

    2.  Without yet plugging in the RS232-to-USB cable, issue
        **chgport** and study the list in the output.

    3.  Plug in your RS232-to-USB cable and issue **chgport** (again)
        and study the list in the output. A new COM? (where ? is the new
        number) will be listed. Example: As shown in
        Figure [1](#fig:chgport-COM-01){reference-type="ref"
        reference="fig:chgport-COM-01"}, COM4 has been assigned to my
        RS232-to-USB cable. This COM? will be used in the Termite
        setting (next step).

        ![List of COM's assigned by the
        OS[]{label="fig:chgport-COM-01"}](https://espec.com/ewcimg/remote-comm/figures/chgport_COM4.PNG){#fig:chgport-COM-01
        width="85%"}

3.  Launch Termite and configure communication settings with the
    following steps:

    1.  Launch Termite.
        Figure [2](#fig:termite-001){reference-type="ref"
        reference="fig:termite-001"} shows the Termite UI.

        ![Termite User Interface and
        Settings[]{label="fig:termite-001"}](https://espec.com/ewcimg/remote-comm/figures/termite-000a.PNG){#fig:termite-001
        width="85%"}

    2.  Click (see arrow in
        Figure [3](#fig:termite-002){reference-type="ref"
        reference="fig:termite-002"}) to open Serial port settings
        window. Select COM? that your OS uses.
        Figure [3](#fig:termite-002){reference-type="ref"
        reference="fig:termite-002"} shows my COM4 as an example. Select
        **baud rate**, **data bits**, **stop bits**, \]bfparty, **flow
        control** and **forward** according to the figure. Make sure to
        select and check **Append CR-LF** under the Transmitted text
        column. Simply follow all the settings depicted in
        Figure [3](#fig:termite-002){reference-type="ref"
        reference="fig:termite-002"}.

        ![Configure proper settings on Termite for RS232
        communication[]{label="fig:termite-002"}](https://espec.com/ewcimg/remote-comm/figures/termite-001b-cfg.PNG){#fig:termite-002
        width="85%"}

    3.  Click

4.  Issue commands to the chamber: Termite command prompt is at the
    bottom of the UI. Responses returned by the chamber will be
    displayed in the main buffer, as shown in
    Figure [4](#fig:termite-rsp-cmd-01){reference-type="ref"
    reference="fig:termite-rsp-cmd-01"}.

    ![Termite command-respose
    buffer[]{label="fig:termite-rsp-cmd-01"}](https://espec.com/ewcimg/remote-comm/figures/termite-UI-001.PNG){#fig:termite-rsp-cmd-01
    width="85%"}

    1.  Enter command: To read the ROM information of the chamber, issue
        **ROM?** and press :

        ![ROM? is entered but not yet issued to the
        device.[]{label="fig:termite-rsp-cmd-02"}](https://espec.com/ewcimg/remote-comm/figures/termite-cmd-001.PNG){#fig:termite-rsp-cmd-02
        width="85%"}

        ![Main buffer now displays both the command (ROM?) and response
        from the
        device.[]{label="fig:termite-rsp-cmd-03"}](https://espec.com/ewcimg/remote-comm/figures/termite-cmd-001-rom.PNG){#fig:termite-rsp-cmd-03
        width="85%"}

        Figure [5](#fig:termite-rsp-cmd-02){reference-type="ref"
        reference="fig:termite-rsp-cmd-02"} shows how command is entered
        and Figure [6](#fig:termite-rsp-cmd-03){reference-type="ref"
        reference="fig:termite-rsp-cmd-03"} shows how the response from
        the chamber is diaplayed. The display shows both the command and
        the response.

    2.  Commands can be issued in lower-case or capital letter. The next
        several figures
        (Figure [7](#fig:termite-rsp-cmd-04){reference-type="ref"
        reference="fig:termite-rsp-cmd-04"} and
        Figure [8](#fig:termite-rsp-cmd-05){reference-type="ref"
        reference="fig:termite-rsp-cmd-05"}) illustrate how to read
        temperature and probe chamber operating mode.

        ![ROM? and TEMP? commands have been issued, vib? is next to be
        issued.[]{label="fig:termite-rsp-cmd-04"}](https://espec.com/ewcimg/remote-comm/figures/termite-cmd-003-vib.PNG){#fig:termite-rsp-cmd-04
        width="85%"}

        ![Four commands have been issued and responded by the
        device.[]{label="fig:termite-rsp-cmd-05"}](https://espec.com/ewcimg/remote-comm/figures/termite-cmd-004-mode.PNG){#fig:termite-rsp-cmd-05
        width="85%"}

        Refer to the P300 communication manual to decipher the response
        from the chamber.