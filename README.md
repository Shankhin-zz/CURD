# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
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
```students/models.py```
```
from django.db import models

class Student(models.Model):
    roll_number = models.CharField(max_length=20, unique=True)
    name = models.CharField(max_length=100)
    email = models.EmailField()
    course = models.CharField(max_length=100)
    age = models.PositiveIntegerField()
```
```students/views.py```
```
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

def student_list(request):
    return render(request, 'students/list.html', {'students': Student.objects.all()})

def student_save(request, pk=None):
    student = get_object_or_404(Student, pk=pk) if pk else Student()
    if request.method == 'POST':
        for f in ['roll_number', 'name', 'email', 'course', 'age']:
            setattr(student, f, request.POST[f])
        student.save()
        return redirect('student_list')
    return render(request, 'students/form.html', {'student': student})

def student_delete(request, pk):
    if request.method == 'POST':
        get_object_or_404(Student, pk=pk).delete()
        return redirect('student_list')
    return render(request, 'students/delete.html', {'student': get_object_or_404(Student, pk=pk)})
```
```students/urls.py```
```from django.urls import path```
```
from . import views

urlpatterns = [
    path('', views.student_list, name='student_list'),
    path('add/', views.student_save, name='student_add'),
    path('edit/<int:pk>/', views.student_save, name='student_edit'),
    path('delete/<int:pk>/', views.student_delete, name='student_delete'),
]
```
```student_crud_project/urls.py```
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('students.urls')),
]
```
```students/templates/students/list.html```
```
<h1>Students</h1>
<a href="{% url 'student_add' %}">+ Add</a>
<table border="1" cellpadding="6">
  <tr><th>Roll</th><th>Name</th><th>Email</th><th>Course</th><th>Age</th><th>Actions</th></tr>
  {% for s in students %}
  <tr>
    <td>{{ s.roll_number }}</td><td>{{ s.name }}</td><td>{{ s.email }}</td>
    <td>{{ s.course }}</td><td>{{ s.age }}</td>
    <td><a href="{% url 'student_edit' s.pk %}">Edit</a> | <a href="{% url 'student_delete' s.pk %}">Delete</a></td>
  </tr>
  {% endfor %}
</table>
```
```students/templates/students/form.html```
```
<h1>Student Form</h1>
<form method="post">{% csrf_token %}
  <input name="roll_number" placeholder="Roll No" value="{{ student.roll_number|default:'' }}" required><br>
  <input name="name" placeholder="Name" value="{{ student.name|default:'' }}" required><br>
  <input type="email" name="email" placeholder="Email" value="{{ student.email|default:'' }}" required><br>
  <input name="course" placeholder="Course" value="{{ student.course|default:'' }}" required><br>
  <input type="number" name="age" placeholder="Age" value="{{ student.age|default:'' }}" required><br>
  <button type="submit">Save</button> <a href="{% url 'student_list' %}">Cancel</a>
</form>
```
```students/templates/students/delete.html```
```
<form method="post">{% csrf_token %}
  <p>Delete {{ student.name }}?</p>
  <button type="submit">Confirm</button> <a href="{% url 'student_list' %}">Cancel</a>
</form>
```

## OUTPUT




## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


