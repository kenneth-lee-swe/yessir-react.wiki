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