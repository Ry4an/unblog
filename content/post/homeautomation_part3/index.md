+++
date = '2026-09-07T10:25:06-05:00'
title = 'Home Automation Part 3'
tags = [ "home", "ideas-built", "software" ]
cover = 'catdoor.jpg'
+++

My Home Assistant automations keep growing, more so in number than in complexity.
In the last 8 months I've added some new sensors and done some silly stuff with
them:

 - a vibration sensor [counts how many times the cats come and go](https://github.com/Ry4an/homeassistant-config/blob/4e2e7ed83e6b8d2bef41dee2419ad913f329b5f1/automations.yaml#L885) and then [announces it](https://github.com/Ry4an/homeassistant-config/blob/4e2e7ed83e6b8d2bef41dee2419ad913f329b5f1/automations.yaml#L965)
 - a contact sensor [announces when the mail has arrived](https://github.com/Ry4an/homeassistant-config/blob/4e2e7ed83e6b8d2bef41dee2419ad913f329b5f1/automations.yaml#L921)
 - and [I get notified if some cabinets are opened](https://github.com/Ry4an/homeassistant-config/blob/4e2e7ed83e6b8d2bef41dee2419ad913f329b5f1/automations.yaml#L903)

We're not a family that shares phone locations with one another, but I was able
to set up a text variable that updates my location when my phone connects to
wifi at a few common places I might be: home, work, driving, etc.  The [location
change
automation](https://github.com/Ry4an/homeassistant-config/blob/4e2e7ed83e6b8d2bef41dee2419ad913f329b5f1/automations.yaml#L996)
triggers on wifi network change and maps a few known SSIDs to their associated
locations.  This gets displayed on our family dashboard thing.

[{{<figure alt="cat door with vibration sensor" src="catdoor.jpg" width="672" height="378">}}](catdoor.jpg)
(caption: a cat door with a vibration sensor)

Previously:
 - [Home Automations Part 1](/unblog/post/homeautomation_part1/)
 - [Home Automations Part 2](/unblog/post/homeautomation_part2/)

