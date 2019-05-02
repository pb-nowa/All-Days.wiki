```js
{
  entities: {
    items: {
      1: {
        id: 1,
        color: "charcoal",
        shoeId: 12,
      },
      2: {
        id: 2,
        color: "navy blue",
        shoeId: 12,
      },
      3: {
        id: 3,
        body: "charcoal",
        shoeId: 13,
      }
    },
    user: {
      11: {
        id: 11,
        email: "teyu@gmail.com",        
    },
    shoes: {
      2: {
        name: 12,
        style: "comfort",
        material: "wool",
        gender: "male",
        price: 99,
      },
    cart: {
      452: {
        userId: 11,
        status: "pending"
      },
      286: {
        userId: 11,
        status: "purchased"
      }
    }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect email/password combination"]
  },
  session: { id: 11 }
}