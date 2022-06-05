
***

## Campsites API  
The [campsites] API allows a logged in user to receive/update campsite data
* A logged in user can view all campsites. 
 * `GET /api/campsites`
* Users who also host campsites (and are logged in) should be able to host a new campsite to be available for stay.
 * `POST /api/campsites`
* A user who owns a campsite can update or delete posts. 
 * `PUT /api/campsites`
 * `DELETE /api/campsites`
***
## Bookings API
* A logged in user should have access to all bookings 
 * `GET /api/bookings`
* A logged in user should be able to create a booking 
 * `POST /api/bookings`
 * `DELETE /api/bookings/:bookingId`
 * `PUT /api/bookings/:bookingId`


## Reviews API 
* A logged in user should be able to view all reviews for a spot. 
 * `GET /api/reviews` 
* A logged in user should be able to create a review on  spot 
 * `POST /api/reviews` 
* A logged in user who owns/created a review should be able to edit, update, or delete a review.
 * `DELETE /api/reviews/:reviewId`
 * `PUT /api/reviews/:reviewId`
