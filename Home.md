# The Bright Canopy Wiki

This is just a place to keep notes and configuration information. We can start simple and organize as we go.

## Required Windows Platform Configuration

* Install and publish Adobe Quicktime
* Configure bi-directional audio

## Required Firestorm Configuration

* Add flag to the shortcut target:

     --set DisableMouseWarp True 

* Edit gpu_table*.txt in both the program files and user settings

Replace the settings for NVIDIA GRID

    .*NVIDIA .*GRID.*									0	0	0	1.5

With

    .*NVIDIA .*GRID.*									4	1	0	4.4

 * Onboard the application shortcut (properties/Mainframe2 Onboard)

## Required Linden Labs Viewer Configuration

 * append to the shortcut target

    --channel NoUpdate --set DisableMouseWarp True

 * Onboard the application shortcut (properties/Mainframe2 Onboard)

You may also need to delete the old app icons from the sandbox, still deciding.