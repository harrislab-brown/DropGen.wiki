If you want to order the PCB as is, you need to order separately:

- [ ]  [1 Ender3 Makerbot Design](https://reprap.org/wiki/Mechanical_Endstop)][End-Stop Component](https://www.amazon.com/DEVMO-Printer-Mechanical-Endstops-Compatible/dp/B0899VDQRX/ref=sr_1_3_sspa?crid=30W1QA8JWS14M&dib=eyJ2IjoiMSJ9.gmjNsOfHoj7Q8HvNEm2RrKZZyOL18_0IgXl1HvEoYYfrJUtElUP4AIBReFFHNJETRkf7qe9EL_UujMbVITJkAQMbgrYnEUn4qv1-Kz7Jy5_Hoouz0CXj3GQYw2Y0jyoOz_GqunodaTqBSW9F-vhzuVIOHqVAywto3vMGrfgWcTKLKcEwLU7chBKoq9OpsKH_7in9ymGZh3_f_gIsd4WAYbnQyv8c3yQ4e-NbUiR2Y9KNJ8wZToCyxO_WeWyiDoAejmLJg_pn8CfBt3_a3UKAX42gZKO-7qW92Gg4NXb5F9s.coGXYEczt1Z12mcogxbDCfUibpaEpMXzLvHMEafKSXE&dib_tag=se&keywords=3D+printer+endstop&qid=1722286040&s=industrial&sprefix=3d+printer+endstop%2Cindustrial%2C61&sr=1-3-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1) - [like here](https://reprap.org/wiki/Mechanical_Endstop)
- [ ]  [1 SEEEDSTUDIO XIAO ESP32S3](https://www.digikey.com/en/products/detail/seeed-technology-co-ltd/113991114/19285530)
- [ ]  [1 TMC2209 STEPPER DRIVER BOARD](https://www.digikey.com/en/products/detail/analog-devices-inc-maxim-integrated/TMC2209SILENTSTEPSTICK/10232488)
- [ ]  [1 IC MTRDRV BIPLR 4.5-36V 16PWRDIP (L293D)](https://www.digikey.com/en/products/detail/stmicroelectronics/L293D/634700)

## How to:
1. Go to https://jlcpcb.com/.
2. Click on “Instant Quote”.

![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_78.jpg)
    
3. Click on “Add Gerber FIle”.
    
![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_79.jpg)
    
4. Go to “Downloads” (or wherever you moved the files you have downloaded from GitHub) → “DropGenPCB” → “jlcpcb” → “production_files” → select the file that says “GERBER…..zip” and click “open”.
    
![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_80.jpg)
    
5. Once the Gerber is uploaded, choose the quantity and color of your PCB (the other setting can remain the same).
    
![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_81.jpg)
    
6. Scroll Down a bit and turn on “PCB Assembly”. Then Scroll down to the bottom of the page and click “Next”. You will be able to have a look at the Layout of your PCB and click “NEXT”.
    
![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_82.jpg)
    
![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_83.jpg)
    
7. You will now come to this page, where you want to upload the BOM and CPL files. To do so, click on either “Upload [] File”, go to “DropGenPCB” → “jlcpcb” → “production_files” → and select the file that either says ”BOM….csv” or ”CPL….csv”, depending on what you are uploading and click “open”. Once both are uploaded, click “Process BOM & CPL”
    
![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_84.jpg)
    
8. Once you are on the “Bill of Materials” page, you want to scroll down, until you see the Footprint that says “L293D” and deselect the blue checkbox next to it. We do not want to assemble the PCB with the H-Bridge, Stepper Driver, and Microcontroller, as those are the most sensitive parts, so we may want to be able to exchange them later on (only insert them through sockets)”. So, without those three parts selected, click “NEXT” on the bottom of the page. 
    
![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_85.jpg)
    
9. A Notification will pop up, saying that you have unselected parts. Click “Do not place”.
    
![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_86.jpg)
    
10. Now, on the “Components Placement” page, make sure, all components are placed correctly and match the footprints. Often the barrel jack is rotated the wrong way. If so, or any other part is not placed correctly, click on that part, and rotate or move it to the desired location. Then, click “NEXT”. 
    
![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_87.jpg)
    
11. Lastly, select a product description, add it to the cart, and order!
12. Once your PCB has arrived, solder the sockets by hand and place the remaining components in the sockets. You can open the file "DropGenPCB.kicad_sch" in "DropGenPCB" and use it as a guideline for how the components should be placed (e.g. to check the alignment).
13. PLACE CABLES & CONNECT