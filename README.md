# About
    This is a simple Rails API for 'products'. 
    Each 'product' has a 'name' and 'price'.
    It exposes endpoints to 'list products', 'show' a single product, and 'create' a product. 
    It allows 'filtering' products by a 'minimum price'.

# STEPS:
- rails db:migrate:status
- rails g model product name:string price:decimal
- rails db:create
- rails db:migrate
- rails g controller products
- build controller logic
- tests as per TESTING

# TESTING
curl -X POST http://127.0.0.1:3000/products -H "Content-Type: application/json" -d '{"product":{"name":"water","price":0.99}}'

curl -X POST http://127.0.0.1:3000/products -H "Content-Type: application/json" -d '{"product": {"name":"paracetamol", "price":1.99}}'

curl -X POST http://127.0.0.1:3000/products -H "Content-Type: application/json" -d '{"product": {"name":"chicken soup", "price":13.298763456268438}}'

curl -X POST http://127.0.0.1:3000/products -H "Content-Type: application/json" -d '{"product": {"name":"something", "price":5.99}}'

http://127.0.0.1:3000/products

http://127.0.0.1:3000/products/2

http://127.0.0.1:3000/products?minimum_price=5.99