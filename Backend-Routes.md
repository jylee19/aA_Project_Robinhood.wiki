## HTML
* Get / StaticPagesController#root

## API Endpoints

### Users
* GET /api/users - returns the user info/portfolio
* POST /api/users - sign up

### Session
* POST /api/session - log in
* DELETE /api/session - log out

### Portfolio
* GET /api/portfolio/:id - returns the user's portfolio
* POST /api/portfolio - Adds a stock into portfolio
* PATCH /api/portfolio/:id - Adds more of an existing stock or partially sells some assets but not all
* DELETE /api/chirps/:id - Sells a stock

### Stocks
* GET /api/stock/:id = returns a stock's page

### Holder
* GET /api/holder/:id - returns the user's holder or cart
* POST /api/portfolio - Adds a stock into holder
* PATCH /api/portfolio/:id - Adds more of an existing stock or partially removes some stocks but not all
* DELETE /api/chirps/:id - Removes from holder list

