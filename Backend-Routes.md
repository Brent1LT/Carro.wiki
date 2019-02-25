# Backend Routes 

### HTML
* `GET / StaticPagesController#root`

### API Routes

### Users

* `POST /api/users`- Create a new user
* `GET /api/users/:id`- Gets user's listings

### Session

* `POST /api/session`- Log in
* `DELETE /api/session`- Log out

### Listings

* `GET /api/listings`- Get all Listings
* `GET /api/listings/:id`- Listings show page
* `POST /api/listings`- Create new Listings
* `PATCH /api/listings/:id`- Edit Listing
* `DELETE /api/listings/:id`- Delete Listing

### Cars

* `GET /api/cars`- List of all cars 

### Reviews

* `GET /api/:listing_id/reviews`- Obtains all reviews for a given listings
* `GET /api/reviews/:id`- Obtains a specific review
* `POST /api/reviews`- Post a new review
* `PATCH /api/reviews/:id`- Edit a review
* `DELETE /api/reviews`- Removes a review