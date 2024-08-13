## Downloading the Files

1. To Download the GitHub Files, click “Code” → “Download ZIP”.
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_01.jpg)
    
2. Then go to Downloads to expand the zip file. Double-click on the "Filament_DropGen-main" folder or right-click on it and click on "Expand Zip" (and possibly move the folder to a more convenient location to save and access it).
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_02.jpg)
    
3. Move the dropgen_assembly.f3z file and the DropGenPCB folder outside the main Filament_DropGen folder, as you will use them separately from the code for the board.
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_03.jpg)
  

## Printing the 3D files

1. Download Autodesk Fusion 360 here: https://www.autodesk.com/products/fusion-360/trial-intake (free for educational use) from the Autodesk website https://www.autodesk.com/.
2. Open Fusion and Set up an Account.
3. To open the recently downloaded files, click the blue button “New Project” in the top right of the left sidebar.
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_04.jpg)
    
4. and give the new project a name.

<div id="footer">
<a href="url"><img src="https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/white.jpg" height="450" width="200" ></a>
<a href="url"><img src="https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_05.jpg" height="450" width="360" ></a>
<a href="url"><img src="https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/white.jpg" height="450" width="20" ></a>
<a href="url"><img src="https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/white.jpg" height="450" width="400" ></a>
<div>
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_05.jpg)
    
5. To upload the file you just downloaded from GitHub, double-click on the project to open it and click "Upload" in the top right corner of the left sidebar.
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_06.jpg)
    
6. Then click on "Select files", go to your download folder (or wherever you may have moved the file to), and select the recently downloaded dropgen_assembly.f3z file. Click on "Open" or drag the file from the download folder into the window and then click on "Upload".
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_07.jpg)
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_08.jpg)
    
7. Four individual files will now open in the left sidebar. The dropgen assembly file contains an overview of what the finished droplet generator should look like, as well as the CAD models for the holder and carrier, which must be exported from here. The dropgen nozzle file contains the nozzle (which should be exported from here) and the dropgen reservoir file contains the reservoir (which should be exported from here)
8. To export for 3D printing, double-click on one of the individual files in the left sidebar. In the window in which the file opens, you will see a component toggle symbolized by a single cube on the left and the component's name next to it. If you hover the cursor over it or click on it, a white circle will appear next to it. Click on the white circle to activate the corresponding component. 
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_09.jpg)
    
9. Once you activated a component, right-click it and click “Save as Mesh”.
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_10.jpg)
    
10. Make sure the “Selection” says “STL” and then click “Ok”.
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_11.jpg)
    
11. Save the mesh to the desired location on your computer from which you want to access it with the 3D printing software.
    
    ![](https://github.com/harrislab-brown/Filament_DropGen/blob/main/Images_Wiki/DGD_12.jpg)
    
12. Repeat this with all components that need to be printed. There should be 3 in the nozzle (head_main_body; piezo_clamp; and fixed mount in kinematic mounting component (NO ball bearings and pins), 2 in the reservoir (reservoir and reservoir lid) and 2 in the assembly (dropgen_head_bracket and actuator_support).
13. **Open it in your 3D print software and arrange to have the flat sides on the print bed, so the sides that should face down are [] and the supports are []**