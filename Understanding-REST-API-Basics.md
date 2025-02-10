# What is REST API?

REST API is a way for different programs (e.g., web applications) to communicate with each other over the internet. It works a bit like a waiter in a restaurant:

- You (the client) tell the waiter what you want (e.g., "Give me a list of users").
- The waiter (REST API) takes your order to the kitchen (the server).
- The kitchen prepares the dish (the data), and the waiter brings it back to you.

---

## How does it work?

### 1. The client sends a request:

The client (e.g., a browser or application) sends a query to the server. This query includes:
- **HTTP method** (e.g., GET, POST, PUT, DELETE) – tells the server what you want to do (retrieve data, add something new, change something, delete).
- **URL** – the address where the resource can be found (e.g., `/users`).
- Sometimes additional information, e.g., data to send (in the case of POST or PUT).

### 2. The server processes the request:

The server checks what the client wants and performs the appropriate actions (e.g., retrieves data from the database).

### 3. The server sends a response:

The server returns a response to the client, which includes:
- **Status code** (e.g., 200 – OK, 404 – Not Found, 500 – Server Error).
- **Data** (e.g., a list of users in JSON format).

---

## Example:

### 1. The client sends a request:
- **Method:** GET
- **URL:** `https://example.com/api/users`

### 2. The server responds:
- **Status Code:** 200 OK
- **Data:**
  ```json
  [
    {"id": 1, "name": "Jan Kowalski"},
    {"id": 2, "name": "Anna Nowak"}
  ]

## Key Principles of REST API:

### 1. Stateless:
Each request is independent. The server doesn’t remember what the client did previously.

### 2. Resources:
Everything is treated as a resource (e.g., users, products). Each resource has a unique address (URL).

### 3. Standard HTTP Methods:
- **GET** – retrieve data.
- **POST** – add new data.
- **PUT** – update data.
- **DELETE** – delete data.

### 4. Data Format:
Data is most often sent in **JSON** format (easy to read for both humans and machines).

---

## Summary:
REST API is simply a way for applications to communicate over the internet. The client sends a request, the server processes it, and sends back a response. It works based on simple rules and standards, which makes it easy to use.
