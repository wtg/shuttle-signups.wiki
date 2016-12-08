## API and Development Information
This project has a number of API endpoints, as well as a websocket endpoint. This page will describe in detail these endpoints, and how to interface with them.

### Current User
* This endpoint responds to GET requests, and if logged in, will return information about the user.

**Response Data:**
```
{
  "username": rcsID,
  "first_name": First or preferred name,
  "isAdmin": boolean
}
```

**Example Response:**
```
{
  "username": "caicej",
  "first_name": "Jonathan",
  "isAdmin": true
}
```
## Add Shuttle
* This endpoint responds to POST requests, allowing administrators to add shuttles to the database.

**Request Data:**
```
{
    "destination": {
      "name": String of destination name,
      "latitude": String of destination latitude,
      "longitude": String of destination longitude
    },
    "origin": { 
      "name": String of origin name,
      "latitude": String of origin latitude,
      "longitude": String of origin longitude
    },
    "isActive": boolean,
    "departureDate": date-time object of time for departure,
    "maxCapacity": integer of maximum shuttle capacity,
    "guestsAllowed": integer of number of guests allow,
    "notes": String of extra information
}
```
**Example Request:**
```
{
    "destination": {
      "name": "Crossgates Mall",
      "latitude": "42.6900666",
      "longitude": "-73.85185480000001"
    },
    "origin": { 
      "name": "Rensselaer Union",
      "latitude": "42.7299244",
      "longitude": "-73.6765638"
    },
    "isActive": true,
    "departureDate": "Thu Dec 08 2016 12:48:30 GMT-0500",
    "maxCapacity": 20,
    "guestsAllowed": 2,
    "notes": "This is a test."
}
```

## Get Shuttles
* This endpoint responds to GET requests with the current list of all shuttles in the database.
* It responds slightly differently for users and administrators.

**Example Response for Administrator:**
```
{
  "data": [
    {
      "_id": "58499d9670353e0695d13c94",
      "isActive": true,
      "maxCapacity": 20,
      "vacancies": 20,
      "guestsAllowed": 2,
      "notes": "This is a test.",
      "waitlist": [],
      "riders": [],
      "destination": [
        {
          "longitude": "-73.85185480000001",
          "latitude": "42.6900666",
          "name": "Crossgates Mall"
        }
      ],
      "origin": [
        {
          "longitude": "-73.6765638",
          "latitude": "42.7299244",
          "name": "Rensselaer Union"
        }
      ],
      "__v": 0
    },
    {
      "_id": "58499da570353e0695d13c95",
      "isActive": true,
      "maxCapacity": 20,
      "vacancies": 20,
      "guestsAllowed": 2,
      "waitlist": [],
      "riders": [],
      "destination": [
        {
          "longitude": "-73.85185480000001",
          "latitude": "42.6900666",
          "name": "Crossgates Mall"
        }
      ],
      "origin": [
        {
          "longitude": "-73.6765638",
          "latitude": "42.7299244",
          "name": "Rensselaer Union"
        }
      ],
      "__v": 0
    },
    {
      "_id": "58499daf70353e0695d13c96",
      "waitlist": [],
      "riders": [],
      "destination": [],
      "origin": [],
      "__v": 0
    }
  ]
}
```

**Example Response for User:**
```
{
  "data": [
    {
      "_id": "58499d9670353e0695d13c94",
      "isActive": true,
      "maxCapacity": 20,
      "vacancies": 20,
      "guestsAllowed": 2,
      "notes": "This is a test.",
      "destination": [
        {
          "longitude": "-73.85185480000001",
          "latitude": "42.6900666",
          "name": "Crossgates Mall"
        }
      ],
      "origin": [
        {
          "longitude": "-73.6765638",
          "latitude": "42.7299244",
          "name": "Rensselaer Union"
        }
      ],
      "__v": 0
    },
    {
      "_id": "58499da570353e0695d13c95",
      "isActive": true,
      "maxCapacity": 20,
      "vacancies": 20,
      "guestsAllowed": 2,
      "destination": [
        {
          "longitude": "-73.85185480000001",
          "latitude": "42.6900666",
          "name": "Crossgates Mall"
        }
      ],
      "origin": [
        {
          "longitude": "-73.6765638",
          "latitude": "42.7299244",
          "name": "Rensselaer Union"
        }
      ],
      "__v": 0
    },
  ]
}
```

**Notice how the user response lacks the riders and waitlist arrays.**
