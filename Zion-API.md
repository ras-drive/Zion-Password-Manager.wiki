# Users
## Account Endpoints
### /register/{email}/{password}
this endpoint will respond with a 200 OK when it successfully
adds a user with your credentials into the database
### /login/{email}/{password}
can be used as a way to validate emails.
returns a 200 OK when an email in the database can be mapped to
the supplied email, and the password when hashed with the user's
salt supplies the same hash as the users stored hash.
