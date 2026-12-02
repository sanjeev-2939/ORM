# Ex02 Django ORM Web Application
## Date: 30-11-2026

## AIM
To develop a Django application to manage an online food delivery platform like Zomato/Swiggy using Object Relational Mapping (ORM).

## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
```
admin.py

from django.contrib import admin
from .models import Cars,CarsAdmin
admin.site.register(Cars,CarsAdmin)

models.py

from django.db import models
from django.contrib import admin
class Cars(models.Model):
    mid=models.IntegerField()
    mname=models.CharField(max_length=100)
    collection=models.IntegerField()
    year=models.IntegerField()
    rating=models.FloatField()

class CarsAdmin(admin.ModelAdmin):
    list_display=('mid','mname','collection','year','rating')

```
## OUTPUT

![alt text](<Screenshot (104).png>)

## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
