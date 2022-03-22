This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Spots

### "/api/spots"
 - GET "/"
   - Get all the spots from our database from the table spots
 - POST "/"
   - Post a spot into our database to the table spots
 - PUT "/:id"
   - Update a spot into our database to a record on the table spots
 - DELETE "/:id"
   - Delete a record off of our database from the table spots

## Reviews

### "/api/reviews"
 - GET "/"
   - Get all the reviews from our database from the table reviews
 - POST "/spot/:spot_id"
   - Post a review into our database to the table reviews with the given spot_id
 - PUT "/:id"
   - Updates a review from our database to a record on the table reviews
 - DELETE "/:id"
   - Delete a record off of our database from the table reviews
# Stretch Goals

## Bookings

### "/api/bookings"
 - GET "/user/:id" 
   - Get all of the users bookings from our database from the table bookings
 - GET "/host/:id" 
   - Get all of the bookings of a host from our database from the table bookings
 - POST "/spot/:id
   - Create a booking to a spot to our database to the table bookings
 - PUT "/:id"
   - Updates the date of a booking but not the spot from our database to the record on the tables bookings
 - DELETE "/:id"
   - Deletes a record off of our database from the tables reviews only if the first booking date has no been reached

## Favorites

### "/api/favorites"
 - GET "/spots/
   - Get all favorite spots from our database from the table spots
 - POST "/spots/:id
   - Create a favorite from our table to the joint table favorites
 - DELETE /spots/:id 
   - Deletes a record off of our database from the tables favorites
