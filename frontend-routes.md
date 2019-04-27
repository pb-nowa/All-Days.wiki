# Frontend Routes
Our components are organized as follows:
* `Root`
   * `App`
     * `NavBar`
     * `(main component goes here)`
     * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
  * `Home`
* `/account`
  * `SessionForm`(s)
* `/collections/mens` or `/collections/womens`
  * `ItemsIndex`
* '/products/:shoe_name'
  * `ShoesShow`
* '/checkout'
  * `CheckoutForm`
  * `CartItemsShow`
* '/pages'
  * Additional information unrelated to the user