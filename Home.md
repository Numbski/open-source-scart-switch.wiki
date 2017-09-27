![Chinesium 3-port "switch"](https://i.imgur.com/lDNmpxX.jpg)

The first revision of the open source scart switcher will be build around this super-cheap "switch" that can be had on eBay from China for less than $5:

http://www.ebay.com/itm/1-Piece-3-Way-Scart-Splitter-SWITCH-BOX-VIDEO-Cable-Adapter-3-Devices-to-1-TV/222375399763?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649

Conveniently, it isn't a switch at all, but rather a busboard linking all of the lines in a bus - just as we would do in this project.  We will need to sever the busboard into 3 sections, and then use the 74cbt3244 to re-link the buses.

![Inside the top](https://i.imgur.com/8JqlLhC.jpg)

![Bus board bottom](https://i.imgur.com/hPExOwp.jpg)

http://www.ebay.com/itm/QTY-10-SN74CBT3244DW-TI-SOIC-20-OCTAL-BUS-SWITCH-NOS/111405675355?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649

 For the sake of saving on shipping, I bought those through eBay as well, but minus shipping the chips can be had for 50 cents to 75 cents each, depending on package type.  I got SOIC24 chips.  I have breakout boards for SOP24.  I R smert.

![Wrong Breakout Boards.  Bad BOB.](https://i.imgur.com/xMOOxBx.jpg)

The last part I need to source will be click-on, click off spst switches.  Once I have that, we will be effectively following Ben Heck's guide to build a switcher:

https://www.engadget.com/2007/03/13/how-to-make-a-solid-state-a-v-switcher/

The point of this exercise is to get comfortable with the hardware, and document any quirks encountered before introducing things like digital logic into the mix.

As you can see in the photos above, I have begun the process of severing the red, green, blue, and csync busses using a 1/16" drill bit.  I will use those holes to solder to the breakout boards, and cut a straight line using a t-square and an xacto knife.  Holding off on the last part, as I won't need to sever all of those lines, and there may be advantages to keeping some of them.  I'm waiting on parts, so I'm stopping here for now.  --numbski, 20170927
