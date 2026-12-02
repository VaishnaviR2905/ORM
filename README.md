# Ex01 Django ORM Web Application
## Date:26.11.2026

## AIM
To develop a Django application to store and retrieve data from a Car Inventory Database using Object Relational Mapping(ORM).

## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAMfrom django.db import models
```
from django.contrib import admin
class Car(models.Model):
    name=models.CharField(max_length=100)
    model_number=models.IntegerField()
    color=models.CharField(max_length=20)
    year=models.IntegerField()
    price=models.IntegerField()
class CarAdmin(admin.ModelAdmin):
    list_display = ('name', 'model_number','color','year','price')
```
```
from django.contrib import admin
from .models import Car,CarAdmin

admin.site.register(Car, CarAdmin)
```

## OUTPUT

<img width="1887" height="710" alt="Screenshot 2026-12-02 082149" src="https://github.com/user-attachments/assets/ea95f53b-df28-4505-a407-a449a1dea575" />

## RESULT
Thus the program for creating car inventory database database using ORM hass been executed successfully
