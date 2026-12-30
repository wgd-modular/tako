# TAKO

A little octopus that turns a SOIC-16 chip into a DIP-16 one. Tako is Japanese for octopus.

![tako](design-resources/tako.png)

I still had a bunch of SOIC LM13700s lying around and needed them in DIP. Every pin goes straight to the pin with the same number, so it works for any other chip with the same pinout in both packages too. SOIC-14 and SOIC-8 also fit, just put them at the end with the notch.

<img src="design-resources/render.png" width="400">

### Ordering

Upload `pcb/gerbers.zip` to JLCPCB. 2 layers, 1.6mm, black, HASL with lead. Check the surface finish, JLC likes to preselect OSP and then all the silver parts turn out copper.

### Building

Solder the chip first, dot to the white dot. The round pads right next to the legs mostly belong to other pins, so check for bridges before you go on.

For the pins use something round with about 0.5mm, cut off 1N4148 legs work well or a turned pin strip. Normal square pin headers are too thick and will ruin your socket. Put the pins into a spare DIP-16 socket while soldering so they stay straight.

The board is 11.2 x 20.6mm, so a bit wider than a normal DIP chip. Check that there is enough space around your socket.

Rev 1 is not tested yet.

### License

Free for private, non-commercial use. Companies are not allowed to use it. See [LICENSE](LICENSE).
