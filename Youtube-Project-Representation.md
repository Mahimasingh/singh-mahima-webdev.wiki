[![Alt text](https://img.youtube.com/vi/ICKVr4Kdp9M/0.jpg)](https://www.youtube.com/watch?v=ICKVr4Kdp9M&feature=youtu.be)

# Introduction

Estilo is a shopping website for Clothing, Accessories, Sunglasses, Watches, Jewelry and Shoes. It supports 4 types of users : Anonymous, Buyer, Admin and Delivery Staff.

# Technology used

This is MEAN stack web application. I have used Google login Api, eBay API and Boostrap for features.

# Data Model

The data is stored in Mongo DB remote database on heroku. The database has user, product, order, shopping Cart and Wish list collections.

## Relationships in data

* Order -> Product : One to many relationship
* Shopping Cart -> Order : One to many relationship
* WishList -> Product : One to many relationship
* users -> product : Many to many relationship
* users -> shopping Cart : One to one
* users -> WishList : One to one

# Features

* Login
* Register
* View/Add/Delete orders from cart
* View/Add/Delete orders in WishList
* View/Add to follow wishList of users
* Add/Delete/Edit/View Product

