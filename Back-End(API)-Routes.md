## Portfolio

Viewing your portfolio
* GET api/portfolio

Viewing your watchlists
* GET api/watchlists/:watchlist_stocks_id

Adding a stock to your portfolio
* POST api/watchlists/:watchlist_stocks/trade/:ticker

Adding a trade to your portfolio
* POST api/trades

Updating a stock in your portfolio
* PUT api/portfolio

Deleting a portfolio (first stocks, then portfolio)
* DELETE api/watchlists/:watchlist_stocks/trade/:ticker

* DELETE api/portfolio

## Asset/Stock Detail
Create an asset/stock

View company/stock details
* GET api/stocks/:ticker

## Stock search
Searching a stock
* GET api/search/:query(api/websocket link)

## News
Viewing stock related news
* GET api/news