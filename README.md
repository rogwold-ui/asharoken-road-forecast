# Asharoken road forecast

An unofficial estimate of the chance that Asharoken Avenue closes at the seawall over the next few days.

Live site: https://rogwold-ui.github.io/asharoken-road-forecast/

## How it works

The forecast is a single file, `index.html`. Each time it loads it pulls two public forecasts and scores every coming high tide:

- Water levels: National Weather Service forecasts for the Kings Point and Bridgeport tide gauges.
- Wind: the National Weather Service hourly forecast for Bridgeport airport.

The score comes from a logistic regression on two inputs, water height and onshore wind from the northeast. It was fitted to about 10,600 high tides from 2012 to 2026 and the 14 closures documented in those years.

## The closure record

The tracker on the page lists 17 closures since 2010. They were compiled from the village's X account (posts from December 2014 on), trustee meeting minutes, mayor's messages and storm advisories, NOAA storm records and local news. Minutes from before 2012 are not online, so the earliest years are less complete. The tracker is updated by hand.

The map is drawn from U.S. Census Bureau shoreline and road data.

This is not a service of the Village of Asharoken. For actual closures check asharoken.com or call Asharoken Police at 631-261-7400.

## The seawall tracker

`seawall.html` is a plain-language status page for the rebuild of the seawall: money, bids, schedule and traffic, with a link to the public source for every fact. It is linked from the forecast page, directly under the forecast card and again in the notes at the bottom.

It is updated by hand after each monthly Board of Trustees meeting. A comment at the top of the file lists the places to edit. When the project status changes, also change the status label on the link row in `index.html`.
