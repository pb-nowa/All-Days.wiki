# Frontend Routes
Our components are organized as follows:
* `Root`
   * `App`
     * `NavBar`
     * `(main component goes here)`
     * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
* `/account`
  * `SessionForm`(s)
* `/collections/mens` or `/collections/womens`
  * `ShoesIndex`
* '/products/:shoe_name'
* '/checkout'
* '/pages'