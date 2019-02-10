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

### Employee
Below is a JSON example of the Employee object.
```
{
  "employee_id": 1,
  "user_id": 1,
  "position": "manager"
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

## Donut List
Below is a JSON example of the Donut List object.
```
{
  "donut_list_id": 1,
  "order_id": 1,
  "donut_id": 2
}
```