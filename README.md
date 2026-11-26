# KBBX

```q
prices:100 105 110 108 115 120
```

Rendement total entre le premier et dernier prix

```q
(120%100)-1

p1: 1 _ prices
p2: -1 _ prices
returns: (p1 % p2) - 1
avg returns
first prices
last prices
sum prices
avg prices
prices[0]
prices[0 2]
prices[1]:105.0

market:`AAPL`MSFT`NVDA!150.5 420.2 135.8
market[`AAPL]
key market
value market
market[`AAPL]:155.0


trades:([] time:09:00:00 09:01:00 09:02:00; sym:`AAPL`MSFT`AAPL; price:150.2 420.5 151.1; qty:100 50 200 )
count trades
cols trades

trades`price
trades[`price]


trades:([] 
    time:09:00:00 09:01:00 09:02:00 09:03:00 09:04:00 09:05:00;
    sym:`AAPL`MSFT`AAPL`NVDA`MSFT`AAPL;
    price:150.2 420.5 151.1 135.8 421.0 150.8;
    qty:100 50 200 300 150 250
)

trades:([] time:09:00:00 09:01:00 09:02:00 09:03:00 09:04:00 09:05:00; sym:`AAPL`MSFT`AAPL`NVDA`MSFT`AAPL; price:150.2 420.5 151.1 135.8 421.0 150.8; qty:100 50 200 300 150 250)

select sym, price from trades
select from trades where sym=`AAPL

/the comma is AND
select from trades where sym=`AAPL,qty>100

/the pipe | is OR
select from trades where (sym=`AAPL) | (qty>100)

/select retourne une table.
/exec retourne directement les valeurs de l'expression.

exec price from trades
exec price from trades where sym = `AAPL
exec avg price from trades where sym=`AAPL

update notional:price*qty from trades

delete notional from trades
delete from trades where sym=`NVDA

select totalQty:sum qty by sym from trades
select avgPrice:avg price by sym from trades

select totalQty:sum qty, avgPrice:avg price, minPrice:min price, maxPrice:max price by sym from trades

/Calcule le VWAP de chaque instrument. Le VWAP est la moyenne des prix pondérée par les quantités.
select vwap:(sum price*qty)%sum qty by sym from trades


```


