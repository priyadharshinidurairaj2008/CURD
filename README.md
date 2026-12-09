## EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:09/12/2026
## Reg.no:26018361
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
~~~
### models.py
python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    reg_no = models.CharField(max_length=20)
    department = models.CharField(max_length=50)
    email = models.EmailField()

    def __str__(self):
        return self.name


### views.py
python
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

def student_list(request):
    if request.method == 'POST':
        name = request.POST.get('name')
        reg_no = request.POST.get('reg_no')
        department = request.POST.get('department')
        email = request.POST.get('email')
        Student.objects.create(name=name, reg_no=reg_no, department=department, email=email)
        return redirect('student_list')
    students = Student.objects.all()
    return render(request, 'index.html', {'students': students})

def update_student(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.name = request.POST.get('name')
        student.reg_no = request.POST.get('reg_no')
        student.department = request.POST.get('department')
        student.email = request.POST.get('email')
        student.save()
        return redirect('student_list')
    return render(request, 'update.html', {'student': student})

def delete_student(request, id):
    student = get_object_or_404(Student, id=id)
    student.delete()
    return redirect('student_list')


### urls.py
python
from django.contrib import admin
from django.urls import path
from studentapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.student_list, name='student_list'),
    path('update/<int:id>/', views.update_student, name='update_student'),
    path('delete/<int:id>/', views.delete_student, name='delete_student'),
]
~~~

## OUTPUT

<img width="1119" height="332" alt="Screenshot 2026-12-09 164309" src="https://github.com/user-attachments/assets/86e5f169-ade0-4030-991c-dec8451afa11" />
<img width="1912" height="964" alt="Screenshot 2026-12-09 163851" src="https://github.com/user-attachments/assets/d81ef491-79b1-45d8-9516-ed6cf5a03e64" />
<img width="1917" height="981" alt="Screenshot 2026-12-09 164252" src="https://github.com/user-attachments/assets/0a352b80-3ee2-488f-841c-44c29a0c88c4" />
<img width="1910" height="846" alt="Screenshot 2026-12-09 164647" src="https://github.com/user-attachments/assets/077a2b44-c236-45f9-8c5d-22c760c7a8c6" />


## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


