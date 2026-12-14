#Ex 03 - CRUD Web Application Development Using Django
## DATE : 11-11-2026
## REF NO : 26013221
##AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

##DESIGN STEPS

###Step 1: Create a Django project and an application.

###Step 2:Define the Student model with the required fields (Name and Email).

###Step 3:Run migrations to create the database table.

###Step 4:Configure URL routing for Home, Add, Update, and Delete operations.

###Step 5:Create the home() view to retrieve and display all student records.

###Step 6:Create the add() view to insert a new student record into the database.

###Step 7:Create the update() view to modify an existing student record using its ID.

###Step 8:Create the delete() view to remove a student record using its ID.

###Step 9:Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.

###Step 10:Run the Django development server and perform all CRUD operations through the web browser.

##PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>Book Management System</title>
</head>
<body>

    <h1>Book Management System</h1>

    <a href="{% url 'add_book' %}">Add New Book</a>

    <h2>Book Details</h2>

    <table border="1" cellpadding="10">
        <tr>
            <th>ID</th>
            <th>Title</th>
            <th>Author</th>
            <th>Price</th>
            <th>Action</th>
        </tr>

        {% for book in books %}
        <tr>
            <td>{{ book.id }}</td>
            <td>{{ book.title }}</td>
            <td>{{ book.author }}</td>
            <td>{{ book.price }}</td>
            <td>
                <a href="{% url 'update_book' book.id %}">Edit</a>
                |
                <a href="{% url 'delete_book' book.id %}">Delete</a>
            </td>
        </tr>
        {% endfor %}

    </table>

</body>
</html>
```
##OUTPUT
<img width="1600" height="727" alt="WhatsApp Image 2026-12-11 at 6 43 02 PM" src="https://github.com/user-attachments/assets/37371b13-c78b-4c9e-ab4a-0aefe8fc3298" />
<img width="1600" height="727" alt="WhatsApp Image 2026-12-11 at 6 43 12 PM" src="https://github.com/user-attachments/assets/5e5768d6-9ce6-43b7-aa9e-ff01a6d66eb9" />
<img width="1600" height="707" alt="WhatsApp Image 2026-12-11 at 6 42 49 PM" src="https://github.com/user-attachments/assets/e1267ca8-1a1a-4850-afdc-bca92d299825" />
<img width="1582" height="701" alt="WhatsApp Image 2026-12-11 at 6 43 23 PM" src="https://github.com/user-attachments/assets/4ac4cd9a-08bd-464d-b07b-7bae2af6e8ae" />


##RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.

