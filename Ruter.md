The Ruter components aim, is to show live data from Forskningsparken metro station.
It was pretty obnoxious to get Entur's api to work, as there is no documentation.

However after reading through some of their examples I found the correct graphql query to see realtime for a certain stop.

```javascript
async getRealTimeData () {
      try {
        const res = await axios.post(
          'https://api.entur.io/journey-planner/v2/graphql', {
          query: `{ 
              stopPlace(id:"NSR:StopPlace:59600"){ 
                id 
                name
                estimatedCalls(timeRange: 72100, numberOfDepartures: 10){
                  realtime
                  aimedArrivalTime
                  aimedDepartureTime
                  expectedArrivalTime
                  expectedDepartureTime
                  actualArrivalTime
                  actualDepartureTime
                  date
                  forBoarding
                  forAlighting
                  serviceJourney {
                    journeyPattern {
                      line {
                        id
                        name
                        transportMode
                      }
                    }
                  }
                }
                
                } 
            }`
        })
        console.log(res)
      } catch (e) {
        console.log('err', e)
      }
}
```

This will get 10 of the next depatures from Forskingsparken (both tram and metro) and print the response data.
59600 is the id of Forskingsparken.

Note: If you want to use this for yourself, you have to import [Axios](https://www.npmjs.com/package/axios) somewhere.
```javascript
import axios from 'axios';
```
