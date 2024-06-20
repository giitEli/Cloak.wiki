# API Routes

## User
### POST /api/users
Create a user

send:
{
  "email": "users email",
  "first": "first name",
  "last": "last name",
  "password": "hashed password"
}

recieve:
{
  "message": "success",
  "data": {
    "id": "users id",
    "email": "users email",
    "first": "first name",
    "last": "last name"
  }
}

### PUT /api/users/:userId
Edit a users information

send: 
{
  "first": "first name",
  "last": "last name"
}

receive:
{
  "message": "success",
  "data": {
    "id": "users id",
    "email": "users email",
    "first": "first name",
    "last": "last name"
  }
}

## Portfolio

### GET /api/portfolios
eager load all of the users portfolio data and return as an obj. Eager load to reduce external API calls.

receive:
{
  "message": "success",
  "data": {
    "portfolio1": "relevant stock data",
    "portfolio2": "relevant stock data"
  },
  "total": "relevant total data"
}

### POST /api/portfolios
create a new portfolio

send:
{
  "name": "portfolio name"
}

receive:
{
  "message": "success",
  "name": "portfolio name"
}

### PUT /api/portfolios/:portfolioId

change a portfolio's name

send:
{
  "name": "portfolio name"
}

receive:
{
  "message": "success",
  "name": "portfolio name"
}

### PUT /api/portfolios/:portfolioId/balance

send:
{
  "type": "deposit or withdraw",
  "amount": "amount of money you want to deposit or withdraw"
}

recieve:
{
  "message": "success",
  "data": {
    "balance": "new balance"
  }
}


add or remove a from the portfolio balance

### POST /api/portfolios/:portfolioId/stocks

add a stock to a portfolio

### DELETE /api/portfolios/:portfolioId/stocks

delete a stock from a portfolio

### DELETE /api/portfolios/:portfolioId

delete a portfolio

## Stocks

### GET /api/stocks

get a paginated list of all stocks

### GET /api/stocks/:stockId

get data on a specific stock

## Order

### GET /api/orders

get a users current order

### POST /api/orders/:orderId/stocks

add a stock to the current users order

### PUT /api/orders/:orderId/stocks

edit the amount of stock in a users order

### DELETE /api/orders/:orderId/stocks

remove a stock from the users order

### DELETE /api/orders/:orderId

delete a users current order

## Watchlist

### GET /api/users/:userId/watchlist

get the current users watchlist

### POST /api/users/:userId/watchlist
add a stock to a current users watchlist

### DELETE /api/users/:userId/watchlist
remove a stock from the current users watchlist

## Search

### GET /api/stocks/search
search for stocks based on stock name or symbol. 

## Transactions

### GET /api/session/transactions

get a paginated list of all of the users transactions