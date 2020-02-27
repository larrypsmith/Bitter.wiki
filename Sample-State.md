```Javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "beer_lover142",
      },
      2: {
        id: 2,
        username: "cider_guy62",
      }
    },
    breweries: {
      1: {
        id: 1,
        name: "Lagunitas Brewing Company",
        city: "Petaluma",
        state: "CA",
        country: "United States",
        description: "A great brewery in Petaluma"
      },
      2: {
        id: 2,
        name: "Russian River Brewing Company",
        city: "Windsor",
        state: "CA",
        country: "United States"
        description: "An awesome brewery in Santa Rosa"
      }
    },
    beers: {
      1: {
        id: 1,
        brewery_id: 1,
        name: "A Little Sumpin' Sumpin' Ale",
        type: "Wheat Beer",
        subtype: "American Pale Wheat",
        abv: 7.5,
        ibu: 64,
        description: "Way smooth and silky with a nice wheatly-esque-ish-ness.
      },
      2: {
        id: 2,
        brewery_id: 2,
        name: "Pliny the Elder",
        type: "IPA",
        subtype: "Imperial / Double",
        abv: 8,
        ibu: 100,
        description: "A true leader in the hop-wars of the west coast."
      }
    },
    checkins: {
      1: {
        id: 1,
        user_id: 1,
        beer_id: 2,
        rating: 5,
        body: "Best beer ever!"
      }
      2: {
        id: 2,
        user_id: 2,
        beer_id: 1,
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