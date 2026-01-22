# Fusion 360 Printable Thread Generator

This is a standalone HTML tool that generates custom thread definition files (XML) for Fusion 360. This tool was designed to create arbitrary profiles for use with FDM 3D printing, which often requre chunkier threads, and more clearance. Both are customizable.

## How to use the generator

1. Open `ThreadGen.html` in any modern web browser.
2. Enter the **Nominal Diameter** (this must match the cylinder size you model in Fusion).
3. Enter the **Pitch** (larger pitch = deeper, chunkier threads).
4. Click **Refresh Preview**.
5. Click **Download XML File**. Or copy the XML manually.

## How to install profiles

It's a moving target. Look up where the profiles are stored on your computer and install the downloaded XML file into your Fusion 360 directory according to Autodesk's official instructions.

## Usage in Fusion 360

1. Model a cylinder or hole with the exact diameter you entered in the generator.
2. Go to **Create > Thread**.
3. Select the face of the cylinder.
4. Check the **Modeled** box.
5. In the Thread Type dropdown, select your custom family (e.g., "Custom 30x5 Printed").

**Note:** If you cannot find the thread family in the list, verify that your cylinder diameter matches the XML "Size" value exactly. Fusion filters the list based on the selected geometry.
