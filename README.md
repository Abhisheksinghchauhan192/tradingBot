# Trading Bot - Binance Futures Testnet

## Setup

1. Clone repo
2. Create a virtual env of python using 

`python -m venv .venv`

3. Install dependencies:

`   pip install -r requirements.txt`

3. Create .env:
example
```
   API_KEY=your_key
   API_SECRET=your_secret
```

## Run
you can try the bot using following queries it suport 

### Market Order
`python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001`

### Limit Order
`python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 60000`

## Features
- Market & Limit Orders
- CLI input validation
- Logging (trading_bot.log)
- Error handling

## Assuming that .. 
- API keys are valid
