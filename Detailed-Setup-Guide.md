## Tool & Equipments
1. **Microsoft HoloLens 2**: Install Fologram plugin to Microsoft HoloLens 2 device & link Fologram account to the device.
2. **Fologram Plugin**: Install the Fologram plugin for Grasshopper. This is essential for enabling communication between HoloLens 2 and Grasshopper.
   - [Download and install Fologram](https://fologram.com/)
3. **Research Mode**: Research Mode must be enabled on the HoloLens 2 to access the infrared (IR) camera, which is critical for scanning.
   - Follow the instructions here to enable Research Mode: [Fologram Research Mode Guide](https://docs.fologram.com/e0299e1613584158b8c9a5ec6d1bfad5#Enabling_Research_Mode)

## Required Grasshopper Plugin(s)

This project uses the following plugin(s) to establish physical-cyber environment using Grasshopper.

### 1. Fologram
- **Description:** A plugin designed to facilitate real-time, intuitive communication and collaboration between humans and robots through augmented reality (AR) environment.
- **Download:** [Fologram](https://fologram.com/download)

## Grasshopper-to-AR-HMDs Workflow

### 1. Open Grasshopper Script
1. Open Rhino and start Grasshopper.
2. Load `GH_LidarScanningWithFologram.gh`.

### 2. Connect AR-HMD to AR session
- Lauch Fologram application within the AR-HMDs.
- Connect AR-HMD to Rhino via the QR code generated from Rhino environment