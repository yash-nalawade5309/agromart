# AgroMart - Farmer to Customer Platform
#Team Members
-Yash Nalawade
-sayali Nalawade
-Dhanashri Nikalje
## Project Description
AgroMart is a web application that connects farmers directly with customers.
Farmers can sell their products without middlemen and get a better price.
Customers get fresh products at a lower cost.
## Tools & Technologies
- HTML, CSS, JavaScript
- Python, Flask
- PostgreSQL
- Git and GitHub
- VS Code
  ## Branching Strategy
- main branch: Final and stable code
- feature/* branches: One branch for each new feature
    - feature/login
    - feature/registration
    - feature/add-product
    - feature/search
    - feature/cart
    - feature/order
    - feature/dashboard

 ## User stroies
US-1: As a farmer, I want to register so that I can sell my products on AgroMart.

US-2: As a farmer, I want to add my products with price so that customers can buy them.

US-3: As a customer, I want to search vegetables and fruits so that I can buy fresh products.

US-4: As a customer, I want to add products to cart so that I can order them.

US-5: As a customer, I want to place an order so that I can get products at home.

US-6: As a farmer, I want to see customer orders so that I can deliver them.

## Acceptance Criteria - 10 User Stories

### US01 - Login and Authentication
- Given the user has a valid account.
- When the user enters correct email and password.
- Then the system should allow the user to log in.

### US02 - Farmer Information Management
- Given the farmer is registered.
- When the farmer updates name, mobile number and village and clicks Save.
- Then the system should save the farmer information.

### US03 - Product Entry
- Given the farmer is logged in.
- When the farmer enters product name, price and quantity and submits.
- Then the system should save the product successfully.

### US04 - Price and Total Calculation
- Given products are added to the cart.
- When the customer changes the quantity.
- Then the system should display total quantity, total price and delivery charge.

### US05 - Product Publication
- Given the product details are ready.
- When the farmer clicks Publish Product.
- Then the system should display the product online for customers.

### US06 - Order Checking
- Given the customer is logged in.
- When the customer opens the My Orders section.
- Then the system should display the order status.

### US07 - Bill Download and Print
- Given the order is placed successfully.
- When the customer clicks Download Bill.
- Then the system should download the bill.

### US08 - Search and Filter
- Given the customer is logged in.
- When the customer searches using a product name.
- Then the system should display the matching products.

### US09 - Product Correction
- Given the farmer is logged in.
- When the farmer corrects the price or quantity and saves.
- Then the system should update the product correctly.

### US10 - Admin Dashboard
- Given the admin is logged in.
- When the admin opens the dashboard.
- Then the system should display total orders, total sales and best-selling products.
