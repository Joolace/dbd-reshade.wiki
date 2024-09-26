# Preset Manager

## Overview
The Preset Manager simplifies the selection and management of Reshade presets for Dead by Daylight. It allows users to switch between different presets without manually editing configuration files.

## How it works:
- The script checks for updates by connecting to the latest release information stored on the GitHub repository.
- It uses a Windows Form to present a user-friendly interface for preset selection.
- Once a preset is selected, the relevant `.ini` configuration file is applied to Reshade.

## Steps to Use:
1. **Open the Preset Manager:** Run the preset manager to see the available presets.
2. **Select a Preset:** Choose from a list of available visual effects presets.
3. **Apply:** Once selected, the preset is automatically applied, and Reshade uses the new configuration in-game.
   
## Customization:
- You can add your own presets by placing `.ini` files in the designated folder.
- The preset manager supports multiple configurations and allows easy switching between them.