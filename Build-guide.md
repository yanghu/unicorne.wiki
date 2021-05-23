# Unicorne V1 Build Guide

## Parts

If you're building your own from scratch, use the
[ibom](https://yanghu.github.io/unicorne/artifacts/ibom/unicorn-ibom.html) to
figure out which parts to buy. LCSC part number is included there. 

If you got the kit, you only need the following parts

### Required

| Item                  | Count | Remark                                           |
|-----------------------|-------|--------------------------------------------------|
| PCB kit               | 1     | Includs pcb, plate and bottom                    |
| Key switch            | 42-44 | 44 keys, but you can use encoders in 2 positions |
| MX hotswap sockets    | 42-44 | I bought from [boardsource.xyz](https://boardsource.xyz/store/5eca066464caf04f83aa647f)|
| Screw M2 6mm          | 2     | For OLED cover install                           |
| M2 nut                | 2     | for OLED cover install
| Screw M2 4mm          | 14    | To use with copper standoff spacers              |
| Spacer M2 9mm or 10mm | 7     | Sits between top and bottom plates.              |
| Rubber foot           | 4     | [amazon](https://www.amazon.com/gp/product/B01N74P0QB/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1) or [this](https://www.aliexpress.com/item/32839661456.html?spm=a2g0s.9042311.0.0.69e64c4dJFO4IR) |

### Optional

| Item                | Count | Remark                                  |
|---------------------|-------|-----------------------------------------|
| OLED module         | 1     | Same model used on Crkbd. [boardsource](https://boardsource.xyz/store/5eca406de7e0515b382b5532) |
| 4x1 pin male header | 1     | Usually included with OLED module       |
| EC11 Encoders       | 0-2   | Optional. Support maximum two encoders. |

### Some notes and recommended links.

* Encoder: Make sure you get the **short shaft** encoders. The regular ones with
20mm shaft will be much higher than the keycaps. Buy the 15mm shaft ones like
[this](https://www.amazon.com/gp/product/B07R8JPM6D/ref=ppx_yo_dt_b_asin_title_o06_s00?ie=UTF8&psc=1)
There're some Amazon sellers claims "short shaft" but sends 20mm shaft encoders.
See the [picture](../artifacts/pics/red-glow.jpg) to see the end result with
correct encoder.
* I used 10mm copper spacers (female on both sides) in [this
kit](https://www.aliexpress.com/item/32879956829.html?spm=a2g0s.9042311.0.0.69e64c4dJFO4IR).
You can use other styles or even 3d print plastic spacers. The through-hole on 
the PCB is pretty large to let the spacer through.
* I used this Scotch bumpers for rubber foot.
smaller foot is also good


## Testing the board

If you got the kit from me, the board is already flashed with the default
keymap. If not, you can flash the keyboard and test before proceeding. 

Connect the keyboard to the computer and flash it following QMK's
[guide](https://docs.qmk.fm/#/newbs_flashing). To get the board into bootloader
mode, long press the reset switch. (Should press it for 3-5 seconds)

![switch](pics/switch.png)

Once flahed, the keyboard should boot with a music from the buzzer. The
backlight should glow blue as well.

### (Optional) Testing the keys

This step is optional and do it at your own risk. You need a cable that you can
short two contacts on the board. One handy tool is a TRRS cable.(use the tip on
both sides)

After you have flashed the firmware and keyboard loaded, find a keyboard tester
site like [this](https://www.keyboardtester.com/tester.html). Connect the bare
board. 

Now, locate the test points on the bottom left/right corners of the board. Use
your cable to short the column/row contacts. Start by holding one end of your
cable at `ROW0` pad on bottom left, and touch the `COL` 0 through 5. Then repeat
form the other rows. Then do the same on bottom right for columns 6 to 11.

Note: 
* Some keys on the bottom row are layer keys that will show no sign on the
tester page. 
* Also, the test points doesn't work well for row3, since not
all columns are defined on row3. I observed weird behavior when testing row3
using the test points. You can instead directly short the pads on the bottom
side for row3, see the last picture below.

![test point](pics/tp.png)
![use test poing](pics/tp-use.png)
![directly short pad](pics/tp-pad.png)

## Soldering 

### Hotswap sockets

Solder the hotswap sockets to the bottom side of the board. First put the
socket in place, make sure you put it in the right orientation: the socket
should not blocking the center hole. 

![socket should not block the hole](pics/socket.png)

I find it easier to keep the socket in place, by sticking the solder tip to the
cavity of the socket pin and heat it/feed solder. After solder melts, use the
solder wire to stablize the socket body while releasing the solder tip. 

If you intend to use encoder, do not solder the sockets on those keys.

### OLED(optional)

The OLED should on the top side, and `GND` pin is at bottom right when the
keyboard is facing you. 

Make sure the insert the pins all the way in. With this height, the OLED screen
sits flush to the top of plate. 

![oled](pics/oled-height.png)

Once soldered, connect the board to computer and you should see QMK logo on the
screen if things are properly working.

![oled](pics/oled.png)

### Encoder(optional)

There are two encoder sockets on the board, both on the thumb cluster outside.
You can skip this step and just put key switches instead of encoders.

Insert the encoder from the top of the board (the side with encoder courtyard
drawing). Solder it from the back side. Encoders with 15mm shaft is great for MX
keycaps, as you can see in the gallery.

## Assembly

The Unicorne board mounts the top and bottom plate with a spacer in between. The
middle PCB is floating, held by key switches on the top plate. There're
through holes on the PCB to allow spacers to pass through. I used 10mm copper
standoff and here's how it looks from the side: you can see there's plenty of
space and you may use a 8mm or shorter spacer. (You may need to clip the OLED
pins since they're the tallest part on the bottom side of PCB)




