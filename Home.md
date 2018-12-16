# This Fork

Contains code to run a mini VT52/VT100 webbrowser from [Contiki](https://github.com/contiki-os/contiki) that is modified to use the ESP32 web client. This adds SSL (https) support.

* AT+WEB  :    start the web browser.
* AT+WEB= :    \<URI\>  download and parse webpage at URI.
* AT+GET= :    \<URI\>  download raw file at URI.


Contains code to use lwip PPP client or server.

* AT+PPPD      Standard way to start PPP.
* AT+PPPD?     Shows format for settings.
* AT+PPPD=     <local_IP_address>:<remote_IP_address>, (0-127)  IP setting is the same as pppd. The trailing number is a register for enabling and disabling server settings (not implemented). 
* ATDTPPPD;    Modem script compatible command to start PPPD. Enter 'PPPD' as the phone number in a modem script and it will issue this command to start PPPD.
* ATDTPPPD     See above.

To update esp-idf and esp-lwip with changes to enable PPPD server and have an error-free build, run:

$  `make patch`

Exit out of the framework configuration menus (since the settings we need have not been added yet).

Then, to configure, build and flash, run:

$  `make menuconfig flash`

You will need to enable PPP support and PPP server support in the framework configuration:

Component config ---> LWIP ---> Enable PPP support (new/experimental) --->  Enable PPP server support (new/experimental) 

If you want, you can unpatch the source with:

$  `make unpatch`

[Full espressif AT command documentation](https://www.espressif.com/sites/default/files/documentation/ESP32_AT_Instruction_Set_and_Examples__EN.pdf)

![PPP dev environment](https://3.bp.blogspot.com/-r_kUN84OM0U/XAGyiSAAhtI/AAAAAAAAAzs/5gzK6hGc1u0ir5XfvfUbOHhJWNA4scqXgCLcBGAs/s1600/IMG_9632.jpg)

![Mac OS X PPP connection to ESP32](https://2.bp.blogspot.com/-1X2OFlZEgq4/XAGyipxiFxI/AAAAAAAAAzw/UKBzuZ4lc0gsqjcBNsIhCU4JQIR5sgMswCLcBGAs/s1600/IMG_9633.jpg)

![Terminal.app surfing the web]
(https://3.bp.blogspot.com/-Lz-l51uhK1k/XBPsvUG2uRI/AAAAAAAAA0g/BWxF_3CpITYsSY0LGJD88vdk2reGKmW4QCPcBGAYYCw/s1600/IMG_9729.jpg)

![Apple II emulator surfing the web]
(https://3.bp.blogspot.com/-5PJOE-SezJo/XBP-eZwKuuI/AAAAAAAAA00/tSwwG9KHZysb6M4RjNSWCQ52lWRA-waVgCLcBGAs/s1600/esp32-contiki.jpeg)