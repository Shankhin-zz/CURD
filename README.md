# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:2-12-2026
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
```student_project/urls.py```
```
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('students.urls')),
]
```
```students/models.py```
```
from django.db import models


class Student(models.Model):
    """Student record stored in SQLite."""

    roll_number = models.CharField(max_length=20, unique=True)
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    course = models.CharField(max_length=100)
    age = models.PositiveIntegerField()

    def __str__(self):
        return f'{self.roll_number} - {self.name}'
```
```students/views.py```
```
from django.urls import reverse_lazy
from django.views.generic import CreateView, DeleteView, ListView, UpdateView

from .models import Student


class StudentFormMixin:
    """Shared configuration for Student Create and Update views."""

    model = Student
    fields = ['roll_number', 'name', 'email', 'course', 'age']
    template_name = 'students/student_form.html'
    success_url = reverse_lazy('student_list')


class StudentList(ListView):
    model = Student
    template_name = 'students/student_list.html'
    context_object_name = 'students'


class StudentCreate(StudentFormMixin, CreateView):
    extra_context = {'title': 'Add Student'}


class StudentUpdate(StudentFormMixin, UpdateView):
    extra_context = {'title': 'Edit Student'}


class StudentDelete(DeleteView):
    model = Student
    template_name = 'students/student_confirm_delete.html'
    success_url = reverse_lazy('student_list')
```
```students/urls.py```
```
from django.urls import path
from . import views

urlpatterns = [
    path('', views.StudentList.as_view(), name='student_list'),
    path('add/', views.StudentCreate.as_view(), name='student_create'),
    path('edit/<int:pk>/', views.StudentUpdate.as_view(), name='student_update'),
    path('delete/<int:pk>/', views.StudentDelete.as_view(), name='student_delete'),
]

```
```students/admin.py```
```
from django.contrib import admin
from .models import Student

admin.site.register(Student)

```
```students/templates/students/base.html```
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Student CRUD - Django</title>
</head>
<body>
    <h1>Student Record Manager</h1>
    <nav>
        <a href="{% url 'student_list' %}">All Students</a> |
        <a href="{% url 'student_create' %}">Add Student</a>
    </nav>
    <hr>
    {% block content %}{% endblock %}
</body>
</html>
```
```students/templates/students/student_list.html```
```
{% extends "students/base.html" %}
{% block content %}
<h2>Student Records</h2>
<table border="1" cellpadding="6" cellspacing="0">
    <tr>
        <th>Roll No</th><th>Name</th><th>Email</th><th>Course</th><th>Age</th><th>Actions</th>
    </tr>
    {% for s in students %}
    <tr>
        <td>{{ s.roll_number }}</td>
        <td>{{ s.name }}</td>
        <td>{{ s.email }}</td>
        <td>{{ s.course }}</td>
        <td>{{ s.age }}</td>
        <td>
            <a href="{% url 'student_update' s.pk %}">Edit</a> |
            <a href="{% url 'student_delete' s.pk %}">Delete</a>
        </td>
    </tr>
    {% empty %}
    <tr><td colspan="6">No student records found.</td></tr>
    {% endfor %}
</table>
{% endblock %}
```
```students/templates/students/student_form.html```
```
{% extends "students/base.html" %}
{% block content %}
<h2>{{ title }}</h2>
<form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Save</button>
    <a href="{% url 'student_list' %}">Cancel</a>
</form>
{% endblock %}
```
```students/templates/students/student_confirm_delete.html```
```
{% extends "students/base.html" %}
{% block content %}
<h2>Delete Student</h2>
<p>Are you sure you want to delete <b>{{ object.roll_number }} - {{ object.name }}</b>?</p>
<form method="post">
    {% csrf_token %}
    <button type="submit">Yes, Delete</button>
    <a href="{% url 'student_list' %}">Cancel</a>
</form>
{% endblock %}
```
``````
```
```
## OUTPUT
```Create```
<img width="1024" height="640" alt="image" src="https://github.com/user-attachments/assets/b298922e-e300-4161-b940-2f41dd1d9749" />

```Read```
<img width="1024" height="680" alt="image" src="https://github.com/user-attachments/assets/399067ea-cc8e-43b8-aac5-527b5dd6f5eb" />

```Update```
<img width="1024" height="640" alt="image" src="https://github.com/user-attachments/assets/123e361a-2854-420c-80e9-3bae1754dd47" />


```delete```
<img width="1024" height="680" alt="image" src="https://github.com/user-attachments/assets/bb84f0be-a803-47e5-8c4c-ee05f4c39412" />

## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


