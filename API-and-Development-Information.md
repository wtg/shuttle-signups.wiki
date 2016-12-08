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

## Add Shuttle
* This endpoint responds to POST requests, allowing administrators to add shuttles to the database.