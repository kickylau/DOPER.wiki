## Splash

This route renders the landing page of the app. Unless a user is logged in, this is the only page accessible. Users can sign up, log in, or log in as a demo user from this page.

* GET /


## Auth/Users

Users can sign up, log in, or log in as demo user.

* GET /signup
* POST /signup
* GET /login
* POST /login


## Dog Profile
* GET /api/pets/ :  Returns the information for all pets

* POST /api/pets/ : Creates a new pet profile

* GET /api/pets/:id : Returns the information for one pet

* DELETE /api/pets/:id : Deletes a pet profile

## Reservations
* GET /api/reservations/ : Returns the information for all appointments

* POST /api/reservations/ : Creates a new appointment

* GET /api/reservations/:id : Returns the information for one appointment

* PUT /api/reservations/:id : Edits the information for one appointment

* DELETE /api/reservations/:id : Deletes an appointment