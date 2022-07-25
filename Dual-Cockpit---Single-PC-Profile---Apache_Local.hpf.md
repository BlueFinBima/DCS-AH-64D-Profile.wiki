# Tips for setting up this profile

### This profile is flagged for Experts Only for good reason

Typical Helios profiles which run on the same PC as DCS have the target for DCS viewports as the Helios Monitor which requires the Helios monitor to be part of the DCS realm.  Dual cockpit profiles usually have viewports overlapping which cannot be handled by DCS, so DCS will be asked to render the viewports onto a piece of screen which ideally should be unseen.  Iris-Server then captures these viewports from DCS, and Iris-Client puts the captured images underneath the Helios profile.

The target monitor for the DCS viewports must be contiguous with the monitors being used for DCS World, but for dual cockpits, the monitor used for the Helios Profile must not be flagged for DCS because the Iris-Client windows will be forced beneath DCS World's black screen and will not appear.
      