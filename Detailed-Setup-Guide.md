## Tool & Equipment
1. **Microsoft HoloLens 2**: Install [Fologram plugin](https://docs.fologram.com/d88d3f705c2e44f3994fe28483553f8b#Fologram_for_Hololens) to Microsoft HoloLens 2 device & link Fologram account to the device.
2. **Fologram Plugin**: Install the Fologram plugin for Grasshopper. This is essential for enabling communication between HoloLens 2 and Grasshopper.
   - [Download and install Fologram](https://fologram.com/)
3. **Research Mode**: Research Mode must be enabled on the HoloLens 2 to access the infrared (IR) camera, which is critical for scanning.
   - Follow the instructions here to enable Research Mode: [Fologram Research Mode Guide](https://docs.fologram.com/e0299e1613584158b8c9a5ec6d1bfad5#Enabling_Research_Mode)

## Grasshopper-to-AR-HMDs Workflow

### Step 1. Open Grasshopper Script
1. Open Rhino and start Grasshopper.
2. Load `GH_LidarScanningWithFologram.gh`.

### Step 2. Connect AR-HMD to AR session
1. Launch Fologram application within the AR-HMDs.
2. Connect AR-HMD to Rhino via the QR code generated from Rhino environment.