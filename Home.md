# The Bright Canopy Wiki

This is just a place to keep notes and configuration information. We can start simple and organize as we go.

## Required Windows Platform Configuration

* Install and publish Adobe Quicktime
* Configure bi-directional audio

## Required Firestorm Configuration

* Add flag to the shortcut target:

     --set DisableMouseWarp True 

* Edit C:\Program Files\Firestorm-Releasex64/gpu_table.txt

Replace

    .*NVIDIA .*GRID.*									0	0	0	1.5

With

    .*NVIDIA .*GRID.*									4	1	0	4.4

## Required Linden Labs Viewer Configuration

 * append to the shortcut target

    --channel NoUpdate --set DisableMouseWarp True

