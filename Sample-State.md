```Javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "beer_lover142",
        checkins: [1, 3, 5]
      },
      2: {
        id: 2,
        username: "cider_guy62",
        checkins: [2, 4]
      }
    },
    brands: {
      1: {
        id: 1,
        name: "Lagunitas Brewing Company",
        city: "Petaluma",
        state: "CA",
        country: "United States"
      },
      2: {
        id: 2,
        name: "Russian River Brewing Company",
        city: "Windsor",
        state: "CA",
        country: "United States"
      }
    },
    drinks: {
      1: {
        id: 1,
        brand_id: 1,
        name: "A Little Sumpin' Sumpin' Ale",
        type: "Wheat Beer",
        subtype: "American Pale Wheat"
      },
      2: {
        id: 2,
        brand_id: 2,
        name: "Pliny the Elder",
        type: "IPA",
        subtype: "Imperial / Double",
      }
    }
    checkins: {
      1: {
        id: 1,
        user_id: 1,
        drink_id: 2,
        rating: 5,
        body: "Best beer ever!"
      }
      2: {
        id: 2,
        user_id: 2,
        drink_id: 1,
        rating: 4,
        body: "Great beer, but it's no Pliny."
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    checkinForm: ["Drink name cannot be blank"]
  },
  session: { currentUserId: 2 }
}
```