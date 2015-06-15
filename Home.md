# The DRV8711 Library 

Datasheet:  http://www.ti.com/lit/ds/symlink/drv8711.pdf

Prototype hardware (Orginally used with / example code supplied for MSP430, this library will address using this with Arduino):  http://www.ti.com/tool/BOOST-DRV8711

## Details regarding control pins:

CS should be set HIGH for the relevant chip being addressed, before initiating SPI communication, and low afterwards  The Library handles this.  Simply set your CS pin to the pin number its connected to (for each driver connected, you can share SCK, MISO(to SDATO) and MOSI (to SDATI), each chip must have its own CS pin)


The RESET pin on the DRV81711 clears all the registers.  NB if you run more than one driver, note that example sketch in the beginning of the setup(), toggles the reset pin.  Do this ONLY ONCE after power up, not before setting up each chip on the bus.  If you do this, it will reset the previous chip you initialised, when you reset before trying to init the current chip...


## **Explaining the _stepper.begin (60, 8, 2, 0, 1, 0)_ ; statement:**

"stepper" is the name of your object you declare in the sketch, for example:

DRV8711 stepper(CSpin) ;  

and "begin" is one of the functions in this library.  In this case, it sets the initial values of some of the control registers on the DRV8711:

The values for each of these bytes are, in order:

1.  Drive
2.  Microstep
3.  Decay Mode
4.  Gate Speed
5.  Gate Drive
6.  Deadtime

Each of these variables map back to an entry in DRV8711.h:


### Drive

No idea, original Author, please assist

### Microstep:
Select from one of these values:

1/2/4/8/16/32/64/128/256

In microstep mode, if you are using for example, a 1.8 degree stepper motor with 200 steps per rotation in fullstep, and you set Microstepping to 32 (which means 1/32nd microstep size) then it would take 200*32 = 6400 steps to rotate the motor 1 full revolution

### Decay Mode

original Author, please assist


### Gate Speed

original Author, please assist

### Gate Drive

original Author, please assist

### Deadtime

No idea, original Author, please assist

## Other Library Functions

### stepper.get_status (), HEX

Original author to add details please

### stepper.clear_status

Original author to add details please

### stepper.save_to_eeprom ();

Original author to add details please

### stepper.load_from_eeprom ();

Original author to add details please

### stepper.begin (); WITH EEPROM and WITHOUT EEPROM

Original author to add details please

### stepper.power ();

Original author to add details please -  THIS SOUND LIKE THE THING I WAS LOOKING FOR! in Issue 1? Author please elaborate?  I found 

stepper.power(DRV8711_FULL);

and 

stepper.power(DRV8711_HALF);

but hoping we have more flexibility?  10%, 40%, 90%, etc?

### stepper.end ();

Original author to add details please

### stepper.set_enable ();

Sets the Enable Bit.  See https://e2e.ti.com/support/applications/motor_drivers/f/38/t/359787 for details
