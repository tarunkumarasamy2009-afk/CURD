# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:20/11/2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
```
<html>
<head>
    <title>Student Management System</title>

    <style>
        body {
            font-family: Arial;
            background-color: #f0f4f8;
            padding: 30px;
        }

        h1 {
            text-align: center;
            color: #173b70;
        }

        .container {
            background: white;
            padding: 25px;
            width: 80%;
            margin: auto;
            border-radius: 10px;
            box-shadow: 0 3px 10px #ccc;
        }

        input {
            padding: 10px;
            margin: 8px;
            width: 90%;
        }

        button {
            padding: 10px 20px;
            background: #2563eb;
            color: white;
            border: none;
            cursor: pointer;
            border-radius: 5px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 25px;
        }

        th, td {
            border: 1px solid #ccc;
            padding: 12px;
            text-align: center;
        }

        th {
            background: #173b70;
            color: white;
        }

        .delete {
            background: red;
        }

        .edit {
            background: green;
        }
    </style>
</head>

<body>

    <h1>Student Record Management</h1>

    <div class="container">

        <h2>Add Student Details</h2>

        <!-- Create Operation -->
        <form method="POST" action="{% url 'add_student' %}">
            {% csrf_token %}

            <input type="text" name="name"
            placeholder="Enter Student Name" required>

            <input type="text" name="rollno"
            placeholder="Enter Roll Number" required>

            <input type="email" name="email"
            placeholder="Enter Email" required>

            <input type="text" name="department"
            placeholder="Enter Department" required>

            <button type="submit">Add Student</button>
        </form>

        <h2>Student Records</h2>

        <!-- Read Operation -->
        <table>
            <tr>
                <th>Roll No</th>
                <th>Name</th>
                <th>Email</th>
                <th>Department</th>
                <th>Actions</th>
            </tr>

            {% for student in students %}
            <tr>
                <td>{{ student.rollno }}</td>
                <td>{{ student.name }}</td>
                <td>{{ student.email }}</td>
                <td>{{ student.department }}</td>

                <td>
                    <!-- Update Operation -->
                    <a href="{% url 'edit_student' student.id %}">
                        <button class="edit">Edit</button>
                    </a>

                    <!-- Delete Operation -->
                    <form method="POST"
                    action="{% url 'delete_student' student.id %}"
                    style="display:inline;">
                        {% csrf_token %}
                        <button class="delete"
                        type="submit">Delete</button>
                    </form>
                </td>
            </tr>
            {% endfor %}

        </table>

    </div>

</body>
</html>

```



## OUTPUT
<img width="1701" height="890" alt="image" src="https://github.com/user-attachments/assets/209422fe-e8dd-4c97-81bd-69c4c8254e85" />




## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


