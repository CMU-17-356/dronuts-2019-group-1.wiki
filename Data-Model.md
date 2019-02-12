This Wiki page contains documentation of our team's initial data model.

# ERD (Entity Relationships Diagram) Draft
After some initial discussion about which pieces of information we needed to track throughout the Dronut delivery process, we generated the following ERD model. (Right click and open image in new tab to get better view)
![](https://i.imgur.com/CxiyWnQ.png)

# Relevant Objects
We decided on the following objects for our app's data model: Users (which can then be subdivided into Customers and Employees), Orders, Drones, and Donuts. 

## User
Below is a JSON example of the User object.
```
{
  "user_id": 1,
  "username": "agao",
  "password": "12345",
  "full_name": "Andy Gao",
  "email": "agao@andrew.cmu.edu",
  "address": "5023 Forbes Ave",
  "phone_number": 9011234567,
}
```
User schema/spec:
```
{
  "user_id": Number, // Unique for each user
  "username": String, // Unique for each user
  "password": String, // Hashed value
  "full_name": String,
  "email": String,
  "address": String, // or other appropriate location type
  "phone_number": Number, // or other appropriate phone number type
}
```

### Customer
Below is a JSON example of the Customer object.
```
{
  "customer_id": 1,
  "user_id": 1,
  "address": "5023 Forbes Ave",
  "birthday": 12041997,
  "fav_donut": "pineapple",
  "credit_card": 1234567898765432
}
```
Customer schema/spec:
```
{
  "customer_id": Integer, // Unique for each customer
  "user_id": Number,
  "address": String,
  "birthday": ?Date,
  "fav_donut": String, // match our available donut types
  "credit_card": Integer // hashed value
}
```

### Employee
Below is a JSON example of the Employee object.
```
{
  "employee_id": 1,
  "user_id": 1,
  "position": "manager"
}
```
Employee schema/spec:
```
{
  "employee_id": Number, // Unique for each employee
  "user_id": Number,
  "position": String // represents their control within app
}
```

## Order
Below is a JSON example of the Order object.
```
{
  "order_id": 1,
  "customer_id": 1,
  "employee_id": 1,
  "time": "2012-11-04 14:55:45",
  "drone_id": 1
}
```
Order Schema/Spec:
```
{
  "order_id": Number,
  "customer_id": Number, // reference existing customer
  "employee_id": Number, // reference existing employee who's assigned to an order
  "time": Time, // refer to a specific point of time of purchase
  "drone_id": Number // reference existing drone
}
```

## Drone
Below is a JSON example of the Drone object.
```
{
  "drone_id": 1,
  "drone_name": "charles",
  "drone_model": "xyzrqs",
  "location": [
    12,
    423
  ],
  "in_use": "true"
}
```
Drone schema/spec:
```
{
  "drone_id": Number, // Unique for each drone
  "drone_name": String, // Unique for each drone
  "drone_model": String, // defined by drone manufacturer
  "location": Coordinates, // some data structure representing location coordinates (lat, long)
  "in_use": Boolean // true if out for delivery, false if charging / idle at store
}
```

## Donut
Below is a JSON example of the Donut object.
```
{
  "donut_id": 1,
  "donut_name": "Pineapple",
  "ingredients": [
    "pineapple",
    "flour",
    "sugar"
  ],
  "price": 3.50
}
```
Donut schema/spec:
```
{
  "donut_id": Number,
  "donut_name": String,
  "ingredients": [String],
  "price": Number // precision to 2 decimal places
}
```

## Donut List
Below is a JSON example of the Donut List object.
```
{
  "donut_list_id": 1,
  "order_id": 1,
  "donut_id": 2
}
```
Donut List schema/spec:
```
{
  "donut_list_id": Number, // unique to each donut list
  "order_id": Number, // reference an existing Order
  "donut_id": Number 
}
```