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