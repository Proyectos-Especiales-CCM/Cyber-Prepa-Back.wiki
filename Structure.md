# Project Structure: Django Application

This document outlines the main structure of the Django project to help developers understand its components and functionality.

---

## Project Overview

**Why Django?** Django is a high-level Python web framework that encourages rapid development and clean, pragmatic design. In constant evolution and a large community, Django is a great choice due to the python packages and libraries that can be used to extend its functionality in a rapid and simple way.

**In summary**, Django is fast, easy, and reliable. Furthermore, it's developed in Python :)

The project is organized into **multiple** Django apps for modular development.

**Models**, **Routes**, **Unit tests** and **Serializers** are included in each app related to the functionality they provide.

**Unit tests** and **Serializers** are included for every thought case to ensure the reliability of the codebase.

Below is a detailed walkthrough of the structure, starting with the `main` app.

---

## 1. Apps

### 1.1 Main App

The `main` app serves as the core of the project and includes configurations and essential features.

```plaintext
main/
├── asgi.py               # Asynchronous Server
├── permissions.py        # Custom permissions for views
├── serializers.py        # Serializers for core views
├── settings.py           # Core settings for the project
├── tests.py              # Health-check & logs unit tests 
├── urls.py               # Core URL routing for the app
├── views.py              # Health-check & logs views
└── wsgi.py               # Django WSGI server
```

Just to clarify some of the other core functionalities of the `main` app:

1. **Swagger Documentation**: The `swagger view` is included in the `main` app to generate API documentation of the routes and views in the project.
2. **Django Admin**: The `default Django admin view` is included in the `main` app to allow superusers (developers or maybe staff) to manage the app data in case a more complex data manipulation is required or the frontend is down.
3. **Logging**: The `logging` module and configuration to store the app behavior and events.
4. **JWT Authentication**: The `JWT` views and configuration to provide authentication.
5. **Permissions**: The `permissions` module to handle the full custom permissions to use in the views for all the project apps.

### 1.2 User App

The `user` app includes all the features related to the custom user model and user management we implemented to handle the security and authentication of the app.

```plaintext
user/
├── management/           # Custom management commands
│   └── commands/
│       └── checksuperuserexists.py # Validates if superuser exists
├── admin.py              # Add custom user model to Django admin panel
├── apps.py               # Users app configuration
├── models.py             # Custom user model
├── serializers.py        # Serializers for correct data validation
├── tests.py              # Unit tests for user app
├── urls.py               # URL routing for user app
└── views.py              # Views for user app
```

:bangbang: **Note**: There are some features that were implemented but not fully tested, neither deployed, like the reset password functionality.

Also, the check for the superuser existence is a custom command that can be run to validate if at least one superuser exists in the database and create one if it doesn't.
You can run it with the following command:

```bash
python3 manage.py checksuperuserexists
```

### 1.3 Rental App

The `rental` app includes the full functionality to manage the main purpose of the app, which is the rental of games and consoles.

```plaintext
rental/
├── admin.py              # Register rental models in Django admin panel
├── apps.py               # Rental app configuration
├── consumers.py          # WebSocket consumers for real-time functionality
├── migrations/           # Database migrations for the rental models
│   └── ...               # Auto-generated migration files / look at database model changes for more info
├── models.py             # Database models. THIS ONES may include actual logic into methods
├── routing.py            # WebSocket routing configuration
├── serializers.py        # Serializers for data validation
├── tests/                # Unit and integration tests
│   ├── test_game.py      # Game model related tests
│   ├── test_image.py     # Image model related tests
│   ├── test_play.py      # Play model related tests
│   ├── test_sanction.py  # Sanction model related tests
│   ├── test_student.py   # Student model related tests
│   └── test_websocket.py # WebSocket related tests
├── urls.py               # URL routing for rental views
└── views.py              # Views to handle rental functionality and logic
```

The `rental` app includes the following features:

1. **WebSocket**: The `WebSocket` functionality is included in the `rental` app to provide real-time functionality for the frontend.
2. **Database Models**: The `models` module includes the database models related to the rental functionality. Important models that may be used in future modules may be `Student`, and `Image`. These models are used to store the student information and the images in general.
3. **Unit Tests**: The `tests` folder includes tests for each model and the WebSocket functionality to validate functionality of all thoght cases. **To see a full list of test cases, check the Test-Cases.md file**.

## 2. Workflow

The project follows a workflow to facilitate the development process through the use of the Django REST framework library that automates much of the process.

The workflow includes the following steps:

### 2.1. Models

The `models` module includes the database models and must be the first step in any new feature development. You should verify if the current models implementation is enough to support the new feature or if you need to create or modify one.

:bangbang: **Note**: In case you need to modify the models, I recommend you look at the `Database-Changes.md` file to understand the full process to handle the database changes in the project.

### 2.2. Serializers

The `serializers` work as objects that automate common tasks such as data validation, reading data, creation, updates, and deletion of any given model. You should create a serializer for each model you have in the project and create more if you need a different behavior for the same model. A common example may be the `Play` serializers:

**Example**:

```python
class PlaySerializer(ModelSerializer):
    class Meta:
        model = Play
        fields = "__all__"


class PlayGameSerializer(PlaySerializer):
    owed_materials = SerializerMethodField()
    notices = SerializerMethodField()

    @extend_schema_field(NoticeSerializer(many=True))
    def get_notices(self, obj: Play) -> List[dict]:
        return NoticeGameSerializer(obj.student.get_notices(), many=True).data

    @extend_schema_field(OwedMaterialSerializer(many=True))
    def get_owed_materials(self, obj: Play) -> List[dict]:
        return OwedMaterialSerializer(obj.student.get_owed_material(), many=True).data
```

The `PlayGameSerializer` extends the `PlaySerializer` to include the `owed_materials` and `notices` fields. This is a common behavior in the project to extend serializers to include more fields (data) or change the behavior of the default serializer.

**Usage**:

Serializers are used in the views to automatically handle the data validation and manipulation. For example, the `PlayGameSerializer` is used in the `PlayGameView` and in case posted data is not valid, the view will return a `400 Bad Request` response with a detailed message of the error and the fields involved.

```python
class PlayGameView(CreateAPIView):
    serializer_class = PlayGameSerializer
    queryset = Play.objects.all()
```

**Note**: You can also use the `Serializers` to validate the data manuelly at any point, before returning the response or before saving the data in the database.

**Example**:

```python
serializer = PlayGameSerializer(data=request.data)
if serializer.is_valid():
    serializer.save()
else:
    return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
# Or you can raise an exception into the validation itself
serializer = PlayGameSerializer(data=request.data)
serializer.is_valid(raise_exception=True)
```

This can be useful to reasure data is correct through the whole process. Specific examples may be found in the `User` where validation is crucial to verify users data is always correct.

### 2.3. Views

We use the **Django REST framework** to create views that handle the requests and responses of the API. This views are different from the default Django views because they are automatically generated by the framework and include the `serializers` to handle the data validation and manipulation.

**Example of an automatically generated view**:

```python
from rest_framework.generics import ListCreateAPIView

class PlayView(ListCreateAPIView):
    serializer_class = PlayGameSerializer
    queryset = Play.objects.all()
```

The previous view is a `ListCreateAPIView` that includes the `PlaySerializer` to handle the data validation and manipulation of the `Play` model. This view will automatically handle the `GET` and `POST` requests to the `/play/` route when registered in the `urls.py` file.

```python
urlpatterns = [
    path('play/', PlayView.as_view(), name='play'),
]
```

**Another example:**

```python
from rest_framework.generics import RetrieveUpdateDestroyAPIView

class PlayDetailView(RetrieveUpdateDestroyAPIView):
    serializer_class = PlayGameSerializer
    queryset = Play.objects.all()
```

This view is a `RetrieveUpdateDestroyAPIView` that includes the `PlaySerializer` to handle the data validation and manipulation of the `Play` model. This view will automatically handle the `GET`, `PUT`, and `DELETE` requests to the `/play/<pk>/` route when registered in the `urls.py` file.

```python
urlpatterns = [
    path('play/', PlayView.as_view(), name='play'),
    path('play/<int:pk>/', PlayDetailView.as_view(), name='play-detail'),
]
```

:bangbang: **Important**: These examples are not the actual implementation of the views in the project. They are just explanatory examples to understand the concept of the Django REST framework views and how they work.
