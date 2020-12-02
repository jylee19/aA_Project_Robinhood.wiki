{
  entities: {
    users: {
      1: {
        id: 1,
        username: "bullish_bear",
        portfolio_id: 1,
        total_trades_made: 200
        trades_made_today: 10
      },
      2: {
        id: 2,
        username: "day_trader",
        portfolio_id: 2,
        total_trades_made: 40
        trades_made_today: 40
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
        portfolio_id: 1, 2,
        holder_id: 1,
        number_trades: 4278
      },
      2: {
        id: 2,
        portfolio_id: 1,
        holder_id: 2,
        number_trades: 219
    },
    holders: {
      1: {
        id: 1,
        user_id: 1
      },
      2: {
        id: 2,
        user_id: 2,
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
    stockForm: ["Insufficient money available"],
  },
  session: { currentUserId: 1 }
}