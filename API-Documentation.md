# API Routes
This web app uses these following API routes along with React to provide a single page app experience for the user.

## Sign Up
* User can sign up using an email, username, and password. 
  * `POST /api/users` - Sign Up

## Log In
* User can log in using either their email or username. 
  * `POST /api/session` - Log in User
  * `DELETE /api/session` - Log out User
  * `GET /api/session` - Check if user is logged in

## Business page
* Logged in users can create, edit, and delete their business.
  * `POST /api/businesses` - Create a business
  * `GET /api/businesses/:businessId` - Get business information
  * `PUT /api/businesses/:businessId` - Edit business information
  * `DELETE /api/businesses/:businessId` - Delete business

## Reviews
* Logged in users can create, edit, and delete their reviews. 
* All users can view reviews related to a business.
  * `GET /api/businesses/:businessId/reviews` - Get all reviews belonging to a business
  * `POST /api/businesses/:businessId/reviews` - Post a review to a business
  * `PUT /api/reviews/:reviewId` - Edit a review
  * `DELETE /api/reviews/:reviewId` - Delete a review

