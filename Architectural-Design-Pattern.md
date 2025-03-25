# Model-View-Template (MVT) Pattern (Django's Default Pattern)

Django follows the **Model-View-Template (MVT)** pattern, which is a variation of the **Model-View-Controller (MVC)** pattern.

## 1. Model

The model represents the application's **data layer**. It is responsible for interacting with the database, defining the data structure, and handling business logic related to data.

### Key Responsibilities:
- Define the schema of the database tables.
- Handle database operations (CRUD: Create, Read, Update, Delete).
- Enforce data validation and business rules.

### How it works in Django:
- Models are defined in `models.py` using Django's **ORM (Object-Relational Mapper)**.
- Each model class corresponds to a database table, and its attributes represent table columns.
- Django automatically generates the necessary SQL queries to interact with the database.

## 2. View

The View is the **logic layer** of the application. It handles user requests, processes data, and returns responses. In Django, views act as the intermediary between the Model and the Template.

### Key Responsibilities:
- Handle HTTP requests (GET, POST, etc.).
- Fetch data from the Model.
- Process business logic.
- Pass data to the Template for rendering.
- Return an HTTP response (e.g., HTML, JSON).

### How it works in Django:
- Views are defined in `views.py`.
- Django supports both **function-based views (FBVs)** and **class-based views (CBVs)**.

## 3. Template

The Template is the **presentation layer** of the application. It defines how the data is displayed to the user. Templates are typically HTML files with placeholders for dynamic data.

### Key Responsibilities:
- Define the structure and layout of the UI.
- Render dynamic data passed from the View.
- Handle basic presentation logic (e.g., loops, conditionals).

### How it works in Django:
- Templates are stored in the `templates` directory.
- Django uses its template language to insert dynamic data into HTML.
