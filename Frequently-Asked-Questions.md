# Model: CA378-AOIS
* ## About AutoFocus / OIS
### Q1-1: Tell me about Auto Focus settings.
A1-1: The default setting is Closed Loop Auto Focus.<br>
Although Open Loop Auto Focus can be set in the specifications, we recommend Closed Loop Auto Focus with high accuracy.
### Q1-2: How to get the AF driver data sheet?
A1-2: Please email us at ca-qa@centuryarks.com.<br>
NDA may be required for some specifications.
### Q1-3: Can you provide AF/OIS register information?
A1-3: NDA is required to disclose register information.<br>
Please email us at ca-qa@centuryarks.com.<br>
If you want to move immediately, we have prepared a sample program. Please refer to the following.<br>
https://github.com/centuryarks/Sample/blob/master/CA378-AOIS/JetsonTX2/src/af_control.c<br>
https://github.com/centuryarks/Sample/blob/master/CA378-AOIS/JetsonTX2/src/ois_control.c

* ## About Specification
### Q2-1: How to get CA378-AOIS product specifications (data sheet)?
A2-1: We provide it individually by e-mail.<br>
Please contact us by email at ca-qa@centuryarks.com.

* ## About Connector
### Q3-1: Tell me the pin assignment & desctiption.
A3-1: [click here](https://github.com/centuryarks/Images/blob/master/faq/PinAssignment.png)
### Q3-2: About the connector on the receiving side (board side) connected to the camera module
A3-2: We recommend CPB0334-0150F made by SMK.<br>
Please contact us if you wish to customize CA378-AOIS, such as changing the connector fitting height.

* ## About Driver
### Q4-1: How to get the IMX378 driver source code?
A4-1: It is published on our GitHub.<br>
The driver source code of JetsonTX2 is as follows.<br>
https://github.com/centuryarks/CA378-AOIS/tree/master/JetsonTX2/src

* ## About RegisterMap
### Q5-1: Tell me about register map information of IMX378.
A5-1: Please email us at ca-qa@centuryarks.com.<br>
NDA may be required for some information.<br>
Information that is not disclosed by the sensor manufacturer cannot be disclosed.

* ## About IR filter
### Q6-1: Is it possible to remove or replace the CA378-AOIS IR Cut Filter?
A6-1: Depending on the quantity, etc., it can be customized at our group factories.<br>
Please email us at ca-qa@centuryarks.com.

* ## About lens
### Q7-1: Is it possible to change the CA378-AOIS lens?
A7-1: Depending on the suitability of the lens and quantity, it can be customized at our group factories.<br>
Please email us at ca-qa@centuryarks.com.
### Q7-2: Is it possible to purchase with the CA378-AOIS lens removed?
A7-2: We can't sell because we can't do the imaging test at the time of assembly.<br>
However, if you may be able to perform an imaging test using a removable reference lens, please email us at ca-qa@centuryarks.com.
### Q7-3: Is it possible to change the angle of view and focal length without modifying CA378-AOIS?<br>
A7-3: I think that it can be changed a little with an external lens attachment, but it cannot be changed with the current camera module.

* ## About Raspberry Pi
### Q8-1: How to set up a quick Raspberry Pi environment?
A8-1: The procedure for using a Raspbian image with SSP library installed is as follows.<br>
(1) Download the following image.<br>
https://www.centuryarks.com/images/product/sensor/2018-11-13-raspbian-stretch-CA378-AOIS.zip<br>
(2) Follow the Raspbian installation guide.<br>
https://www.raspberrypi.org/documentation/installation/installing-images/README.md<br>
For manual installation, refer to page 4 of the following procedure.<br>
https://github.com/centuryarks/CA378-AOIS/tree/master/Raspi3
### Q8-2: Is it possible to use an ISP because the frame rate is low on the Raspberry Pi?
A8-2: Unfortunately, this is Broadcom's proprietary (*1) and at this time, no user is allowed to access the ISP.<br>
(*1) Indicates that the source code, specifications, standards, structure, etc. are not disclosed.<br>
The specific company or organization has the right and its specific details are not disclosed.<br>
However, ISP can be used for the TinkerBoard compatible I/F board set that will be released soon.<br>
We plan to provide image quality adjustment files that have been ISP tuned as default.<br>
Customization can be adjusted for a fee, so please contact ca-qa@centuryarks.com for details.

* ## About Jetson
### Q9-1: Does CA378-AOIS_JSX2_2L support MIPI 4Lane?
A9-1: No, only MIPI 2Lane is supported.
### Q9-2: Can Jetson TX2 board set (CA378-AOIS_JSX2_2L) be used with Jetson Xavier?
A9-2:<br>
[HARDWARE]<br>
CA378-AOIS's Jetson TX1 / TX2 development kit [I / F Board for Jetson] can be connected because the connector to the Xavier main unit is the same.<br>
However, in Xavier, there are places where the power supply voltage is partly different from TX2, and it is necessary to replace the regulator IC.<br>
The approximate specifications for the connection between the Xavier specification and our CA378-AOIS I/F board are as follows.<br>
Resolution and frame rate: 12M @ 30fps<br>
MIPI 2Lane x 6 (Xavier itself can connect up to 8)<br>
[SOFTWARE]<br>
Development plans are under consideration. Please contact us if you have any requests.<br>
*Depending on the customer's business plan, individual consultation is also available. <br>
Please contact ca-qa@centuryarks.com.
### Q9-3: Is image quality adjustment possible with Jetson?
A9-3: Although you cannot adjust the image quality by yourself or our company, here are the answers we received from NVIDIA.<br>
NVIDIA answers are as follows:<br>
Yes, if you care about the image quality you have to go through the tuning process. <br>
BTW, you need camera scaling partner to help to go through this. <br>
We can't release the tuning tool due to IP and other business agreement issue, however we have enable camera partner to provide the support for customers, please find their information from below page:<br>
https://developer.nvidia.com/embedded/community/partners

* ## RegisterSetting
### Q10-1: The IMX378 specification supports RAW/12/10/8 output image formats.<br>Can you provide documentation on register settings for each output format?<br>Is it possible to change the clock setting?<br>
A10-1: Please contact ca-qa@centuryarks.com for NDA for register setting information specifications.<br>
As for the clock system setting, there is a sensor manufacturer non-disclosure register as well as expert knowledge, so user setting is difficult.<br>
The register setting information file for each mode* is available on the following site.<br>
*For the list, see the link of <ModeList> on the right<br>
https://github.com/centuryarks/Sample/tree/master/CA378-AOIS/RegisterSettings<br>
We also accept requests for register setting information files for other modes, but it will take about 2 or 3 weeks to create, so please contact ca-qa@centuryarks.com with your desired mode.