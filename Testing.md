# Introduction
Estilo is a shopping retail website marketing apparels, watches, shoes, bags, accessories and jewelry. It is a MEAN stack web application which caters services and functionalities over a broad spectrum. Since there are diverse relationship among users and domains, testing is an important step in project development. Please find below the relationships and methods to test them.

# Deployed Link 

https://webdev-project-app.herokuapp.com/#!/

# Repository

https://github.com/Mahimasingh/webdev-project

# User to User Relationship

Well there are three logged in users : Buyer, Delivery Staff and Administrator.

### Buyer and Buyer 

A buyer can log into the application and view her details. She can see other online users and can choose to follow them. She can view the wishLists she is following and can choose to Unfollow them.

### Buyer and Admin 

A buyer and admin relationship is more of view only relationship. Admin can monitor the activities of buyer by which products a buyer is adding to the cart and wishlist. Buyer is indirectly related to administrator, as buyer can only view/buy a product added by an administrator.

### Buyer and Delivery Staff

If a buyer chooses to purchase a product which needs to be delivered, delivery staff would automatically be able to see in it's viewing window.

### Administrator and Delivery Staff

Administrator can keep an eye on Delivery Staff and orders for them.

# Domain to Domain Relationships

There are 4 domains in this model : Product, Order, Shopping Cart and WishList

### Product and Order

An order can have a single product id of any quantity. When a buyer chooses to add a product to cart, an order is created for the chosen product and is added to the cart of user. Buyer can see the order in shopping Cart

### Order and Shopping Cart

Shopping Cart is associated to a user and can have multiple orders in it.When a buyer chooses to add a product to cart, an order is created for the chosen product and is added to the cart of user.

### Product and Wish List

Wish List is associated to a user and can have multiple products in it. A buyer can add his/her favorite products in wishlist and can also delete it. 

# User to Domain Relationships

Users : Administrators, Buyers and Delivery Staff
Domains : Products, Orders, Wish List and Shopping Cart 

### Product and Administrator

Administrator can add/view/delete/update a product.

### Buyer and Product

Buyer can view/insert/delete a product to shopping Cart.

### Shopping Cart, Wish List and Administrator

Administrator can view products/orders in shopping cart and wishlist.

### Orders and Delivery Staff

Delivery Staff can view the orders which they have to deliver.

# Credentials for usage

* Administrator
username : **admin** password : **admin**

* Delivery Staff
username : **charlie** password : **charlie**

* Buyers
1. username : **bob** password : **bob**
2. username : **daniel** password **daniel** 

