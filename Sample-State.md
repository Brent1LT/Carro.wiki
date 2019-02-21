```js
{
  entities: {
    listings: {
      1: {
        id: 1,
        description: "you wanna go faaaaassssstt??!",
        guidelines: "no eating in the car plz",
        userId: 2,
        tripsCounter: 12,
        price: "$57 a day",
        carId: 2
      },
      2: {
        id: 2,
        description: "slow ride, take it easy",
        guidelines: "be a fool in the city",
        userId: 1,
        tripsCounter: 1975,
        price: "$45 a day",
        carId: 1
      },
      3: {
        id: 3,
        description: "This DeLorean sure makes time fly",
        guidelines: "make sure you set the flux capacitor right",
        userId: 6,
        tripsCounter: 3,
        price: "$100 a day",
        carId: 5
      }
    },
    users: {
      1: {
        id: 1,
        firstName: "Fog",
        lastName: "Hat",
        email: "ezrider11@hotmail.com"
      },
      2: {
        id: 2,
        firstName: "Flash",
        lastName: "Sloth",
        email: "flashflash100yarddasd@zootopia.com"
      }
    },
    reviews: {
      1: {
        id: 1,
        rating: 4.0,
        body: "Heck of a ride on the wild side!",
        listing_id: 3,
        author_id: 1,
        user_id: null
      }
    },
    cars: {
      1: {
        id: 1,
        make: 'Chevy',
        model: "Camaro",
        year: 2016,
        mpg: 16,
        fuel: 91,
        numOfDoors: 2,
        numOfSeats: 4,
        listingId: 1
      }
    },
    faqs: {
      1: {
        id: 1,
        question: "Where can I pick up the car?",
        answer: "At the owner's specified location",
        listing_id: 2
      }
    },
    notifications: {
      1: {
        id: 1,
        user_id: 1,
        subject: "Come for pickup",
        body: "Your car is ready to be picked up"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    listing: ["Description body cannot be blank"],
    review: ["Rating cannot be blank"],
    car: ["Car must have a model description"],
  },
  session: { currentUserId: 6 }
}
```