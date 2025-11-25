# API

## Flights

In order to ahieve the flightdata on the globe, I am going to use an API. The API I use is to determine the [long, lat] location of planes. Svelte with d3 cannot calculate with these location types. To fix this, I have converted the [long, lat] location type to [x, y]. 

The flightdata will also be used to determine the locaton in between an interval. With this the animation from one interval to the other will be smooth and the user experience will not be disturbed. The data that is use to determine the animation, are the heading and the flight speed. With the heading the plane will face the right direction. With the speed, the plane can move forward with the right approximate distance. 

<details>

<summary>How to calculate the distance</summary>

Distance can be calculated by using a mathematical formula called 's=v*t'.

* s = afstand in meters

* v = snelheid in m/s

* t = tijd in seconden

</details>


* [OpenSkynetwork](https://auth.opensky-network.org/auth/realms/opensky-network/protocol/openid-connect/token)

In order to see the arrival and departure for each aircraft I needed to get another endpoint from Opensky. The endpoint was then made into a fetch function for the data. The then was parsed to the frontend to show the destinations. 

* [Arrival & Departure](https://opensky-network.org/api/flights/aircraft?icao24=${icao24}&begin=${begin}&end=${end})




