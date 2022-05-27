## Login
 * A user is directed to the login page upon directing to our website 
   * `GET /login`
## Signup 
 * A user is directed to the login page, and has the option to sign up if the user does not have an account. 
   * `GET /signup`
## Spots 
 * Upon a user logging in or signing up, they are directed to the home page, which displays all of the currently available spots for stay.
   * `GET /spots`
 * A user should be able to view a selected spot. 
   * `GET /spots/:spotId`
 * A user who would like to host a campsite can do so by posting a new campsite. 
   * `POST /spots/new`
 * A user who has posted a spot available for stay can delete that spot. 
   * `DELETE /spots/:spotId`

## Bookings
 * If a user decides to book a stay, they should be able to navigate to the form which allows them to submit a booking
   * `GET /spots/:spotId/bookings`
* A user should be able to view their current bookings. 
   * `GET /profile/:id/bookings`
* A user can delete their booking within a time frame.
   * `DELETE /bookings/:bookingId`
## Reviews 
 * A user can submit a review on a spot they have stayed at. 
   * `POST /spots/:spotId/reviews`
 * A user can edit a review. 
   * `PUT /spots/:spotId/reviews/:reviewId`
 * A user can delete a review 
   * `DELETE /spots/:spotId/reviews/:reviewId` 
