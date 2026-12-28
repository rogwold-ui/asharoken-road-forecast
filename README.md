# Asharoken road forecast

An unofficial estimate of the chance that Asharoken Avenue closes at the seawall over the next few days.

The page is a single file, `index.html`. Each time it loads it pulls two public forecasts and scores every coming high tide:

- Water levels: National Weather Service forecasts for the Kings Point and Bridgeport tide gauges.
- Wind: the National Weather Service hourly forecast for Bridgeport airport.

The score comes from a logistic regression fitted to high tides from 2012 to 2026 and 14 documented closures found in village records and the village X account. The map is drawn from U.S. Census Bureau shoreline and road data.

This is not a service of the Village of Asharoken. For actual closures check asharoken.com or call Asharoken Police at 631-261-7400.
