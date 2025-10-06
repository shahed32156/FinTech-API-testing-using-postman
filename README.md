### 💼 Project Title

FinTech API Testing With Swagger Documents using Postman.

### 📝 Project Description

A simple Node.js-based FinTech API for user account management including deposit, withdraw, transfer, and viewing transactions. The main theme of this project is to verify that the API responses, performance and identify the failure for the HTTP request methods GET and POST using Postman.

### 🚀 Features of API

- Create users
- Check user balance
- Deposit funds
- Withdraw funds
- Transfer money between users
- View transaction history
- Swagger UI documentation at /api-docs

### 🔗 FinTech API with Swagger document base URL

This url only run locally not for the public. That means this url is private. 
```
http://localhost:3000/api-docs
```

### 📜 Example Endpoints

```
POST /users - Create a new user

GET /users/:id/balance - Get balance of a user

POST /users/:id/deposit - Deposit money to a user account

POST /users/:id/withdraw - Withdraw money from a user account

POST /transfer - Transfer money from one user to another

GET /users/:id/transactions - View transaction history of a user
```

### ⚙️ Steps to run the API using Postman

- Open the Postman
- Create a **Collection**
- Create 6 **HTTP Request** according to endpoints
- Craate **Environment** for create **Base URL** variable
- Finally Run the **Collection** and view the Response

### 🗂️ Project Structure

```
│
├── Collections # Kind of directory where we create requests
├── Environments # Environment variable where we create variables in perticuar environment
├── Request # Send HTTP request to server
└── Body # (Request Body) for Send Request
└── Headers # Add Headers info
└── Scripts # Write pre-request and post-response script  
└──  Response Body # Check the Response from server
└── Headers # Check the Response Headers info
└── Test Results # View test Results against post-response scripts
```
 
### 📈 Test Results

**View Results for create a new user (POST):**

![1st image](./Image/view%20results%20of%20request%20and%20response%20body%20for%20(POST-create%20a%20new%20user).PNG)

![2nd image](./Image/view%20results%20of%20request%20and%20response%20headers%20for%20(POST-create%20a%20new%20user).PNG)

![3rd image](./Image/view%20results%20of%20post-response%20scripts%20and%20test%20results%20for%20(POST-create%20a%20new%20user).PNG)

**View Results for get balance (GET):**

![1st image](./Image/view%20results%20of%20params%20and%20response%20body%20for%20(GET-get%20balance).PNG)

![2nd image](./Image/view%20results%20of%20request%20and%20response%20headers%20for%20(GET-get%20balance).PNG)

![3rd image](./Image/view%20results%20of%20request%20and%20response%20headers%20for%20(GET-get%20balance).PNG)

![4th image](./Image/view%20results%20of%20post-response%20scripts%20and%20test%20results%20for%20(GET-get%20balance).PNG)

**View Results for get deposit money (POST):**

![1st image](./Image/view%20results%20of%20params%20(POST-deposit%20money).PNG)

![2nd image](./Image/view%20results%20of%20request%20and%20response%20headers%20for%20(POST-deposite%20money).PNG)

![3rd image](./Image/view%20results%20of%20request%20and%20response%20body%20for%20(POST-deposite%20money).PNG)

![4th image](./Image/view%20results%20of%20post-response%20scripts%20and%20test%20results%20for%20(POST-deposit%20money).PNG)

**View Results for get withdraw money (POST):**

![1st image](./Image/view%20results%20of%20params%20(POST-withdraw%20money).PNG)

![2nd image](./Image/view%20results%20of%20request%20and%20response%20body%20for%20(POST-withdraw%20money).PNG)

![3rd image](./Image/view%20results%20of%20request%20and%20response%20headers%20for%20(POST-withdraw%20money).PNG)

![4th image](./Image/view%20results%20of%20post-response%20scripts%20and%20test%20results%20for%20(POST-withdraw%20money).PNG)

**View Results for get transfer money (POST):**

![1st image](./Image/view%20results%20of%20request%20and%20response%20body%20for%20(POST-transfer%20money).PNG)

![2nd image](./Image/view%20results%20of%20request%20and%20response%20headers%20for%20(POST-transfer%20money).PNG)

![3rd image](./Image/view%20results%20of%20post-response%20scripts%20and%20test%20results%20for%20(POST-transfer%20money).PNG)

**View Results for transaction history (POST):**

![1st image](./Image/view%20results%20of%20params%20(GET-transaction%20history).PNG)

![2nd image](./Image/view%20results%20of%20request%20and%20response%20body%20for%20(GET-transacton%20history).PNG)

![3rd image](./Image/view%20results%20of%20request%20and%20response%20headers%20for%20(GET-transaction%20history).PNG)

![4th image](./Image/view%20results%20of%20post-response%20scripts%20and%20test%20results%20for%20(GET-transaction%20history).PNG)

### 🔎 Observations

- Status code are not expected for Create users (POST /users).
    - Expected Status Code: 201
    - Response Staus Code: 200
    - Test Result: Failed
- Requested Content-Type are not accepted from the server  
    - Expected Content-Type: application/json
    - Response Content-Type: text/html
    - Test Result: Failed
- Accepted Content-Type are successfully accepted from the server and send back excepted response type
    - Expected Accept: */*
    - Response Accept: */*
    - Test Result: Passed



