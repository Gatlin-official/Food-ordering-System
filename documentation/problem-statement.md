# Online Food Ordering System — Problem Statement

## Project name
Online Food Ordering System

## Problem statement
Customers often need to visit multiple restaurant websites or contact restaurants directly to compare food items, prices, and availability. This process can be inconvenient and makes order confirmation and delivery tracking difficult. Restaurants also need a simple way to publish menus, receive customer orders, and update preparation status. The proposed Online Food Ordering System provides a single platform where customers can discover restaurants, select food, place orders, make payments, and track deliveries, while restaurants and delivery partners manage their respective tasks. The system aims to make food ordering faster, more organized, and easier to monitor.

## Target users
1. **Customer:** Registers/logs in, browses restaurants and menus, manages a cart, places orders, pays, and tracks delivery.
2. **Restaurant:** Maintains restaurant information and menu items, receives orders, accepts orders, and updates preparation status.
3. **Delivery partner:** Views assigned delivery tasks, accepts tasks, collects orders, and updates delivery status.
4. **Administrator:** Manages users, restaurants, orders, and platform operations.

## Eight application features
1. **User accounts:** Registration, login, and profile management.
2. **Restaurant listing:** Browse, search, and view available restaurants.
3. **Food menu:** View food names, descriptions, prices, and availability.
4. **Shopping cart:** Add items, remove items, and change quantities.
5. **Order placement:** Select a delivery address, confirm items, and generate an order ID.
6. **Online payment:** Select a payment method and record transaction status.
7. **Order tracking:** View order progress — received, preparing, picked up, and delivered.
8. **Delivery management:** Assign a delivery partner and update delivery progress.

## Application layers
- **Frontend:** HTML, CSS, and JavaScript (or React) provide the customer/restaurant/admin user interface.
- **Backend:** Python Flask exposes application routes/APIs and implements authentication, menu, cart, order, payment-record, and delivery logic.
- **Database:** SQLite stores users, restaurants, menu items, carts, orders, payment records, delivery assignments, and status information. PostgreSQL or MySQL can be used when scaling beyond a learning prototype.

## Expected outcome
A centralized food-ordering platform with clear responsibilities for customers, restaurants, delivery partners, and administrators. The design should support maintainability, reliable order processing, and future improvements through DevOps practices.
