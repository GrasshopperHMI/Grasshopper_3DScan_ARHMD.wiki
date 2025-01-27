## Getting Started
1. **Prepare Your Setup**
   - Open the [Grasshopper definition](https://github.com/LoyWeiWin/Grasshopper_3DScanning/blob/main/GrasshopperFiles/GH_LidarScanningWithFologram.gh) file provided in this repository.
   - Power on your Microsoft HoloLens 2 and ensure it is properly set up. Ensure **Research Mode** is activated.  
      <img src="https://github.com/LoyWeiWin/Grasshopper_3DScanning/blob/main/Assets/Img/IMG_Hololens_DeveloperMode.jpg?raw=true" alt="Scanning XRStart" width="500">
   - Launch the **Fologram** application on your HoloLens.

2. **Establish Connection**
   - In the Rhino command bar, type `Fologram` to activate the Fologram panel.
   - Click the **Connect** button in the panel. A QR code will appear in Grasshopper.  
   - Scan the QR code with your HoloLens to establish a connection between the HoloLens and Grasshopper.  

      <img src="https://github.com/LoyWeiWin/Grasshopper_3DScanning/blob/main/Assets/Video/Vid_RegisterCyberPhysicalRealm.gif?raw=true" alt="Scanning QR" width="500">


## Using the Workflow
1. **Access the Fologram Menu**
   - Raise your palm facing toward you to pull up the Fologram menu on your HoloLens.  
      <img src="https://github.com/LoyWeiWin/Grasshopper_3DScanning/blob/main/Assets/Img/IMG_FologramMenuButton.png?raw=true" alt="ActivateMenu" width="500">
   - Select the **purple button** to access scanning options.

2. **Begin Scanning**
   - Press the `00_ClickToScan` button in the Grasshopper definition to start scanning.  
      <img src="https://github.com/LoyWeiWin/Grasshopper_3DScanning/blob/main/Assets/Img/IMG_FologramInterface.png?raw=true" alt="Scanning Button" width="500">

   - As you scan, a bounding box will appear around each captured object in the augmented reality (AR) environment.  
      <img src="https://github.com/LoyWeiWin/Grasshopper_3DScanning/blob/main/Assets/Img/IMG_FologramAfterRecording.png?raw=true" alt="ScanningWithBox" width="500">

3. **Visualize Scanned Regions** *(Optional)*  
   - Activate `01_VisualiseScannedRegion` in Grasshopper to view previously scanned regions.  

      <img src="https://github.com/LoyWeiWin/Grasshopper_3DScanning/blob/main/Assets/Img/IMG_ActivateScanningVisibility.png?raw=true" alt="Scanning XRStart" width="500">

   - **Note**: This feature requires significant computational power. If you experience glitches or reduced performance on HoloLens, deactivate this function to improve stability.

4. **Reset Scanned Data**  
   - If you want to discard previously scanned data, press the `02_Reset` button in the Grasshopper definition.
      <img src="https://github.com/LoyWeiWin/Grasshopper_3DScanning/blob/main/Assets/Video/Vid_ResetInputData.gif?raw=true" alt="Scanning ResetInput" width="500">

## Saving Scanned Data
1. **Internalize Point Cloud Data**
   - Once scanning is complete, internalize the point cloud data in Grasshopper to save it.  
         <img src="https://github.com/LoyWeiWin/Grasshopper_3DScanning/blob/main/Assets/Video/Vid_InternalisedData.gif?raw=true" alt="Scanning InternalisedInput" width="500">

## Tips for Optimal Performance
- If you encounter glitches or performance issues while scanning, consider deactivating bounding box visibility. This can significantly improve the AR experience.  
- Ensure the HoloLens is fully charged and operating in a well-lit environment for best results.
