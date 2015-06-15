# The DRV8711 Library is designed to control the TI DRV8711 Predriver chip.

Datasheet:  http://www.ti.com/lit/ds/symlink/drv8711.pdf

Prototype hardware (Orginally used with / example code supplied for MSP430, this library will address using this with Arduino):  http://www.ti.com/tool/BOOST-DRV8711

## Details regarding control pins:

CS should be set HIGH for the relevant chip being addressed, before initiating SPI communication, and low afterwards  The Library handles this.  Simply set your CS pin to the pin number its connected to (for each driver connected, you can share SCK, MISO(to SDATO) and MOSI (to SDATI), each chip must have its own CS pin)


The RESET pin on the DRV81711 clears all the registers.  NB if you run more than one driver, note that example sketch in the beginning of the setup(), toggles the reset pin.  Do this ONLY ONCE after power up, not before setting up each chip on the bus.  If you do this, it will reset the previous chip you initialised, when you reset before trying to init the current chip...


## **Explaining the stepper.begin (70, 32, 2, 0, 1, 0) ; statement:**



