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
    carts: {
      452: {
        userId: 11,
        status: "pending",
        createdAt: "2019-04-10T04:16:46+12:20",
        updatedAt: "2019-04-14T05:19:52+09:36"
      },
      286: {
        userId: 11,
        status: "purchased",
        createdAt: "2019-02-03T04:05:06+00:00",
        updatedAt: "2019-02-03T05:02:36+00:01" 
      }
    }
    cartItems: {
      74: {
        cartId: 452,
        itemId: 1,
        quantity: 1
      },
      75: {
        cartId: 452,
        itemId: 2,
        quantity: 1 
      },
      7: {
        cartId: 286,
        itemId: 3,
        quantity: 1,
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