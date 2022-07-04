# Welcome to the DCS-AH-64D-Profile wiki!

## Iris 
[Iris Screen Exporter](https://github.com/HeliosVirtualCockpit/Iris-Screen-Exporter/releases/latest) is used in this project in combination with the Viewport features of the Helios Profile Editor in order to work around the problem that DCS can't turn on/off viewport exporting dynamically, and therefore you would have two viewports inhabiting the same place on your screen when using multi-cockpit profiles.

1. Helios Profile Editor is used to place the viewport exporting to where you want them on your monitor (I use a virtual screen so I don't see them).
1. Iris **Server** picks up these viewports, and sends each one down a UDP connection (this can be Localhost if you are running everything on the same computer)
1. Iris **Client** receives the viewports and renders them underneath the running Control Center profile.

Where the Iris **Server** captures the viewports is defined in the Iris configuration xml, and where the Iris **Client** renders the received viewports is also in the Iris configuration xml.

The **Apache Remote Viewports.hpf** is opened in Helios Profile Editor to allow DCS to be configured with the correct information for the Viewport and apply the necessary patches to DCS.  If a Reset Monitors is run, or the viewports in this profile are moved then you **MUST** change the capture positions in the Iris configuration XML (for the server) so that Iris once again captures the correct locations.

To Do List
- []  If you have moved the Viewports in Profile Editor - change the Iris Server xml to the new positions where DCS will now render the viewports to.
- []  Run the Iris Server with the correct configuration XML when you are using DCS
- []  If you have performed a Reset Monitor on the Apache profile - change the Iris Client configuration xml to the new positions of the holes in the profile
  
