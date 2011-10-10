If you get the message "Driver selection failed" in the BUSMASTER Trace Window, you might not have the correct drivers installed. This page provides information on the supported hardware and driver download information.

# ETAS

## Supported devices

* [ES511](http://www.etas.com/en/products/es511.php) (using CAN_BOA)
* [ES581](http://www.etas.com/en/products/es581.php) (using CAN_ES581 or CAN_BOA)
* [ES592](http://www.etas.com/en/products/es592.php) (using CAN_BOA)
* [ES595](http://www.etas.com/en/products/es595.php) (using CAN_BOA)
* other devices should work (using CAN_BOA)

To be tested: ES51x, ES580, ES590, ES593, ES690, ES910

## Driver information

ETAS devices (using CAN_BOA) are supported using the ETAS [Hardware Service Pack](http://www.etas.com/en/products/download_center.php?entrylist=9751). It contains the run-time framework, the ETAS Drivers - ECU and Bus Interfaces (ED-EBI) and firmware files.

For ES581 devices (using CAN_ES581) please refer to the Intrepid driver information below.

## Development kit

# Intrepid

## Supported devices

* [ValueCAN3](http://intrepidcs.com/osc_store/product_info.php/cPath/21/products_id/103) (using CAN_ES581)

## Driver information

Intrepid devices are supported using the neoVI library (icsneo40.dll). It must be installed in the Windows %system32% folder. There are two versions of the driver available.

* Version 3.5.0.9 gets installed as part of the [RP1210/J2534 API Installer](http://intrepidcs.com/support/rp1210j2534api.html). This version supports just one CAN channel.
* Version 3.5.1.67 is available as part of the [Vehicle Spy Trial](http://intrepidcs.com/support/vspytrial.htm). This version supports also the second CAN channel, e.g. ValueCAN3. icsneo40.dll needs to be manually copied in the Windows %system32% folder.

## Development kit

Intrepid provides an [API documentation](http://intrepidcs.com/support/ICSDocumentation/neoVIDLL/neoFrameMain.htm) that contains links to download the driver.

# Kvaser

## Supported devices

The support is about to be implemented. Stay tuned...

## Driver information
Kvaser devices will be supported using the CANlib. The current version is [4.6](http://www.kvaser.com/index.php?option=com_php&Itemid=288&swprod=d15521877e47bec2e1cb7d60be963905).

## Development kit
The [Kvaser CANlib SDK](http://www.kvaser.com/en/developer/canlib.html) provides an Application Programming Interface for interfacing to all Kvaser hardware platforms. The current version is [4.6](http://www.kvaser.com/index.php?option=com_php&Itemid=288&swprod=fb35b0d68f9075389577881fa741ce63).

# PEAK-Systems

## Supported devices

* [PCAN-USB](http://www.peak-system.com/Product-Details.49+M578cbdb898b.0.html?&L=1&tx_commerce_pi1[catUid]=6&tx_commerce_pi1[showUid]=16) (using CAN_USB_PEAK)

## Driver information

PEAK devices are supported using the [PCAN API](http://www.peak-system.com/fileadmin/media/files/usb.zip) (canapi2.dll).

## Development kit

The [PCAN API](http://www.peak-system.com/fileadmin/media/files/usb.zip) download contains the necessary include files to use the driver.

# Vector Informatik

## Supported devices

The support is about to be implemented. Stay tuned...

## Driver information

Vector devices will be supported using the [Vector XL Driver Library](http://www.vector.com/vi_xl_driver_library_en.html). The current version is [7.5](http://www.vector.com/downloads/drivers/xl_lib75.zip).

## Development kit
The [Vector XL Driver Library](http://www.vector.com/vi_xl_driver_library_en.html) includes the API. It gets installed at "C:\XL Driver Library".
