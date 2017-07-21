# Introduction
Retailing is the activity of selling goods and services to a final consumer for his own use. It is
concerned with getting goods in their finished state into the heads of customers who are prepared to pay for the
pleasure of eating, wearing or experiencing particular products items. Retailing is all about distribution of goods
and services. Retailers form the link between the manufacturers, wholesalers, agents and the customers. They
are the persons who keep in touch with the customers and get an opportunity to understand their needs and
preferences.
 
# Problem Statement


![](https://pbs.twimg.com/profile_images/2911665943/8c7c5329ebfb59aad7804730d7775edd_400x400.png)


ESTILO is a fashion and life-style e-commerce retail website.Customer can browse through the product catalog and add the items to shopping cart. He/She can  proceed to checkout as long as his/her shopping cart is not empty. Customer will require to login to the system when he proceed to checkout, or he can create an account if he not yet have one. The order will charge to the credit card registered in customer's account. Customer need to provides full name, email address, phone number, credit card and billing address details when creating an account.Customer can login to the system to maintain his account information, such as changing phone number,address, and credit card details, and check the status of his orders upon order received, the sales staff will process the order by charge to customer's credit card. Once the order has been charged, he will then mark the order as paid and pass to courier company and deliver them to customer. If the items customer ordered is out of stock, then the order will mark as on hold.Once the item is arrived, the order will pass to courier company for delivery. Customer can return it by register in the online shop. Courier company will collect the item from customer and sales staff will refund the money for that item. Marketing staff responsible to maintain the product catalog. He can also setup the promotion item list and send promotion email to customer.

# API used 

1. **UniteU Retail API**

UniteU Technologies is an e-commerce provider. Its Retail API provides an open integration path for merchants and 3rd developers to connect to the UniteU Connected Commerce platform. The Retail API enables the integration of back-office and retail management systems with UniteU. It can be used to add on to any of the existing retail management and POS integrations that UniteU offers as off-the-shelf solutions along with providing custom integration paths for systems not currently available as off-the-shelf solutions from UniteU. 

2. **Facebook SDK for JavaScript**

Facebook Login with the Facebook SDK for JavaScript enables people to sign into your web page with their Facebook credentials

3. **Payment Gateway API**

Payment gateways in WooCommerce are class based and can be added through traditional plugins

# Domain Objects

## 1. **Products**

Estilo websites sells clothing apparels, shoes, accessories, sunglasses and bags. A user can browse through the catalog and choose what he/she wishes to buy.

**Relationship with other domain objects**

* Products-Wishlist : Products can be added to Wishlist
* Products-Shopping Cart : Products can be added to shopping cart
* Products-User : User can view the products

## 2. **Wishlist**

Estilo provides a wishlist option, which is a list of the products a user likes. Wishlist products can be added to the cart.

**Relationship with other domain objects**

* Wishlist-Products : Wishlist contains products
* Wishlist-User : Users can edit/update products in Wishlist

## 3. **Shopping Cart**

Estilo provides a shopping cart which contains products a user is ready to buy. 

**Relationship with other domain objects**

* Shopping Cart-Products : Shopping Cart contains products
* Shopping Cart-User : User can edit shopping cart

## 4. **User**

A user is also a domain object.

**Relationship with other domain objects**

* User-Products : User can view products
* User-Wishlist : User can add products to wishlist
* User-Shopping Cart : User can add products to shopping cart


# Human Users

## 1. **Administrators**

Administrators are responsible to monitor the website. They have the permissions to add/delete the products. They can delete the comments/reviews provided by the customers who buy products.

**Goals** 

* Administrators are responsible to add/update/delete products.
* Administrators are responsible for updating/viewing reviews of buyers

**Relationship with other users**

* Administrator-Buyer : Buyers can contact administrator for more information regarding a product
* Administrator-Marketing Staff : Administrator can talk to marketing staff regarding payments and delivery charges.

**Relationship with domain objects**
* Administrator-Products : Administrators add/delete/modify products
* Administrator-Wishlist : Administrator can view Wishlist to see which products are in demand 

## 2. **Buyers**

Buyers as the name suggests are those users who can browse the catalog, add to the wishlist and eventually buy products from the website.

**Goals** 

* Buyers are responsible to buy products.
* Buyers can add review for products.
* Buyers can add products to wishlist.
* Buyers can add products to shopping cart.

**Relationship with other users**

* Administrator-Buyer : Buyers can contact administrator for more information regarding a product
* Buyer-Marketing Staff : Buyers can talk to marketing staff regarding payments and delivery charges.

**Relationship with domain objects**
* Buyers-Products : Buyers can buy products
* Buyers-Wishlist : Buyers can add/delete products in wishlist
* Buyers-shopping cart : Buyers can add/delete products in wishlist


## 3. **Marketing Staff**

Marketing staff are those people who are responsible to check if payments have been made successfully, and the products are delivered to the desired customers. If a product is defected, they are responsible to give the buyers a refund. They should also notify administrators regarding the same.

**Goals** 

* Marketing staff are responsible to see delivery of products.
* Marketing staff are responsible to edit price if products.

**Relationship with other users**

* Administrator-Marketing staff : Marketing staff can contact administrator for more information regarding a product
* Buyer-Marketing Staff : Buyers can talk to marketing staff regarding payments and delivery charges.

**Relationship with domain objects**

* Marketing Staff-Products : Marketing staff can update price of products
