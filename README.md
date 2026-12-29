# BLVMGNCube_Build

<pre>

============================================
BUILD STATUS: IN PROGRESS
============================================

I've come to inherit an old project from FB market place which was free when I bought a used ender 3 (05/13/2021).
He said he was planning to transfer the electronics parts on the E3 to the BLV MGN Frame and take it from there. 
Unfortunately he lost the bed that came with the kit and the project was put on hold. 
His wife got fed up that his project was just taking up space in their home so he had to let it go. 

</pre>

![image](https://user-images.githubusercontent.com/85612975/217283968-1fb5ded9-ec86-429c-8207-0e14b95588f8.png)

<pre>

Here's the BOM when I got the kit.
Extrusions: Full BLV Frame All metal kit from AliExpress (url https://www.aliexpress.us/item/2255801095103872.html?spm=a2g0o.productlist.main.111.a67a516934a58A&algo_pvid=694ec4a6-d118-4e1b-82b6-2a246fdb2c44&algo_exp_id=694ec4a6-d118-4e1b-82b6-2a246fdb2c44-55&pdp_ext_f=%7B%22sku_id%22%3A%2210000015591032066%22%7D&pdp_npi=2%40dis%21USD%21307.43%21307.43%21%21%21%21%21%4021224e9b16751041953849000d0666%2110000015591032066%21sea&curPageLogUid=wZVW1dkNe8kX&gatewayAdapt=glo2usa4itemAdapt&_randl_shipto=US)
Mobo: BTT SKR Mini E3 v1.2
ABL: Inductive Proximity Probe
Stepper Motors: 5 Generic Motors
PSU: 12V Generic
Extruder: All Metal MK8
Hotend: V6 Clone 

Getting the frame it was already pre built and square. I'll have to tear it down to be sure that it would be square.

The project was also put on the shelf on my end as there was no good alternative for the corroded rails at the time. Up until a few months ago, so here we are. trying to make this build with the cheap parts i have around.


PSU Wiring
https://howchoo.com/media/nj/hl/nz/ender-3-meanwell-psu-wiring.jpeg?width=900&auto=webp&quality=70

Timeline:

Ordered Parts:


Arrived:
02/08/2023 - Meanwell LR350 24v () 
02/08/2023 - 310x310mm Aluminum HotBed, no 350mm available at my end that was cheap and fast.
 - Silicon Bed spacer
 - M3x35mm bed screw
 - Dual Z Adapter Board
 - Bed Insulation
 - Magnetic PEI Spring Steel Sheet textured
 - PEI Sheet smooth 
 - 5x 400mm Linear Rails
 - SSR 040DA
 - EP2 Grease for Lead Screw
 - Optical End Switch
 - Cable Sleeve
 - DIN Rail
02/19/2023 - Frame is Built but chains are grinding. refitted gear teeth height.
02/20/2023 - All parts have arrived aside from the PEI Spring steel sheet plate

As per testing the bed was work but found out that the SKR Mini E3 Board I got has a broken mosfet in the FAN0.

doing a little search i was able to find this thread. Which looks like a common issue of this board. 
https://www.reddit.com/r/BIGTREETECH/comments/k00zkt/bypassing_burnt_heatbed_mosfet_on_skr_mini_e3_v12/

Broken Q2 Mosfet suitable replacement: 
IPD036N04LG 036N04L TO-252 data sheet ([IPD036N04L-Infineon.pdf](https://github.com/coolikot/BLVMGNCube_Build/files/10678586/IPD036N04L-Infineon.pdf))
https://datasheetspdf.com/pdf/1456904/Infineon/IPD036N04LG/1

AO3400A SOT23 (Same layout)
https://www.digikey.com/en/products/detail/alpha-omega-semiconductor-inc/AO3400A/1855772

Reported Issue under:
https://github.com/bigtreetech/BIGTREETECH-SKR-mini-E3/issues/238

SKR mini E3 v1.2 manual
([BTT SKR MINI E3 V1.2manual.pdf](https://github.com/coolikot/BLVMGNCube_Build/files/10678599/BTT.SKR.MINI.E3.V1.2manual.pdf))
https://github.com/bigtreetech/BIGTREETECH-SKR-mini-E3/blob/master/hardware/BTT%20SKR%20MINI%20E3%20V1.2/BTT%20SKR%20MINI%20E3%20V1.2manual.pdf

Will still try to fix said SKR Mini E3 v1.2 but for now will run the config below

02/25/2023 SKR Mini E3 v1.2 Troubleshooting 
-Replaced Mosfet with IRLML6344TR but still not working.
-Followed trace and voltage readings with SKR Mini E3 V3 shows that Pin 8 - Fan0 and Pin 9 - Fan0 PWM does not provide proper voltages
-Hence safe to assume that Mosfet Controller 
</pre>

![332646703_1680016732415495_4960941776798151138_n](https://user-images.githubusercontent.com/85612975/221406621-4d42990c-2461-42c0-a9d4-fc53ac96ac6a.png)

SKR Mini E3 v1.2 Mosfet Layout

![332790446_8818261928246363_8332014705890271909_n](https://user-images.githubusercontent.com/85612975/221406637-5884058b-7b70-4416-9712-3633eefd9641.png)

SKR Mini E3 V3.0 Mosfet Layout

![328021644_894454138529228_2509355167094879250_n](https://user-images.githubusercontent.com/85612975/221406657-ca561c88-f856-4d92-b48b-e8fb44f27121.png)

<pre>
XY Endstop : Optical Endswitch
Z Endstop : BL Touch
Extruder : Orig BMG will convert to Orbiter 2.0 with filament Runout sensor
Motherboard : SKR Mini E3 V3.0
Hotend : V6 Clone will upgrade to Phaetus Dragon once proper thermistor/heating cartridge arrive
ToolHead : Minimalistic Fan Duct in DD Config

02/20/2023 : All built and moving figuring out the firmware. Currently getting dragged when trying to home
02/21/2023 : Figured out what's causing the drag, the BTT SKR mini E3 V3 official firmware is causing it. Made my own marlin config everything is now okay.
02/22/2023 : Bed offsets are properly configured, as I am using at 310x310mm bed instead of 350x350.
Firmware Guide: 
Home Offset Explanation: https://www.youtube.com/watch?v=8MQRxBISYmU
CoreXY Marlin Setup : https://www.youtube.com/watch?v=tK_YqSbDpZ4&

Additional Print Parts: 
LCD: https://www.printables.com/model/189754-ender-5-rotatable-lcd-holder-with-lcd-cover/files


Things left to do (Build Phase1) 
***Wiring harness to be done (2meter)
1.) Fans:- Done 01/13/2025
HotEnd Fan
Fan1
Fan2
2.) 5V YSplit for Optical EndSwitch - done 02/24/2023
3.) Change Thermistor end port connection to 2PIN JST - done 02/24/2023
4.) BLTouch extender to 5Pin JST - Done 01/13/2025
5.) Endstop Switches from dupont to 2PIN JST - done 02/24/2023
6.) Change XYZZ Motor Connectors from Dupont to 6pin JST - Done 01/13/2025

***Wiring- Done 01/13/2025
***Filament Holder- Done 01/13/2025
***Tuning - Done 01/13/2025
***PANELS?

Design/Find Models for:
Make PSU Cover with Switch and Plug Control - done 02/24/2023
Make Mobo Mount - done 02/24/2023
Make LCD Mount
Cable Chains
Removable Bed stops - done 02/23/2023
Bed Cable Support

To Print: 
LEDs Horizontal : https://www.thingiverse.com/thing:3675107
LEDs Vertical : https://www.thingiverse.com/thing:3581540
DONE : Spool Holder : https://www.thingiverse.com/thing:4772137/files
DONE : Mobo Mount : https://www.printables.com/model/360257-bigtreetech-skr-mini-e3-v3-holder

Remix Files: 
PSU Mount : https://www.thingiverse.com/thing:3080538
PSU Cover : https://www.thingiverse.com/thing:3450424
Z Endstop : https://www.thingiverse.com/thing:2512807/files
Bed Knob : https://www.thingiverse.com/thing:4766542


01/13/2025 : Did scheduled maintenanced added the following
 -Filament Runout Sensor = https://www.printables.com/model/389504-ercf-smart-filament-motion-sensor/comments
 -added Hula Feet for and remixed a mount for BLV : https://www.printables.com/model/873633-hula-v10-anti-vibration-feet-for-prusa-mk34-core-o
 -Added built in eibos filament dryer
 -Changed over to klipper:
  <img width="800" height="451" alt="5863d1de-d213-4ff1-9dd3-45e994df1398" src="https://github.com/user-attachments/assets/832dedb4-be16-4473-b58d-e8bfa1f9b8ba" />
01/21/2025 : FRS doing it's magic on a 51Hr print
<img width="800" height="451" alt="24500ad4-b3cc-42ea-a170-f96f023793b4" src="https://github.com/user-attachments/assets/cefb8d6e-5c20-461a-bca7-a185f7e274a8" />
01/26/2025 : Added custom CNC'd Lower Front Brace
<img width="4032" height="3024" alt="IMG_3787" src="https://github.com/user-attachments/assets/86aa6c09-cf50-44e0-bfd5-a5b343365f7a" />
Contemplating on which new tool head I should use. Eventually used EVA3.0
<img width="4032" height="3024" alt="IMG_3684" src="https://github.com/user-attachments/assets/d06f410b-3951-4858-acd1-10b7f8e7570d" />
02/17/2025 : Installed CF Tube X Axis and New EVA3.0 tool head (Ps the belth path for the front mount of this tool head is incorrect. I observed some belt grinding after a while 
<img width="3024" height="4032" alt="IMG_4382" src="https://github.com/user-attachments/assets/7755e6e7-48fa-4833-aaaf-31bb85ee406e" />
Lost a few Y movements but not print volume on EVA3.0 as the part cooling ducts are wider and thicker
12/01/2026 : Added a purge bucket and nozzle wiper. 


12/29/2026 : Working on the Triple Z design with inspiration from Voron Trident using GE5C bearings I've added a moddified WobbleX ring which I call WobbleSandwich to assist with binding. But I also have a non wobble Sandwich design.
 <img width="894" height="703" alt="image" src="https://github.com/user-attachments/assets/be695d0d-a6ae-43b9-98f0-bee7a2468b36" />

 WobbleSandwich a selfContained WobbleX(Remix from WobbleRings) which should not explode when you're doing maintenance. 
 <img width="581" height="611" alt="image" src="https://github.com/user-attachments/assets/1f036828-8288-49cc-9b02-1d546e0cc109" />

Non WobbleSandwich Design
 <img width="815" height="666" alt="image" src="https://github.com/user-attachments/assets/0c006c2c-ddb1-45c9-a0f1-23019315144f" />

 
Current Status : 
 Currently thinking if should do Filament Cutter route and use my ERCF or just do Lineux Toolchanger/Hotend Changer. 
 Running Over 2000hrs with consistent quality the build is running great but the lack of support is kind of a bummer

Things to do:
 Fix belt path for the EVA3.0 Tool head = Done 12/29/2026 
 upload files of eva3 build to printables/thingiverse. = Done 12/29/2026 https://www.thingiverse.com/thing:7461168;https://www.printables.com/model/1986202-blv-mgn-cube-eva3-remix
 Triple Z??
 Trident Conversion?
 VZbot Conversion?
 Enclosure???
 New Board??
 New Bed??
 New Motors??
 New Toolheads??
 Decide between toolchanger/hotend changer
 
Sources: 
https://www.ifixit.com/Device/BLV_MGN_Cube by armysolo in discord
https://www.blvprojects.com/blv-mgn-cube-3d-printer
https://github.com/3dfiyMyLife/Lineux-Toolchanger
https://github.com/3dfiyMyLife/Lineux-Hotswap
 
</pre>
