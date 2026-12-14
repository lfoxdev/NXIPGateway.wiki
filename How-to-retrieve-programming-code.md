Generally, all expansion modules, including NX IP Gateway, have to be enrolled to the panel, otherwise panel won't respond to module's requests, but there is one exception - NX-586 Direct Connect Module, which by design can communicate with any panel without enrolling. In order to read panel's location containing Programming code, we will use bus address of NX-586.

1. Connect NX IP Gateway to the NX bus and make sure it is receiving messages (*Received messages* counter on the Serial tab should be increasing)
2. Set *Module address* to `255` and reboot module
3. On the *Features* tab, turn on *Enable direct shell to NX bus*
4. Connect to module with telnet (use built-in Windows client or Putty or any other terminal)
5. Send command `08 A0 FF 00 2A` where `2A` is location 42 (Programming code according to panel's manual) in hex. Please type, do not copy and paste to the terminal.
6. You will see Programming code digits arranged according to the image below. Code can be 4 or 6 digit length.
7. After that you can change *Module address* back to `79` and enter Programming mode with *8 - CODE. After exiting, all modules would be enrolled, and *Module enrolled* on Serial tab should change to YES.

<img width="979" height="512" alt="NX_pass_restore" src="https://github.com/user-attachments/assets/d0e61256-c41b-4bdb-944c-2d7523eeeede" />
