# ProjectPlanner API

A RESTful API built with Django + Django REST Framework for managing Clients and Projects — tailored for the Nimap Backend Developer assessment.

## Technologies Used
- **Python**, **Django**, **Django REST Framework**
- **MySQL
- **Simple Basic Authentication** for endpoints
- **Postman** for testing

## Setup Instructions

### 1. Clone the repo
```bash
git clone https://github.com/tanmaynaik/ProjectPlanner.git
cd ProjectPlanner
```

### 2. Set up virtual environment
```
python -m venv venv
```
  #### Windows:
  ```
  venv\Scripts\activate
  ```
  #### macOS/Linux:
  ```
  source venv/bin/activate
  ```
```
pip install -r requirements.txt
```


### 3. Configure your database
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',  # or 'postgresql'
        'NAME': 'your_db',
        'USER': 'your_db_user',
        'PASSWORD': 'your_db_password',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```


### 4. Run migrations & create superuser
```
python manage.py migrate
python manage.py createsuperuser
```

### 5. Run the development server
```
python manage.py runserver
```
