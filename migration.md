### create new migrate
```
python manage.py makemigrations --name changed_my_model your_app_label
```

### apply the new migration
```
python manage.py migrate
```

### reversing migrations
```
# to reverse migration books.0003 
python manage.py migrate books 0002
```