Clear instructions on how to run the application:

1. Install dependencies: npm install
2. Start the server: node app.js
3. The server will run on: http://localhost:3000

Postman requests to test:

- **GET /books** – Get all books  
- **GET /books/:id** – Get one book  
- **POST /books** – Create a book (requires "Authorization: yoursecretkey")  
- **PUT /books/:id** – Update a book (requires authorization)  
- **DELETE /books/:id** – Delete a book (requires authorization)

Postman Collection is in this git to see all test cases.