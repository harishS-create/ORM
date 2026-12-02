# Ex02 Django ORM Web Application
## Date: 02 December 2026

## AIM
To develop a Django Application to store and retrieve data from a Vehicle Service Database platform using Object Relational Mapping(ORM).

## DESIGN STEPS

Step 1: Install Python

Download and install Python on your system.

Step 2: Install Django

Open Command Prompt and execute:

pip install django

Step 3: Create Django Project

django-admin startproject fooddelivery
cd fooddelivery

Step 4: Create Django Application

python manage.py startapp orders

Step 5: Create Database Models

Create models for restaurants, food items, customers and orders in the models.py file.

Step 6: Configure Database

Register the application in settings.py and configure the database using Django ORM.

Step 7: Apply Migrations

python manage.py makemigrations
python manage.py migrate

Step 8: Create Views and Templates

Create views and HTML pages to display restaurants, food items and customer orders.

Step 9: Run the Django Server

python manage.py runserver

Step 10: Open the Application

Open the browser and enter:

http://127.0.0.1:8000/
## PROGRAM

from django.db import models

class Restaurant(models.Model):
    name = models.CharField(max_length=100)
    location = models.CharField(max_length=100)

    def __str__(self):
        return self.name


class FoodItem(models.Model):
    restaurant = models.ForeignKey(
        Restaurant, on_delete=models.CASCADE
    )
    name = models.CharField(max_length=100)
    price = models.IntegerField()

    def __str__(self):
        return self.name



## OUTPUT:The online food delivery application displays restaurant details, food items and order management options.



## RESULT
Thus the program for creating vehicle service Database using ORM hss been executed successfully.
