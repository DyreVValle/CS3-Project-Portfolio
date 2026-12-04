# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 | Student | Uses the app to browse the canteen menu, place orders, and view queue status  |
| 2 | Canteen Staff | Represents the Food Server and Cashier (prepares orders, verify prices, and update order statuses) |
| 3 | Order | Records the specific food items requested by the student, total amount, and current status |
| 4 | Menu Item | Represents an available food item along with its price and availability |
| 5 | Payment | Tracks the transaction details, total cost, and payment method |

### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 | Student | Browses |  Menu Item |
| 2 | Student | Places/Submits | Order |
| 3 | Student | Settles/Pays | Payment |
| 4 | Canteen staff | Prepares/Updates | Order |
| 5 | Canteen staff | Veriifes | Payment |


---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 | Student | Represents the scholar/customer picking up the order |
| 2 | CanteenStaff | Represents the food server and cashier, managing orders and verifying payments. |
| 3 | MenuItem | Represents an individual food item or delicacy listed on the canteen menu |
| 4 | Order | Represents a student's complete request, queue position, and preparation status 
| 5 | Payment | Represents the final transaction for your order (online or cash) |

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Student

**Purpose:**  
Allows scholars to view the menu, submit food orders, pay, and receive pickup notifications 

#### Attributes

| Attribute | Description |
|---|---|
| studentID|Unique school ID number identifying the student |
|name | Full name of the student placing the order|
|activeOrderID | Reference to the student's current ongoing order|
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
|browseMenu() | Displays the list of available canteen food items and prices|
| placeOrder()|Submits selected menu items to create a new Order in the live queue |
|receiveNotification() | Alerts the student when their food is ready for pickup|
| | |

---

### Class No. 2

**Class Name:** CanteenStaff

**Purpose:**  
Enables food servers and cashiers to view incoming orders, verify payments, and update queue status

#### Attributes

| Attribute | Description |
|---|---|
|staffID |Unique identifier for the canteen personnel |
|name |Name of the staff member |
|role |Role of the staff member (Food Server or Cashier) |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
|viewQueue() |Displays incoming orders arranged chronologically by time of request |
|verifyPayment() | Confirms whether online or cash payment matches the total price|
| updateOrderStatus()|Marks an order as "Preparing" or "Ready for Pickup" to trigger notifications    |
| | |

---

### Class No. 3

**Class Name:** MenuItem

**Purpose:**  
Stores information about each food item/delicacy offered by the canteen

#### Attributes

| Attribute | Description |
|---|---|
| itemID| Unique code for the food item|
|itemName |Name of the dish, snack, or drink |
|price |Cost of a single serving of the item |
| isAvailable|Boolean status (true/false) indicating if the item is currently in stock |

#### Methods

| Method Name | What does it do? |
|---|---|
|updateAvailability() | Changes the item's status when it runs out or is restocked|
|updatePrice() |Modifies the listed price of the food item |
| | |
| | |

---

### Class No. 4

**Class Name:** Order

**Purpose:**  
Records a student's food request, including the total amount, queue number, and preparation status

#### Attributes

| Attribute | Description |
|---|---|
| orderID | Unique number identifying each order |
| queueNumber | The order's position in the live canteen queue |
| totalAmount | Total cost of all menu items in the order |
| status | Current state of the order ("Pending", "Preparing", or "Ready for Pickup") |

#### Methods

| Method Name | What does it do? |
|---|---|
| calculateTotal() | Computes the total price of all menu items in the order |
| assignQueuePosition() | Gives the order a queue number based on the time it was submitted |
| notifyStudent() | Alerts the student when the order's status changes or is ready for pickup |
| | |

---

### Class No. 5

**Class Name:** Payment

**Purpose:**  
Tracks the payment made by the student for a specific order, whether online or in cash

#### Attributes

| Attribute | Description |
|---|---|
| paymentID | Unique number identifying each payment |
| orderID | Reference to the order being paid for |
| paymentMethod | Method used to pay (Online or Cash) |
| amountPaid | Amount of money given by the student |
| isPaid | Boolean status (true/false) indicating if the order has been fully paid |

#### Methods

| Method Name | What does it do? |
|---|---|
| processOnlinePayment() | Handles the student's online payment and returns whether it was successful |
| confirmCashPayment() | Marks the order as paid once the cashier receives the cash payment |
| | |
| | |

---


**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 | Student | Association | Order | A Student interacts with the system to create and submit an Order, and receives updates from it. |
| 2 | CanteenStaff | Association | Order | CanteenStaff view, prepare, and update the status of an Order in the queue. |
| 3 | Order | Aggregation | MenuItem | An Order groups together one or more MenuItem objects, though each MenuItem continues to exist independently on the menu even if an order is completed or canceled. |
| 4 | Order | Composition | Payment | A Payment belongs strictly to a specific Order and cannot exist meaningfully in the system without an Order to pay for. |
| 5 | CanteenStaff | Association | Payment | The cashier (CanteenStaff) checks and verifies the Payment to ensure the correct amount was paid. |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
