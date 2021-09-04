## The parts

Get hold of a "30 Pin Dock Connector Extender Adapter For iPod classic Nano Touch Mini", something like that. Then you can create a UART breakout like this:

![iPod dock extender](https://cdn.discordapp.com/attachments/254395191656448001/883790253402501181/IMG_20210904_195458.jpg)

These are great, have all the pins hooked up and are pretty easy to mod, this way you can get UART on the device and USB at the same time!

The iPod classic uses 3.3v UART @ 115200 so make sure your UART<->USB adapter supports that voltage. I haven't yet tried RX on the iPod side but will update when I've tested it. Currently Linux uses DEBUG_LL for UART, aka about 5 lines of ASM to check if the port is ready and transmit a byte at a time.

## The pinouts

![iPod 30 pin UART pinout](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/fc8f884c-3433-4cec-bd9c-529245f747c1/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210904%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210904T162358Z&X-Amz-Expires=86400&X-Amz-Signature=41d50b33d77ecc6e472a2cb3f7ee1cee3f8c9bce4f943f4b33ea68c47c7dc32c&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

Fun anecdote: This is from a paper funded by Microsoft which explores how the Nike+iPod could be used by stalkers, they reverse engineered the protocol and explained how an iPod running Linux (iPod linux used to be a thing yknow) could be used in combination with one of these to easily track when someone comes/goes from a place... Fun!

More pin pictures:

![iPod Tx and ground](https://media.discordapp.net/attachments/254395191656448001/883790251947094046/IMG_20210904_191329.jpg?width=499&height=666)

![iPod Rx](https://media.discordapp.net/attachments/254395191656448001/883790252676890684/IMG_20210904_191343.jpg?width=499&height=666)

Take care to note the adapter orientation, someone should make this section more detailed.