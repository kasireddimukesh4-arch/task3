🔹 1. Setup
Uses Express framework.

Starts a server on port 3000.

Uses express.json() middleware to parse incoming JSON data.

🔹 2. Sample Data
A simple in-memory array books stores book objects.

🔹 3. API Endpoints
Method	Route	Description
GET	/books	Get all books
GET	/books/:id	Get a single book by ID
POST	/books	Add a new book
PUT	/books/:id	Update an existing book by ID
DELETE	/books/:id	Delete a book by ID

🔹 4. Functionality
GET: Returns all books or a single book by id.

POST: Adds a new book to the array (with auto-incremented id).

PUT: Modifies the title and author of a specific book.

DELETE: Removes the book with the given id from the list.

🔹 5. Testing
Can be tested using Postman, Thunder Client in VS Code, or curl.
<img width="873" height="91" alt="image" src="https://github.com/user-attachments/assets/eca74ba5-780f-47c8-a822-b4a5875b155d" />



