# Welcome to Group 4 Thneed Inc. Phase 2

## Project Intro
Our Thneed application is designed for an employee of the Thneed company to keep track of orders and shipments in the system. It stores all of the order, shipment, inventory, and customer information in a text file to be read and edited by the program. The program has the functionality to add a customer, add a new order, view the order information, and see a projected fill date for the order. It also allows the user to create a new shipment, with predicted incoming dates, as well as an inventory view. <br>

## State of Code

### Code Production

* Code is serialized and hash mapped 
* Code has testing files 

### GUI Functionality
* GUI main page allows user to log in with a name and customer ID 
* GUI main page allows user to create a new customer with name, address, and phone 
* Once customer is registered, new window allows user to place new order, update order, fill order, or log back out 
* Update order replaces the current order 
* Fill order changed order fill date to present date 
* Customer can still see orders from other customers 
* Place order allows users to add order to a cart before checking out
* Log in has error handling where name and customer ID must be in the system 
### File Setup
* Customer class 
* Order class 
* Thneed class 
* CustomerHomeController 
* CustomerLoginController 
* EditOrdersController 

### Issues
* Problems with updating order 
* Noticed that when trying to update an order that currently has one Thneed with an order with 2, order does not update and keeps the original

## Architecture
![](https://github.com/leyla-gulsen/I311_project_part2/blob/master/images/architecture_diagram2.png)

### Inventory Class:
* updateInventory() which communicates with the shipment class 
* loadInventory() which communicates with the file system to load data 
* saveInventory() communicates with the file system to save data 
* scheduleReplacement() internally updates schedules replacements 

### Reports Class:
* getOrdersList() communicates with the file system to read order data 
ordersFilledReport() communicates with the Order class to analyze order data 
mostPopularThneed() communicates with the Order and Thneed classes to analyze order data 
topCustomerReport() communicates with the Order and Customer classes to analyse order data 

### Order Class:
* Getters and setters 

### Shipment Class:
* Getters and setters, toString() 

### Thneed Class:
* No external connection, called by other files


## Unresolved Issues and Bugs
### What’s not working: 
* Tracking backorders 
* Scheduled Inventory automatic update on backordered items 
* Shipments do not leave GUI automatically when filled 
### Bugs we’re dealing with: 
* Functioning error with ObjectInputStream in reports and inventory class's methods work, however eclipse gives an error message 

## Testing
* Leyla created the JUnit test files on her local computer where JUnit 5 was available. The tests only work with JUnit 5. 
* Test files include: CustomerTest.java, InventoryTest.java, OrderTest.java, ReportTest.java, ShipmentTest.java, and ThneedTest.java 
* Overall strategy - made tests for all classes
* Made sure to test getters and setters, testing for different situations 
* Tested key functionality for each class and methods within 
* All tests currently pass! 

## Road Map
* Forked and set up repo 
* Read through new Phase 2 project requirements 
* Cloned and ran new code 
* Documented difference between old/new code and issues/file structure of new code
* Created new class: inventory 
* Create new field in order for projected date filled 
* Created ReportView.fxml and InventoryView.fxml and controllers for both 
* Created group member branches
* Order class updated 
* Began work on new inventory class 
* Separated inventory class into two classes: ***inventory***, which has dates of new shipments, and ***shipment***, which has details of the items in the new inventory shipment, and the date that it is coming in
* Figuring out how to connect ***inventory*** and ***shipment*** classes. Figuring out how to display these in GUI
* Shipment class calls Thneed - hashmap pairs Thneed with quantity like a dictionary. Shipment class is similar to Order 
* Work on inventory class 
* Finalized shipment class 
* Figuring out how to connect inventory to update based on filling orders and shipment dates 
* Added code to InventoryViewController and ReportView for functionality of the new method 
* Began work on presentation slides 
* Created all new GUI and controller to handle shipments.
* Made significant changes to inventory view controller.
* Created new branch to test large changes.
* Added projected fill date to orders 
* Added projected dates to shipments
* Redesigned GUI on Inventory page
* Finished inventory view and shipment controllers
* Finished and connected the following methods in Report.java to their corresponding controller files: **ordersFilledReport()** , **mostPopularThneed()** , **leastPopularReport()** , **topCustomerReport()** , methods in Report.java. 
* Added **JUnit 5 Test Case** files for the following classes: **Customer**, **Inventory**, **Order**, **Report**, **Shipment**, and **Inventory**. 
* Filming presentation and finishing up project 


