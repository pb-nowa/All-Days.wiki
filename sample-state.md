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
    users: {
      11: {
        id: 11,
        email: "teyu@gmail.com",
        cartItems: [24, 25, 35],        
    },
    shoes: {
      2: {
        name: 11,
        style: "runners",
        material: "leather",
        gender: "male",
        price: 99,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    paymentForm: ["Payment information must be valid"],
  },
  session: { currentUserId: 11 }
}