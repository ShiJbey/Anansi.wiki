# Locations

One of the things that separate Calypso from other Visual Novel engines is the modeling of discrete locations by the underlying simulation. Locations are anywhere that characters can be within the story. Representing locations as individual simulation objects instead of simply background images allows us to simulate systems related to locations and track what characters mights be present
when certain social exchanges occur.

All locations need to have a unique string ID that differentiates them from characters and other locations. Like other simulation objects, location information is also tracked in the `StoryDatabase`. 
