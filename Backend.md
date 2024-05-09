# Cloud Functions

## getDistance
<img width="1431" alt="image" src="https://github.com/Obarrie/CSC305Project/assets/98501751/30bf5e4a-8b3e-4e95-9b95-de4301e69535">



In the Easy Parking app, Cloud Functions play an important role in calculating distances between the user's current location and available parking spots. These functions are able to use Firebase's infrastructure to execute backend logic in response to HTTP requests.

Firstly, the app's HTTP Cloud Function, called getDistance, is triggered when a user sends a request with their latitude and longitude coordinates as query parameters. Within this function, the calculateDistance function is utilized. This function employs the Haversine formula to accurately compute the distance between the user's location and a predefined set of parking spots. The result is then formatted as a JSON response and sent back to the user, providing them with the distances to nearby parking options. This process is seamlessly integrated into the app's frontend, enabling users to quickly find and assess available parking spaces based on their current position.

Overall, Cloud Functions act as the backbone of the Easy Parking app's backend infrastructure, facilitating real-time distance calculations and enhancing the user experience by delivering pertinent information promptly. This integration of Cloud Functions with Firebase not only streamlines the development process but also ensures efficient and scalable performance, essential for a dynamic and responsive parking application.

# Database schema

> `{`
>  `"$schema": "http://json-schema.org/draft-07/schema#",`
>  `"type": "object",`
>  `"properties": {`
>    `"chapelWayJSON": {`
>      `"type": "string"`
>    `},`
>    `"fineArtsJSON": {`
>      `"type": "string"`
>    `},`
>    `"flaggRdJSON": {`
>      `"type": "string"`
>    `},`
>    `"keaneyJSON": {`
>      `"type": "string"`
>    `},`
>    `"ryanCenterJSON": {`
>      `"type": "string"`
>    `},`
>    `"Metrics": {`
>      `"type": "object",`
>      `"properties": {`
>        `"NPSScore": {`
>          `"type": "number"`
>        `},`
>        `"detractors": {`
>          `"type": "integer"`
>        `},`
>        `"passives": {`
>          `"type": "integer"`
>        `},`
>        `"promoters": {`
>          `"type": "integer"`
>        `},`
>        `"surveyCount": {`
>          `"type": "integer"`
>        `}`
>      `},`
>      `"required": [`
>        `"NPSScore",`
>        `"detractors",`
>        `"passives",`
>        `"promoters",`
>        `"surveyCount"`
>      `]`
>    `},`
>    `"Users": {`
>      `"type": "array",`
>      `"items": {`
>        `"type": "string"`
>      `}`
>    `},`
>    `"capacity": {`
>      `"type": "object",`
>      `"properties": {`
>        `"chapelWayCAP": {`
>          `"type": "integer"`
>        `},`
>        `"fineArtsCAP": {`
>          `"type": "integer"`
>        `},`
>        `"flaggRdCAP": {`
>          `"type": "integer"`
>        `},`
>        `"keaneyCAP": {`
>          `"type": "integer"`
>        `},`
>        `"ryanCenterCAP": {`
>          `"type": "integer"`
>        `}`
>      `},`
>      `"required": [`
>        `"chapelWayCAP",`
>        `"fineArtsCAP",`
>        `"flaggRdCAP",`
>        `"keaneyCAP",`
>        `"ryanCenterCAP"`
>      `]`
>    `},`
>    `"leavingMarkers": {`
>      `"type": "object",`
>      `"properties": {`
>        `"chapelWay": {`
>          `"type": "null"`
>        `}`
>      `},`
>      `"required": [`
>        `"chapelWay"`
>      `]`
>    `}`
>  `},`
>  `"required": [`
>    `"chapelWayJSON",`
>    `"fineArtsJSON",`
>    `"flaggRdJSON",`
>    `"keaneyJSON",`
>    `"ryanCenterJSON",`
>    `"Metrics",`
>    `"Users",`
>    `"capacity",`
>    `"leavingMarkers"`
>  `]`
> `}`

