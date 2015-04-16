# The Bright Canopy Wiki

This is just a place to keep notes and configuration information. We can start simple and organize as we go.

## Required Windows Platform Configuration

* Install and publish Adobe Quicktime
* Configure bi-directional audio

## Required Firestorm Configuration

* Set Advanced Menu>Debug/DisableMouseWarp == TRUE
* Restart after configuring and delete username.
* Edit:C:\Program Files\Firestorm-Releasex64/gpu_table.txt

Replace

    .*NVIDIA .*GRID.*									0	0	0	1.5

With

    .*NVIDIA .*GRID.*									4	1	0	4.4

## Required Linden Labs Viewer Configuration

 * Set Advanced Menu>Debug/DisableMouseWarp == TRUE
 * append --channel NoUpdate to the [shortcut target string](https://community.secondlife.com/t5/Viewers/how-do-I-disable-automatic-updates/qaq-p/2866144/comment-id/8390#M8390)
 * Is there a way to delete a remembered user without deleting all of the config settings?