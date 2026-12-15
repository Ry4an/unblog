+++
date = '2026-12-15T12:13:54-05:00'
title = 'Home Automation Part 4'
tags = [ "home", "ideas-built", "software" ]
cover = 'humidity.png'
+++

My silliest bit of home automation is the counter for the swinging cat door on
our catio.  I thought it was working fine, but my son pointed out it moved when
the fast opening or closing of our exterior doors caused a change in air
pressure and that it might be enough to trigger the vibration sensor on the
door.  I added a rule to announce "cat door" through the nearest home speaker
whenever it was triggered, and he was right.  I tried making the door harder to
swing by adding some tire weights to the flap, but it wasn't enough and the cats
looked a little annoyed by the increased lift.  I finally fixed it by [adding
a rule](https://github.com/Ry4an/homeassistant-config/commit/72c63e7a4d602e2e8130bab3153cae96e57c8b67)
that prevents the counter from incrementing if one of the exterior doors has
opened or shut within the last second.  That's been enough to eliminate the
false positives.

About once a month the device that automatically shuts the garage door after
it's been open for four minutes stops working until it's unplugged and plugged
back in.  For the last year I've had it send me a text if it's been open for
more than 10 minutes so I know to go reset it.  That's annoying and I should
replace it, but it was easier to put it on a switched outlet.  I [wrote a quick
action
sequence](https://github.com/Ry4an/homeassistant-config/commit/c502f757f3ed098b3b981bebd2dece9dce875891)
that unplugs it, waits 5 seconds, re-plugs it in, waits another 5 seconds, and
then tries to close the garage door.  It only alerts me to a problem (perhaps
something in the way?) if the attempt to close the garage door after the reset
fails.

I added a smart switch control behind the regular (non-timer) switch for one of
our bathroom fans and now have the fan automatically [turn on if the humidity in
that room
climbs](https://github.com/Ry4an/homeassistant-config/commit/e0bcf0df152bbe426236ae08ce5ef8c159163ba7#diff-438c5c6c1d1096474c5df4d59ddcb12d5cccf934daa5ee7583351457f7385b44R1238)
more than five percent in one minute -- a pretty good indicator a shower has
started.  It automatically turns off after 30 minutes.  Using the rate of change
and a fixed duration seemed less fiddly than trying to pick high/low humidity
values that are valid year round.  A shower with a too short fan run is shown
in the graphs below.

Other than that it's just been occupancy sensors to turn off some lights we
sometimes forget, a Zigbee smoke detector in the garage, and a timer for the
Christmas tree lights.

[{{<figure alt="chart showing humidity, first derivative, and fan status" src="humidity.png" width="525" height="523">}}](humidity.png)
(caption: chart showing humidity, first derivative, and fan status. Click to
enlarge.)

Previously:
 - [Home Automations Part 1](/unblog/post/homeautomation_part1/)
 - [Home Automations Part 2](/unblog/post/homeautomation_part2/)
 - [Home Automations Part 3](/unblog/post/homeautomation_part3/)
