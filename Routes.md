Backend:

Users
 1. POST /api/users - Sign Up
 2. GET /api/users/:id - Show, New, Edit actions 

Session
 1. POST /api/session  - Login
 2. DELETE /api/session - Logout

Bookshelves
 1. GET /api/bookshelves/:id - Returns the specific bookshelf
 2. POST /api/bookshelves - Creates a bookshelf
 3. PATCH /api/bookshelves/:id - Updates a bookshelf
 

Books
 1. GET /api/books/:id Returns the specific book
 2. GET /api/books/reviews Returns the reviews for a specific book
 3. POST /api/books Creates a book

Frontend  
1. /books/id - Show page for a specific book
2. users/id - User's home page 
3. /books - Displays all of the User's books if they are logged in
4. / - Directs to the home page for Goodreads
5. /bookshelves/:bookShelfId - Allows users to look at a certain bookshelf
6. /add/books - Allows users to add books to GoodReads' database

