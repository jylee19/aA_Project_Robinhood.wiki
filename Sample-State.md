{
  entities: {
    users: {
      1: {
        id: 1,
        username: "bullish_bear",
        portfolioId: 1,
        totalTradesMade: 200
        tradesMadeToday: 10
      },
      2: {
        id: 2,
        username: "day_trader",
        portfolioId: 2,
        totalTradesMade: 40
        tradesMadeToday: 40
      }
    },
    portfolio: {
      1: {
        id: 1,
        user_id: 1      
      },
      2: {
        id: 2,
        user_id: 2      
      }
    },
    stocks: {
      1: {
        id: 1,
        portfolioId: 1, 2,
        holderId: 1,
        numberTrades: 4278
      },
      2: {
        id: 2,
        portfolioId: 1,
        holderId: 2,
        numberTrades: 219
    },
    holders: {
      1: {
        id: 1,
        userId: 1
      },
      2: {
        id: 2,
        userId: 2,
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
    stockForm: ["Insufficient money available"],
  },
  session: { currentUserId: 1 }
}