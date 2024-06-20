# API Routes

## User
### POST /api/users
Create a user

### PUT /api/users
Edit a users information

### PUT /api/users/balance
add or remove money from a users balance

### DELETE /api/users/:userId
delete a user only if the don't have any stock and their balance is zero

## Portfolio

### GET /api/user/:userId/portfolios
eager load all of the users portfolio data and return as an obj. Eager load to reduce external API calls.

receive
{
  "message": "success",
  "data": {
    "portfolio1": "relevant stock data",
    "portfolio2": "relevant stock data"
  },
  "total": "relevant total data"
}

### POST /api/user/:userId/portfolios
create a new portfolio

send
{
  "name": "portfolio name"
}

receive
{
  "message": "success",
  "name": "portfolio name"
}

### PUT /api/portfolios/:portfolioId

add or remove a specific stock from a portfolio

send
{
  "symbol": "APPL",
  "type": "add"
}

receive
{
  "message": "success",
  "symbol": "APPL",
  "type": "add"
}

DELETE /api/portfolios/:portfolioId

delete a portfolio

## Stocks

GET /api/user/:userId/stocks

get a list of all of the users owned stocks

POST /api/user/:userId/

