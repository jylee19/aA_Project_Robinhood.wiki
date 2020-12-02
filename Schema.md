## Users

| column name         | data type | details                   |
|---------------------|-----------|---------------------------|
| id                  | integer   | not null, primary key     |
| username            | string    | not null, indexed, unique |
| email               | string    | not null, indexed, unique |
| password_digest     | string    | not null                  |
| session_token       | string    | not null, indexed, unique |
| available_liquidity | float     | not null                  |
| portfolio_id        | integer   | not null, indexed, unique |
| trades_made_today   | integer   | not null                  |
| total_trades_made   | integer   | not null                  |
| created_at          | datetime  | not null                  |
| updated_at          | datetime  | not null                  |

   * index on username, unique: true
   * index on email, unique: true
   * index on session_token, unique: true
   * index on portfolio_id, unique: true

## Portfolio

| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | integer   | not null, primary key     |
| user_id       | integer   | not null, indexed, unique |
| value         | integer   | not null                  |
| number_stocks | integer   | not null                  |
| created_at    | datetime  | not null                  |
| updated_at    | datetime  | not null                  |

   * index on user_id, unique: true
   * has_many stocks

## Stocks

| column name         | data type | details                   |
|---------------------|-----------|---------------------------|
| id                  | integer   | not null, primary key     |
| NYSE_abv            | string    | not null, indexed, unique |
| portfolio_id        | integer   | not null, indexed, unique |
| holder_id           | integer   | not null, indexed, unique |
| value               | integer   | not null                  |
| company_description | string    | not null                  |
| number_trades       | integer   | not null                  |
| company_value(+)    | integer   | not null                  |
| industry(+)         | string    | not null                  |
| created_at          | datetime  | not null                  |
| updated_at          | datetime  | not null                  |

   * index on portfolio_id, unique: true
   * index on holder_id, unique: true
   * columns with (+) denote bonus potential column names

## Holders

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| user_id     | integer   | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

   * index on user_id, unique: true
   * has_many stocks
