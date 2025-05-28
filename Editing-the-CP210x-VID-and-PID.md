# Why does the VID and PID need to be edited

# Which UART interfaces are working

# Editing the PID and VID for the CP210x

Using the [software provided by Silabs in AN721SW](https://www.silabs.com/documents/public/example-code/AN721SW.zip) (the makers of the UART chip), you will need to edit the VID and PID of the chip to emulate a Prolific PL2303HXA. This means editing the Vendor ID to 0x067b and the Product ID to 0x2303 . This is not irreversible, but may cause a BSOD in Windows, and is [hard to reverse without Linux access](https://blog.manzelseet.com/fixing-cp2102-with-custom-vidpid.html).

## Under Windows

### Warning about Windows 11

### Simplicity Studio

### Using the SMT tool and configuration

## Under Linux

