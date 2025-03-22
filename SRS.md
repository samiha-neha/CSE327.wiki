# Software Requirements Specification - Hut Bazaar 
Prepared by

Md. Sakibul Alam Patwary	- 2131341042

Fahmida Amy Prattasha		- 2131643042

Samiha Islam Neha		- 2021669642

Maria Chowdhury Prianka		- 2122163642

Rejmin Islam			- 2211584042


PDF: [SRS.pdf](https://github.com/user-attachments/files/19402464/SRS.pdf)

North South University
Software Engineering (CSE - 327)

# Chapter 1
## Introduction
The main purpose of advancement in technology was to make our life more convenient and save time so that we can complete our tasks easily and use time more efficiently. In today's busy world, people prefer shopping that is quick, convenient, and hassle-free. Traditional grocery shopping often involves long queues,crowded stores and bargaining which are time-consuming and troublesome . To solve these problems, Hut Bazaar shop online  provides a simple and efficient way for customers to order groceries online from the comfort of their homes. 
### 1.1 Purpose
The purpose of this project is to develop a Online shop that enables customers to:
Purchase groceries online.
Get varieties of products at the same place.
Find the best deals.
Use secure and multiple payment options.
Enables customers to choose product based on reviews by other customer
Allows quick add to cart option from wish-list for future purchases
### 1.2 Intended Audience
Developers: To understand the project requirements and focus on necessary features.
Project Testers: To verify that the system meets all functional and non-functional requirements.
Project Manager: To ensure it is clear, feasible, and aligned with project goals.
### 1.3 Intended Use
Developers: Can use this report to understand key project features and plan for future updates.
Project Testers: Will use it to test the functionality and ensure a smooth user experience.
Project Manager:  Will use it to plan, allocate resources, track progress and ensure the final outcome meets specified requirements.


### 1.4 Product Scope
This web-based application will help people by providing a reliable and efficient online platform. The goal is to simplify grocery shopping and make it more accessible for users.
Benefits of this web application:
Customers can order groceries online and get them delivered to their doorstep.
Users can search and compare products easily.
Provides secure and multiple payment options.
Objective of our web application:
Provide a hassle-free online grocery shopping experience.
Help customers save time and effort by shopping online.
Goals:
Ensure customers receive fresh and quality groceries.
Provide affordable and competitive pricing.
Make online grocery shopping accessible and user-friendly.
Hut Bazaar shop online aims to provide a simpler, smarter, and more convenient experience instead of  traditional grocery shopping 
# Chapter 2

## General Overview
We attempt to build a web-based grocery e-commerce platform named Hut Bazaar that allows users to browse, purchase, and manage their grocery needs online that will be delivered at their respective addresses. The platform will provide a seamless shopping experience with features like product search, ratings and reviews, a shopping cart, and a secure checkout process. This application will serve as a one-stop solution for grocery shopping online. It will also offer features like order tracking, order history, discount coupons, a wishlist, and a user-friendly admin panel for efficient store management.
### 2.1 User Classes and Characteristics
This e-commerce platform is designed for two types of users with specific needs:
• Customers:
• Can browse and search for grocery products.
• Can add products to their cart and complete purchases.
• Can leave ratings and reviews for products.
• Can track orders and manage their profile.
• Can save products to a wishlist for future purchases.
• Admin (Store Managers):
• Can add, edit, or remove products.
• Can manage user orders manually.
• Can provide discounts and promotions.
### 2.2 User Needs
Our grocery e-commerce platform is designed to make shopping effortless and convenient. Customers will be able to shop for groceries anytime possibly from anywhere, eliminating the need to visit physical stores. By creating an account, users can personalize their experience, save favorite products, and receive tailored recommendations. A secure checkout system will ensure safe transactions, supporting multiple payment options, including digital wallets and cash on delivery. Transparency will be a key feature, allowing customers to check ratings and reviews before making a purchase. Additionally, users will have access to real-time order tracking, enabling them to track their orders from processing to delivery. For store administrators, the platform will provide an efficient management system to update product listings, manage inventory, and process orders seamlessly.

### 2.3 Operating Environment
The operating environment for our website, Hut Bazaar, is listed below:
Servers: Localhost
Frontend: HTML, CSS, DJango
Backend: Django
Language: Python
Operating system: Any kind of operating system that supports browsing. Such as windows, macOS, ios, android, linux, etc.
Third-party email services such as ‘SendGrid’ for notifications.
### 2.4 Constraints
• The platform will be developed using Python language.
• The system must be compatible with the client’s operating environment.
• The development must end within 1.5 months.
### 2.5 Assumptions
• Users can read and write English.
• Users have internet connections and devices to access the website.
• Users are familiar with web browsing and basic e-commerce functionality.
• Users will provide valid shipping and payment details for transactions.

# Chapter 3
## 3.1 Functional Requirements : 
### 1. Title: Secure User Registration and Login
As a: Customer

I want to: register and log in securely with ease

So that: I can have access to add items to my cart, have order history, and see personal information.

Confirmation:
* Users can log in using email and password.
* Users can reset their password using the 'Forgot Password' option and get a reset password link in the email.
* Passwords must have strong security by enforcing restrictions (minimum 8 characters, symbols, uppercase, and lowercase letters).
* An error message is shown if the password is incorrect or the email does not exist.

### 2. Title: View Product List
As a: Customer

I want to: view all the products available

So that: I can see multiple products at a time

Confirmation:
* Users can view all the products available.
* Users can see the product name and price with the item’s picture.
* Users can see product options or varieties available on one page.
* Users can easily find similar products.
* Users can select how they want to view the list of products.
* Users see an error message if there is any issue loading the page.
* Users can apply filter to see product list according to their preference style
* Users can sort the product listing according to their preference 
* Users can choose to see products of a particular price range.


### 3. Title: View Details Page
As a: Customer

I want to: view detailed information about a specific item

So that: I can make an informed decision and purchase products as per my requirements.

Confirmation:
* Users can view details of a specific item, including product description, image, and reviews if available.
* Users can add the item to their cart.
* Users can choose the amount they would like to add to their cart.
* Users can easily go back and visit the product list.
* Users can choose to checkout after adding the item to their cart.
* Users see an error message if the item is not available or there is any issue retrieving its information.
* Users can request for an item which is out of stock.
* Users can see customer feedback for that product 


### 4. Title: Ratings and Reviews
As a: Customer

I want to: rate the products I bought and leave reviews

So that: I can share my experience and help other customers make decisions while purchasing.

Confirmation:
* Only verified buyers can submit reviews to maintain authenticity.
* Users can write a review and rate a product using a star-based system (1-5 stars).
* Users can edit or delete their own reviews.
* Users can see other customers’ ratings and reviews on the product page.
* Users can upvote or downvote reviews based on helpfulness.
* Users can report inappropriate or misleading reviews.
* Reviews can include images or videos for better clarity.
* Users receive notifications when someone replies to their review.
* Admins can moderate and remove fake or abusive reviews.
* Reviews can be filtered by rating (e.g., highest rated, lowest rated, most recent).


### 5. Title: Shopping Cart
As a: Customer

I want to: add, remove, and update items in my shopping cart

So that: I can manage my purchases before checking out.

Confirmation:
* Users can add or remove products from their shopping cart from the product page.
* Users can change the quantity of items in their cart.
* Users see a real-time update of the total cost.
* Users are notified if a product in their cart goes out of stock.
* Users can save items in their cart for later purchase.
* Users can apply discount codes or coupons in the cart.
* Users can estimate shipping costs before proceeding to checkout.
* Users can move items from the cart to a wishlist.
* The cart persists across sessions when logged in.
* The system suggests related products based on cart items.
* Users receive alerts for price drops on items in their cart.


### 6. Title: Checkout System
As a: Customer

I want to: check my shopping cart and checkout by selecting a payment option

So that: I can purchase and receive my ordered products.

Confirmation:
* Users can view their shopping cart's summarized version and see the total cost.
* Users can apply discount coupon codes.
* Users can choose a payment method.
* Users are asked to log in or sign up if not logged in.
* Users see an error if the address and phone number are missing (mandatory fields).
* If the voucher was already used before, then show an error saying “voucher already redeemed”
* Cannot use more than 2 vouchers for a single purchase
* Emergency vouchers are only for regular customers. If they are short in money, it will be discounted for that particular order, but the amount will be added to the next order.
* Have vouchers restricted to specific payment options for possible partnerships for certain periods of time. For example, bkash will have coupon code bkash100, which will only work if the bkash method is used.
* Show a list of vouchers currently available for use with details such as amount/percentage and requirements.


### 7. Title: Order Confirmation
As a: Customer

I want to: see summarized order information containing the order number and receive a confirmation email

So that: I can be assured that my purchase was successful.

Confirmation:
* Users are redirected to the confirmation page on a successful order.
* The order number is displayed on the confirmation page.
* Users receive a confirmation email at their registered email address.
* Users can download the order receipt.
* Check stock before order confirmation and give a pop up notification if quantity crosses the stock.
* If an item is out of stock, redirect to a page showing alternative choices to choose from.
* Check card balance before order confirmation.
* If the card does not have enough balance, what to do? allow multiple payment options and split the amount into multiple payment methods. Otherwise, cancel the order.
* The user is provided with a link to track the order's status through email and sms.
* Check if the voucher is allowed with the selected payment method. If not allowed, show an error message and ask to selected the payment method according to voucher requirement.



### 8. Title: User Profile
As a: Customer

I want to: have a personal profile where my details will be displayed

So that: I can check and change my personal details if necessary and check my order history.

Confirmation:
* Users can check their personal profile when they are logged in.
* Users can edit their name, phone number, and password.
* Users can save multiple addresses and select the current shipping address.
* Users can save multiple preferred payment methods.
* Users can check the list of products they reviewed in the past.
* Users can check their order history.
* Users can deactivate or delete their accounts.


### 9. Title: Admin Panel
As an: Admin

I want to: add, edit, or remove products from the catalog

So that: I can keep the product list updated and accurate for customers.

Confirmation:
* Admins can add new products with details such as name, description, price, images, and stock availability.  
* Admins can edit existing product information.  
* Admins can delete products from the catalog.  
* Admins will see the 'Order Listed Successfully' pop-up when an order is successfully placed.  
* Admins see an error message if there is an issue updating the product catalog.  
* Admins can categorize products into different sections for better organization.  
* Admins can manage product visibility (e.g., hide or feature specific products).
* Admins receive notifications if stock levels are low.  
* Admins can archive products instead of deleting them permanently.  
* Admins can restore archived products if needed.  
* Admins can set discount prices and promotional offers on products.  
* Admins can track and log all changes made to product listings.
 

### 10. Title: Order Tracking
As a: Customer

I want to: track the status of my order

So that: I can know when to expect my delivery.

Confirmation:
* Users can track the status of their orders (e.g., processing, shipped, delivered).  
* Users can view estimated delivery times and any delays.  
* Users receive notifications when their order status changes.  
* Users can contact customer support if they face issues with their order. 
* Users can view a real-time tracking link for their shipment, if available.  
* Users can check the delivery partner and tracking ID associated with their order.  
* Users receive updates via email, SMS, or push notifications.  
* Users can request order cancellations or modifications before the order is shipped.  
* Users can provide delivery instructions or change the delivery address if the order has not yet been dispatched.


### 11. Title: Wishlist
As a: Customer

I want to: have a wishlist for future purchases

So that: I can easily remember and save what items I need for my next purchase.

Confirmation:
* Users can add items that they wish to purchase later.
* Users can remove items from the wishlist.
* Users can directly add items to the cart from the wishlist and save time.
* Users can make organised/categorised wishlists for future use (e.g, 'Weekly Groceries', 'Monthly Groceries', 'Birthday Party').
* Users must be logged in to add items to the wishlist.


## 3.2 Non-Functional Requirements 
### 1. Performance
The website should load within 3 seconds on a standard broadband connection.
Product search, cart updates, and checkout should be completed in ≤3 seconds.

### 2. Security

Data Protection: Safe customer personal information (name, address, payment details, phone number) database and restrict access to authorized personnel.
Authentication: Require strong passwords (minimum 8 characters, uppercase, lowercase, numbers, symbols).
Data Integrity: Prevent unauthorized modifications.
Order confirmation notification to email.

### 3. Usability

The website should have a user-friendly, intuitive interface with clear navigation.
It should be fully responsive, ensuring smooth functionality on desktops, tablets, and smartphones.
Search functionality should be accurate, efficient, and allow sorting and filtering of results.

### 4. Reliability

The website should be reliable and robust.
The website must handle expected or non-expected errors in ways that prevent loss of information and application crashes.

### 5. Maintainability
The codebase should be modular, well-documented, and follow industry coding standards.
The system should be designed to be easily testable, debuggable, and scalable for future updates.
