## Database Schema

<img width="848" alt="Screen Shot 2022-05-10 at 12 16 08 PM" src="https://user-images.githubusercontent.com/94200416/167677767-e69d4ef2-bb0c-469f-b315-002168428a50.png">

## Backend Routes

## Users

* GET /api/users/

Returns the information for all users

* GET /api/users/:id

Returns the information for one user

## Sessions

* GET /api/auth/

Returns the information for the logged in user

* POST /api/auth/signup

Signs a new user up

* POST /api/auth/login

Logs in a user

* DELETE /api/auth/

Logs out a user

## Dog Profile

* GET /api/pets/

Returns the information for all pets

* POST /api/pets/

Creates a new pet profile 

* GET /api/pets/:id

Returns the information for one pet

* DELETE /api/pets/:id

Deletes a pet profile

## Reservations

* GET /api/reservations/

Returns the information for all appointments 

* POST /api/reservations/

Creates a new appointment 

* GET /api/reservations/:id

Returns the information for one appointment 

* PUT /api/reservations/:id

Edits the information for one appointment

* DELETE /api/reservations/:id

Deletes an appointment 

