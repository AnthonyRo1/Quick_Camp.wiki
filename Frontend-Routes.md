## Login
 * A user is directed to the login page upon directing to our website 
   * `GET /login`

## Signup 
 * A user is directed to the login page, and has the option to sign up if the user does not have an account. 
   * `GET /signup`

## User Profile 
 * `/profile/:id` 
   * Displays information about the user's profile with options to paths such as `profile/bookings` (seen below in Bookings).
   
## Spots
 * `GET /spots`
   * Displays all of the campsites when a user logs in 
   * Since a user can also be an owner of a campsite posting, below are additional fetch requests made at this path for actions such as deleting, updating, and posting campsites. 
 * `GET /spots/:id`
   * A user can select a campsite, which directs them to that campsite's page.
   * Clicking on this link makes a fetch request to: `GET api/spots/:spotId`
   * Deleting campsite would make a fetch request to: `DELETE api/spots/:spotId`
   * Updating campsite would make a fetch request to: `PUT api/spots/:spotId`
 * `GET `/spots/new` 
   * A user can make a new campsite posting for others to stay at. When navigating to this path the user is prompted to submit a form.
   * Submitting this form makes a fetch request to `POST /api/spots`

***

## Bookings
* `GET /spots/bookings` 
 * Directs the user to the bookings page which a user can then submit a booking.
 * When the user submits a booking, a fetch request is made to `POST /api/bookings`
* `GET /profile/bookings`
 * Directs the user to view their currently active bookings.
 * This action makes a fetch request to `/api/bookings`
* `GET /profile/bookings/:bookingId`
  * A user can view a selected booking within their profile page, giving them access to actions such as editing, deleting, and updating bookings.
  * This action makes a fetch request to `GET /api/bookings/:bookingId`
  * A user can delete a current booking at this path which makes a fetch request to `DELETE /api/bookings/:bookingId`
  * A user can update booking information which makes a fetch request to `PUT /api/bookings/:bookingId`


***

## Reviews 
 * `GET /posts/reviews`
   * When a user navigates to a selected campsite page, they can view the reviews for that campsite, which directs them to this path. 
   * This action makes a fetch request to `GET /api/reviews`
 * `Get /posts/reviews/:reviewId` 
   * A user can select a single review, if the user is the owner of the review, they can edit/delete the review.
   * This action makes a fetch request to `GET /api/reviews/:reviewId` 
   * Deleting the review (if the user is an owner of the review) makes a fetch request to `DELETE /api/review/:reviewId`
