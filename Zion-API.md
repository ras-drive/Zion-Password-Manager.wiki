# Users

## Account Endpoints

### POST /api/user/{AuthJson}

this endpoint will respond with a 200 OK when it successfully
adds a user with your credentials into the database

### POST /api/login/user/{AuthJson}

can be used as a way to validate emails.
returns a 200 OK when an email in the database can be mapped to
the supplied email, and the password when hashed with the user's
salt supplies the same hash as the users stored hash.

### GET /api/logout

logs the user out of the service and redirects them to the home page
