# RV Tool

Welcome to the **RV Tool** repository!

This project is currently in its **demo version**. The goal of this tool is to provide a seamless interface for [RV](https://www.autodesk.com/products/rv/overview) (a professional image and sequence viewer).

In its final form, this tool will connect to **Kitsu** (CGWire) to access projects and metadata regarding the shots, allowing for integrated and efficient review workflows.

## Features (Demo Version)

- Demo interface for loading and viewing sequences.
- Structural setup for future Kitsu integration.

## Planned Features

- **Kitsu Integration**: Pull project details and shot metadata directly from Kitsu into the RV viewer.
- **Metadata Display**: View context-specific information overlaying or alongside the media.
- **Review Tools**: Add notes and statuses back to Kitsu directly from the tool.

## Screenshots

Here is a preview of the Three Panel Dockable Window interface:

![Demo Interface Screenshot](./images/Screenshot.png)

The first interface that opens when launching the RV tool is the Connect to Kitsu pop-up dialog window:

![Connect to Kitsu Screenshot](./images/Screenshot-RV%20tool.png)

Here is how to access the custom pipeline setup:

![Studio Access Screenshot](./images/Screenshot-StudioAcess.png)

Here is how the panels appear when clicking on the studio tab:

![Panels Screenshot](./images/Screenshot%20-%20Panels.png)

## Getting Started

Follow these steps to install the RV tool package (`.rvpkg` or `.zip`) in RV:

1. **Step 1: Open Preferences**
   There is a dropdown "Preferences" in the RV tab. Click on the Preferences option.
   
   ![01-Preferences](./images/01-Preferences.png)

2. **Step 2: Navigate to Packages**
   After clicking on the Preferences menu, it will open a pop-up window "RV Preferences". There will be a lot of tabs; click on the "Packages" tab which will show all the already installed packages and their details in the panel.
   
   ![02-Packages](./images/02-Packages.png)

3. **Step 3: Add Packages**
   After clicking on the "Packages" tab, look for the "Add Packages..." button at the bottom and click on it.
   
   ![03-Add Packages](./images/03-Add%20Packages.png)

4. **Step 4: Select and Enable Package**
   After clicking on the "Add Packages" button, it will open another pop-up window for selection of `.rvpkg` files. You can add both `.zip` and `.rvpkg` files. After adding them, they will be displayed over the Packages tab. Ensure you enable the added package by checking its box.
   
   ![04- rvpkg selection ](./images/04-%20rvpkg%20selection%20.png)
