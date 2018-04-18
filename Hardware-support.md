If you get the message "Driver selection failed" in the BUSMASTER Trace Window, you might not have the correct drivers installed. This page provides information on the supported hardware and driver download information:

* [8 devices](Hardware-support#8-devices) (no support planned yet)
* [ASAM HiL API](Hardware-support#asam-hil-api) (no support planned yet, see https://github.com/rbei-etas/busmaster/issues/103)
* [dSpace](Hardware-support#dspace) (no support planned yet, see https://github.com/rbei-etas/busmaster/issues/119)
* [Eberspächer](Hardware-support#eberspcher) (no support planned yet)
* [ECOM](Hardware-support#ecom) (no support planned yet, see https://github.com/rbei-etas/busmaster/issues/651)
* [Elektrobit](Hardware-support#elektrobit) (no support planned yet, see https://github.com/rbei-etas/busmaster/issues/98)
* [esd](Hardware-support#esd) (no support planned yet)
* [ETAS](Hardware-support#etas) (supported in v1.0.0+)
* [gridconnect](Hardware-support#gridconnect) (no support planned yet)
* [grifo](Hardware-support#grifo) (no support planned yet)
* [I+ME ACTIA](Hardware-support#ime-actia) (no support planned yet)
* [ifak system](Hardware-support#ifak-system) (no support planned yet, see https://github.com/rbei-etas/busmaster/issues/512)
* [Intrepid Control Systems](Hardware-support#intrepid-control-systems) (supported in v1.1.0+)
* [IXXAT](Hardware-support#ixxat) (supported in v1.6.5+)
* [i-View](Hardware-support#i-view) (supported in v1.9.0+)
* [Kvaser](Hardware-support#kvaser) (supported in v1.3.0+)
* [MHS-Elektronik](Hardware-support#mhs-elektronik) (supported in v1.6.0+)
* [National Instruments](Hardware-support#national-instruments) (no support planned yet, see https://github.com/rbei-etas/busmaster/issues/97)
* [Netronics](Hardware-support#netronics) (no support planned yet)
* [NSI](Hardware-support#nsi) (support in v1.9.0+)
* [PEAK-Systems](Hardware-support#peak-systems) (supported in v1.0.0+)
* [Softing](Hardware-support#softing) (no support planned yet, see https://github.com/rbei-etas/busmaster/issues/73)
* [sontheim](Hardware-support#sontheim) (no support planned yet)
* [VCI API](Hardware-support#vci-api) (no support planned yet, see https://github.com/rbei-etas/busmaster/issues/35)
* [Vector Informatik](Hardware-support#vector-informatik) (supported in v1.2.0+)
* [VisionSystems](Hardware-support#visionsystems) (supported in v1.7.0+)

# General note

BUSMASTER does not install any driver global, e.g. in Windows System32. Therefore there should be no influence on other applications on the system. However there is one exception. The LoadLibrary of Windows is clever in the way that it detects when an equally-named library is already loaded, even if it's used by another application. So if you start BUSMASTER first, the same library is used for other applications, e.g. INCA, as well and vice-versa. This might lead to problems if use access the same hardware with two applications and different driver versions.

# 8 devices

## Supported devices

* [USB2CAN](http://www.8devices.com/product/2/usb2can): not supported yet

## Driver Information

The USB2CAN driver is available at http://www.8devices.com/product/2/usb2can/downloads.

## Development kit

The CANAL API description is available at http://www.8devices.com/product/2/usb2can/downloads.

# ASAM HiL API

ASAM HiL API currently defines the standard interface regarding CAN use cases for Hardware-in-the-Loop testing.

## Supported devices

t.b.d.

## Driver Information

t.b.d.

## Development kit

t.b.d.

# dSpace

## Supported devices

t.b.d.

## Driver Information

t.b.d.

## Development kit

t.b.d.

# Eberspächer

## Supported devices

t.b.d.

## Driver Information

t.b.d.

## Development kit

t.b.d.

# ECOM

## Supported devices

* [CANCapture](http://www.cancapture.com/ecom.html): not supported yet

## Driver Information

The ECOM device driver is available at http://www.cancapture.com/ecom.html.

## Development kit

Supporting documents are available at http://www.cancapture.com/ecom.html.

# Elektrobit

Not supported yet. See https://github.com/rbei-etas/busmaster/issues/98

## Supported devices

* http://www.eb-tresos-blog.com/autosar-4-0/solutions/tresos/eb-2100/
* http://www.eb-tresos-blog.com/autosar-4-0/solutions/tresos/eb-5100/
* http://www.eb-tresos-blog.com/autosar-4-0/solutions/tresos/eb-61x0/

## Driver information

t.b.d.

## Development kit

t.b.d.

# esd - electronic system design

## Supported devices

The support should cover at least the following interfaces:

* [CAN-USB/2](http://www.esd.eu/esd2004/german/products/CAN/can-usb-2_e.htm)
* [CAN-USB/Micro](http://www.esd.eu/esd2004/german/products/CAN/can-usb-micro_e.htm)
* [CAN-USB-Mini](http://www.esd.eu/esd2004/german/products/CAN/can-usb-mini_e.htm)

## Driver Information

The drivers are available as part of the CAN SDK.

## Development kit

The CAN SDK is available at http://www.esd.eu/esd2004/german/products/Software/can_sdk_summary_e.htm

# ETAS

The support is available in version 1.0.0+.
Please select "ETAS BOA" respective "ETAS ES581" as hardware interface.

## Supported devices

ETAS BOA supports hardware from other manufacturers as well. The following outlines only the ETAS devices.

These devices work:

* [ES511](http://www.etas.com/en/products/es511.php)
* [ES580](http://www.etas.com/en/products/es580_pcmcia_can_bus_interface_card.php)
* [ES581](http://www.etas.com/en/products/es581.php) (see advices below)
* [ES582](https://www.etas.com/en/contact_form.php?refPageURL=/en/contact.php) (see advices below)
* [ES583](http://www.etas.com/en/products/es583_usb_flexray_bus_interface.php)
* [ES584](https://www.etas.com/en/products/es584_usb_can_fd_lin_bus_interface_module.php) (see advices below)
* [ES592](http://www.etas.com/en/products/es592.php)
* [ES593-D](http://www.etas.com/en/products/es593d.php)
* [ES595](http://www.etas.com/en/products/es595.php)
* [ES910](http://www.etas.com/en/products/es910_rapid_prototyping_module.php)
* [ES921](http://www.etas.com/en/products/es921.php) (Hint: This is an extension board for the ES910)

BUSMASTER has a known problem that prevents ES592, ES593-D, ES595 to be detected under Windows 7 64-Bit.

These devices do not work:

* [ES590/ES591/ES690](http://www.etas.com/en/products/es590_es591_interface_module.php)
* ES6515, ES6516 and [ETAS ES6520](http://www.etas.com/en/products/vci_platform.php). See below for VCI devices.

If your ETAS interface is connected via Ethernet and it is not found in the BUSMASTER Hardware Selection,
try the following:

* Network protection (e.g. firewall) should be down or configured to allow communication from/to the device.
* Use a static IP address in the device's subnet.
* Make sure the [Windows 7 Network Discovery](http://windows.microsoft.com/en-US/windows7/Enable-or-disable-network-discovery) does not change the configuration!
* Don't run the [Hardware Service Pack](http://www.etas.com/en/products/hardware_products-hsp.php) before running BUSMASTER as it could change the device's IP address.

## Driver information

ETAS devices are supported using the ETAS [Hardware Service Pack](http://www.etas.com/en/products/hardware_products-hsp.php). It contains the hardware abstraction layer "ETAS BOA Runtime Framework" and the drivers "ETAS Drivers - ECU and Bus Interfaces" (ED-EBI). It also contains the IP-Manager component which is necessary to automatically configure the Ethernet-connected interfaces, e.g. ES59x.

BUSMASTER supports all current versions of BOA:
* BOA v1.4 since BUSMASTER v1.0.1
* BOA v1.5 since BUSMASTER v2.1.0
* BOA v2 since BUSMASTER v2.2.0

ETAS BOA Runtime Framework could now be downloaded separately at https://www.etas.com/en/downloadcenter/18102.php 

## Driver information - ES581.3 specific

For ES581.3 devices there is a direct driver available if you select "ETAS ES581.3" in the "Hardware Interface" menu. This entry first tries to load ETASneo40.dll and then icsneo40.dll as fall back. BUSMASTER comes with both libraries installed in the application folder. If you experience problems with the distributed drivers try to delete one or the other library. In this case the global installed libraries are used instead.

Driver and firmware versions needs to be compatible. The driver usually comes with a firmware and if configured to do so (default), will automatically flash the firmware to a compatible version. If the firmware is not updated automatically, try to flash manually via the ETAS Hardware Service Pack (HSP). ES581.3 devices with a serial number >=40000 need a firmware version 0.84 at least.

## Information - ES582 specific

For ES582 (USB to CAN/CAN-FD) device, please contact ETAS sales for further information on technical details, pricing, availability

Note: The ES582 functionalities related to CAN-FD are not supported in Open Source. CAN-FD add-on is required to perform CAN-FD related activities.

## Information - ES584 specific

For ES584 (USB to CAN/CAN-FD/LIN) device, please contact ETAS sales for further information on technical details, pricing, availability

Note: The ES584 functionalities related to CAN-FD are not supported in Open Source. CAN-FD add-on is required to perform CAN-FD related activities.


## Development kit

There is an SDK available to implement new hardware underneath the BOA framework called "ETAS BOA Framework Development Add-on", and an SDK to build applications based on BOA called "ETAS ECU and Bus Interfaces Integration Package" (EBI-IP).

Both SDKs are available upon request. The necessary header files of the ETAS BOA Framework Development Add-on are part of the BUSMASTER source codes.

# gridconnect

gridconnect offers some own interfaces and also sell CAN interfaces from PEAK.

## Supported devices

* [CAN USB Adapter](http://gridconnect.com/pcan/can-adapters/can-usb.html): supported via PEAK PCAN
* [RS232 CAN Adapter](http://gridconnect.com/pcan/can-adapters/rs232-can-converter.html): not supported yet
* [USB CAN Interface](http://gridconnect.com/pcan/can-adapters/usb-can-interface.html): not supported yet

A complete list is available at http://gridconnect.com/pcan/can-adapters.html.

## Driver Information

Due to the documented serial protocol, the application has to directly support these interfaces. The driver supplied via the product homepage just supports the USB-to-serial FTDI chip.

## Development kit

The protocol used for RS232 and USB connectivity is documented at: http://gridconnect.com/media/documentation/grid_connect/CAN_USB232_UM.pdf

# grifo

grifo offers CANUSB, which seem to be identical to the CANUSB interface from LAWICEL.

## Supported devices

* [CANUSB](http://www.grifo.com/VARIE/Candip/uk_canUSB.htm): not supported yet

## Driver Information

The CANUSB driver is available in the download section of another page: http://www.canusb.com/

## Development kit

The CANUSB SDK (manual and examples) is available in the download section of another page: http://www.canusb.com/

# I+ME ACTIA

Currently there is only a feature request in issue #364.

## Supported devices

* XS LITE

## Driver information

The driver is available via the download page:
* http://www.ime-actia.de/download.htm
* http://www.ime-actia.de/web_can/software/download_sw.htm

## Development kit

The development kit is only available upon request:
* http://www.ime-actia.de/web_can/software/levelx_driver.htm

# ifak system

## Supported devices

It is intended to support the following devices:
* [isCAN USB](http://www.ifak-system.com/en/communication-automation/mobile-parametration/products/iscan-usb/)

## Driver Information

There is a isCAN Multidriver available for download on the product page.

## Development kit

t.b.d.

# Intrepid Control Systems

The support is available in version 1.1.0+.
Please select "IntrepidCS neoVI" as hardware interface.

## Supported devices

* [ValueCAN3](http://intrepidcs.com/osc_store/product_info.php/cPath/21/products_id/103)

## Driver information

Intrepid devices are supported using the neoVI library (icsneo40.dll). At least version 3.5.1 is required.

There are two installers from Intrepid that install the icsneo40.dll in the Windows %system32% folder:

* [Vehicle Spy Trial](http://intrepidcs.com/support/vspytrial.htm) installs Version 3.5.1.67 or higher and device firmware version 0.71 or higher. This installation is recommended.
* [RP1210/J2534 API Installer](http://intrepidcs.com/support/rp1210j2534api.html) installs Version 3.5.1.61 or higher and device firmware version 0.69 or higher.

## Development kit

Intrepid provides an [API documentation](http://intrepidcs.com/support/ICSDocumentation/neoVIDLL/neoFrameMain.htm) that contains links to download the driver.

# IXXAT

The support is available in version 1.6.5+.
Please select "IXXAT VCI" as hardware interface.

## Supported devices

* [USB-to-CAN compact](http://www.ixxat.com/usb-to-can-compact-interface_en.html?navigation=28828)
* [USB-to-CAN II](http://www.ixxat.com/usb-to-can-ii-interface_en.html?navigation=28800)

## Driver information

* http://www.ixxat.com/download_vci_v3_en.html
* http://www.ixxat.com/download_vci_en.html

## Development kit

* http://www.ixxat.com/download_vci_v3_en.html
* http://www.ixxat.com/download_vci_en.html

# i-View

The support is available in version 1.9.0+.
Please select "i-VIEW" as hardware interface.

## Supported devices

t.b.d.

## Driver information

t.b.d.

## Development kit

t.b.d.

# Kvaser

The support is available in version 1.3.0+.
Please select "Kvaser CAN" as hardware interface.

## Supported devices

* Leaf
* Memorator
* other devices should work

## Driver information

The Kvaser library is installed by the BUSMASTER installer.
In addition you need the "Kvaser Drivers for Windows 2000/XP/Vista/Windows 7".
The download is available at http://www.kvaser.com/downloads.html.
Select "Driver" as "Download Type".
The current version of the drivers is 4.6 (date 2011-11-29).

## Development kit

The [Kvaser CANlib SDK](http://www.kvaser.com/en/developer/canlib.html) provides an Application Programming Interface for interfacing to all Kvaser hardware platforms.
The download is available at http://www.kvaser.com/downloads.html.
Select "Development Kits and Tools" as "Download Type".
The current version of the SDK is 4.6 (date 2011-11-29).

# MHS-Elektronik

The support is available in version 1.6.0+.
Please select "MHS Tiny-CAN" as hardware interface.

## Supported devices

All bus interfaces listed at http://www.mhs-elektronik.de/cgi-bin/mhs.pl?id1=2&id2=0:

* Tiny-CAN I
* Tiny-CAN II-XL
* Tiny-CAN IV-XL
* Tiny-CAN M1
* Tiny-CAN M232

## Driver information

Tiny-CAN devices are supported using the Tiny-CAN API.

## Development kit

t.b.d.

# National Instruments

Not supported yet. See https://github.com/rbei-etas/busmaster/issues/97

## Supported devices

* All bus interfaces listed at http://www.ni.com/comm/ and http://www.ni.com/can/.

## Driver information

t.b.d.

## Development kit

t.b.d.

# netronics

Netronics Ltd. offers the CANdo interface family.

## Supported devices

* [CANdo](http://www.cananalyser.co.uk/): not supported yet

## Driver Information

The driver as well as the CANdo programmer is available as part of the CANdo Installer package available at: http://www.cananalyser.co.uk/download.html

## Development kit

There is a CANdo SDK available at: http://www.cananalyser.co.uk/download.html

# NSI

The support is available in version 1.9.0+.
Please select "NSI CAN-API" as hardware interface.

## Supported devices

An overview of the devices is shown here:
* http://www.altran.fr/a-propos-daltran/les-autres-offres-altran/nsi/outils-et-produits.html

The following devices are supported:
* CAN PCMCIA family
* CAN PCI family
* MUXy
* MUXy BOX
* MUXy light
* MUXy 2010
* MUXy BOX 2

## Driver information

The driver is available via the download page:
* http://www.altran.fr/a-propos-daltran/les-autres-offres-altran/nsi/outils-et-produits/telechargements.html

## Development kit

t.b.d.

# PEAK-Systems

The support is available in version 1.0.0+.
Please select "PEAK USB" as hardware interface.

## Supported devices

* [PCAN-USB](http://www.peak-system.com/Product-Details.49+M578cbdb898b.0.html?&L=1&tx_commerce_pi1[catUid]=6&tx_commerce_pi1[showUid]=16)

## Driver information

PEAK devices are supported using the PCAN API and the Peak OEM drivers.

The PCAN API was obtained by RBEI and is delivered by BUSMASTER. It is installed as canapi2.dll in the BUSMASTER installation folder.

The Peak OEM drivers are part of the following download: http://www.peak-system.com/fileadmin/media/files/usb.zip.
Execute the contained PeakOemDrv.exe to install the drivers. The default location is C:\Program Files\PCAN\Drivers.

## Development kit

The Development Kit was obtained by RBEI and is not available for free download.

# Softing

Not supported yet. See https://github.com/rbei-etas/busmaster/issues/73

## Supported devices

* All bus interfaces listed at http://www.softing.com/home/en/automotive-electronics/products/hardware/bus-interfaces/index.php?navanchor=3010007.

## Driver information

The driver is available on their [download page](http://www.softing.com/home/en/automotive-electronics/downloads/drivers-demos.php?T=2&G=1&P=5).

## Development kit

Softing devices can be used with their CAN-API or as VCIs (see below).

# sontheim

Not supported yet.

## Supported devices

An overview of CAN interfaces is available at:
http://www.sontheim-industrie-elektronik.de/en/products/interfaces.html

## Driver information

t.b.d.

## Development kit

t.b.d.

# VCI (Vehicle Communication Interfaces) API

Not supported yet. See https://github.com/rbei-etas/busmaster/issues/35

## Supported devices

* ETAS ES6515
* ETAS ES6516
* [ETAS ES6520](http://www.etas.com/en/products/vci_platform.php)

## Driver information

t.b.d.

## Development kit

t.b.d.

# Vector Informatik

The support is available in version 1.2.0+.
Please select "Vector XL" as hardware interface.

## Supported devices

* CANcardXL
* CANcaseXL
* VN1610/VN1611
* VN1630/VN1640
* other devices should work

## Driver information

Vector devices will be supported using the [Vector XL Driver Library](http://www.vector.com/vi_xl_driver_library_en.html). The current version is [7.5](http://www.vector.com/downloads/drivers/xl_lib75.zip). It gets installed at "C:\XL Driver Library".

In addition the Vector Driver Setup should be run. The current version for Windows XP/Vista/7, 32 bit is [7.7.52](http://www.vector.com/downloads/drivers/Vector_Driver_Setup_7_7_52.zip). Others versions are available in the [Vector Download-Center](https://www.vector.com/vi_downloadcenter_en.html). The drivers get installed at "C:\Windows\System32\drivers".

## Development kit

The [Vector XL Driver Library](http://www.vector.com/vi_xl_driver_library_en.html) includes the API. The current version is [7.5](http://www.vector.com/downloads/drivers/xl_lib75.zip). It gets installed at "C:\XL Driver Library".

# Vision Systems

The support is available in version 1.7.0+.
Please select "VScom" as hardware interface.

## Supported devices

All devices on http://visionsystems.de/1_1_5.html should be supported:

* [VScom USB-CAN ISO](http://visionsystems.de/produkte/426.html)
* [VScom USB-CAN P](http://visionsystems.de/produkte/425.html)
* [VScom USB-CAN](http://visionsystems.de/produkte/420.html)
* [VScom NET-CAN 120 WLAN](http://visionsystems.de/produkte/428.html)
* [VScom NET-CAN 110](http://visionsystems.de/produkte/422.html)
* [VScom PCI-2CAN](http://visionsystems.de/produkte/423.html)
* [VScom SER-CAN](http://visionsystems.de/produkte/421.html)

## Driver information

A driver download is available on the download page at http://visionsystems.de/downloadcenter.php

## Development kit

The VSCAN API is available on the download page at http://visionsystems.de/downloadcenter.php
