**PCB Top view**
The main components are Trinamic 2130 used in SPI mode, 10K resistors for the pushbuttons, 100k for the LDR.
Pushbutton used here are 9.47mm tall. Arduino Micro is used. LDR is on the bottom under the "peg holes".
<a href="https://ibb.co/njcWXjf"><img src="https://i.ibb.co/kX8dLX0/IMG20200122105910.jpg" alt="IMG20200122105910" border="0"></a><br /><a target='_blank' />

The suggested setup is to connect the DC female plug and the FAN wires to a JST connector male. Then, using a JST connector female on the PCB, it is much easier when you have to open the printer for maintanance.
<a href="https://ibb.co/7bY7sdS"><img src="https://i.ibb.co/b7WpcM6/IMG20200122105829.jpg" alt="IMG20200122105829" border="0"></a><br /><a target='_blank'  />

**The Leds of the optical Endstops can interfere with the curing of the resin!** So the following modifications are needed:
1) Remove the Led from the optical endstop:
<a href="https://ibb.co/5FdM7LP"><img src="https://i.ibb.co/zJ1nkZz/IMG20200122105918.jpg" alt="IMG20200122105918" border="0"></a><br /><a target='_blank'  />
2) Solder the Led on the other side, where it is not interfering with the resin:
<a href="https://ibb.co/Wytjv3K"><img src="https://i.ibb.co/xjHdqs5/IMG20200122105848.jpg" alt="IMG20200122105848" border="0"></a><br /><a target='_blank' />

