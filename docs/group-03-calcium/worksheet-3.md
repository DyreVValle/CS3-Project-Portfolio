# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| Student | Represents a student who orders food from the canteen. | Allows students to browse the menu, place orders, and receive notifications regarding updates on their order. |
| CanteenStaff | Represents the staff members who manage student orders and serve them. | Allows staff to view the queue, verify payments, and update order statuses. |
| Order | Represents a student's food order. | Stores order details, calculates the total price, and assigns queue numbers for each student. |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Association ( Student -> Order ) | A student can place multiple orders, while each order belongs to one student. |
| Association ( CanteenStaff -> Order ) | Canteen staff view, prepare, and update the status of orders in the queue. |
| Aggregation ( Order <- MenuItem ) | An order groups menu items together, though items remain on the menu independently. |
|  |  |
|  |  |

#### C. Overall Design Explanation

The Student browses the MenuItems and places an Order which consists of one or more MenuItems and is assigned a queue number and a total amount. Every Order has a Payment which is paid by the Student either online or cash . The CanteenStaff checks whether the Payment is equal to the total of the order . The CanteenStaff then prepares the Order and updates its status, notifying the Student when the food is ready for collection.
