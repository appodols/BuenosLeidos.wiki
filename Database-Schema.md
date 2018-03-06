Users:
1. ID: integer, not null, primary key
2. Password-digest, string, not null
3. Username: string, not null
4. Session-token: string, not null
5. E-mail, string

Books:
1. ID, integer, primary key
2. Author, string, not null
3. Description, string
4. Average rating, integer
5. Genre, string
6. Title, string, not null
7. File path for cover, 

Bookshelves:
1. ID, integer, primary key
2. Name, string, not null
3. User_id, integer, not null

Bookshelves and Books join-table:
1. ID, primary key
2. Bookshelf ID, integer, not null, foreign key
3. user_id, integer, not null, foreign key
4. book_id, integer, foreign key




