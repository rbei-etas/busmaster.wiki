This page contains information on supported hardware and driver download information.

# ETAS

## Supported devices

* [ES511](http://www.etas.com/en/products/es511.php) (using CAN_BOA)
* ES581.2 (using CAN_ES581 or CAN_BOA)
* [ES581.3](http://www.etas.com/en/products/es581.php) (using CAN_ES581 or CAN_BOA)
* [ES592](http://www.etas.com/en/products/es592.php) (using CAN_BOA)
* [ES595](http://www.etas.com/en/products/es595.php) (using CAN_BOA)
* other devices should work (using CAN_BOA)

## Driver information

ETAS devices (using CAN_BOA) are supported using the ETAS [Hardware Service Pack](http://www.etas.com/en/products/download_center.php?entrylist=9751). It contains the run-time framework, the ETAS Drivers - ECU and Bus Interfaces (ED-EBI) and firmware files.

For ES581 devices (using CAN_ES581) please refer to the Intrepid driver information below.

## Development kit

# Intrepid

## Supported devices

* [ValueCAN3](http://intrepidcs.com/osc_store/product_info.php/cPath/21/products_id/103) (using CAN_ES581)

## Driver information

Intrepid devices are supported using the neoVI library.
The driver (icsneo40.dll) is available as part of the [Vehicle Spy Trial](http://intrepidcs.com/support/vspytrial.htm).
icsneo40.dll needs to be manually copied in the Windows %system32% folder.

## Development kit

Intrepid provides an [API documentation](http://intrepidcs.com/support/ICSDocumentation/neoVIDLL/neoFrameMain.htm) that contains links to download the driver.

# PEAK-Systems

## Supported devices

* [PCAN-USB](http://www.peak-system.com/Product-Details.49+M578cbdb898b.0.html?&L=1&tx_commerce_pi1[catUid]=6&tx_commerce_pi1[showUid]=16) (using CAN_USB_PEAK)
* [PCAN-Dongle](http://www.peak-system.com/Produktdetails.49+M5a16c83449b.0.html?&L=1&tx_commerce_pi1[catUid]=6&tx_commerce_pi1[showUid]=18) (using CAN_PP_PEAK)

## Driver information

PEAK devices are supported using the [PCAN API](http://www.peak-system.com/fileadmin/media/files/usb.zip) (canapi2.dll).

## Development kit

The [PCAN API](http://www.peak-system.com/fileadmin/media/files/usb.zip) download contains the necessary include files to use the driver.
