```javascript
{
  entities: {
    businesses: {
      1: {
        id: 1,
        business_name: "McDonalds",
        user_id: 11,
      },
      2: {
        id: 2,
        business_name: "Burger King",
        user_id: 25,
      },
      3: {
        id: 3,
        business_name: "Cheeseboard",
        user_id: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "Mortons_Kosher_Salt",
        owned_business: [1],        
      },
      25: {
        id: 25,
        username: "McCormiks_Black_Pepper",
      }
    },
    reviews: {
      10: {
        likerId: 11,
        chirpId: 1,
      },
      11: {
        likerId: 25,
        chirpId: 1,
      },
      12: {
        likerId: 25,
        chirpId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```