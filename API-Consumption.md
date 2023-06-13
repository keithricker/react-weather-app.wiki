### The app uses two separate APIs: 

1. **National Weather Service**
https://api.weather.gov/points

2. **US Census Bureau** (for Geolocation based on address)
https://geocoding.geo.census.gov/geocoder

Because the Census Bureau Geolocator doesn't explicitly set an allowall Cors policy in their response header, most browsers will block any api calls to that server, so the choices were to either route the api calls through a proxy, or spin up a node server to intercept the requests. It's on my Heroku server (you're welcome).

https://node-apis.herokuapp.com/geocoding-api

By default, when the app opens, it attempts to retrieve conditions based on the user's location automatically. It does so by using window's [geolocation via navigator](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/getCurrentPosition). If it successfully retrieves the user's coordinates, it sends those along to the National Weather Service API to retrieve weather data. 

All of the API-related code resides in **_/src/weather-api/weather-api.tsx_**. This is the function used for automatic fetching of weather data based on auto-detection of user's coordinates. 

    export function getWeatherAutomatic() {
      return new Promise(resolver => {
        navigator.geolocation.getCurrentPosition(async (position) => {      
          let theForecast
          if (position && position.coords) {
      
            let lat = position.coords.latitude
            let lon = position.coords.longitude
            theForecast = await getWeatherData(lat,lon)
      
          }
          else {
            let address = '4600 Silver Hill Rd, Washington, DC 20233'
            theForecast = await getWeatherDataFromAddress(address)
          }
          resolver(theForecast)
        })
      })
    }

Getting weather data from the National weather service is a two-step process. 1. You call the url (above), with coordinates as the last portion: `https://api.weather.gov/points/[latitude],[longitude]`. This returns an object containing the "real" endpoint, which resides on the returned object's **properties.forecast.** 

Making another call to this endpoint should return this:

    {
      properties: {
        periods: [this is where the data lies]
      }
    }

From there the weather periods are formatted in to an object that presents the data in an easy-to-grasp way: As an object with keys for each day of the week, each with a day and evening property containing up-to-the-hour results for that period. The best way to represent the output is to show it in the debugger. The goal was to make the data easy to view and digest, and this is very logically laid-out: 

_**Day of week / Time of Day**_

<br />

<img src="https://i.ibb.co/nMyWs0D/weatherdata1.png" width="70%" />

With the data parsed in to days of the week, then time of day, the last step in the process is to add some additional methods to make it even more useful before passing it along to be consumed by the rest of the application. The following methods are added:

**getExtended:** A function that accepts _the the number of days_ as an argument, and returns an extended forecast for those days.

**getHourly**: Returns weather conditions in hourly periods.

The object that is ultimately returned from this process (the function is named "**getWeatherData**"):

    {
      forecast: {
        monday: {
            day: { 
              temperature, 
              shortForecast, 
              detailedForecast, 
              isDaytime, 
              probabilityOfPreciptitation,
              relativeHumidity,
              windDirection,
              windSpeed,
            }
            evening: [weather conditions for that evening],
        }
        // And so on for each of the other days ...
        tuesday: {},
        wednesday: {}
        thursday: {}
        friday: {}
        saturday: {}
      },
      getCurrentConditions,
      getHourly,
      getCounty,
    }




