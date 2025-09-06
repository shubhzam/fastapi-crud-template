# FastAPI CRUD Template

This repository provides a simple, well-structured template for building a RESTful API with **FastAPI**. It includes the core components needed for **CRUD** (Create, Read, Update, Delete) operations with a database.

---

## Features

* **FastAPI**: A modern, fast web framework for building APIs.
* **Structured Project Layout**: A clear separation of concerns with dedicated files for models, schemas, and CRUD logic.
* **Database Integration**: Ready to be connected to a relational database.

---

## Project Structure

* `main.py`: The entry point for the FastAPI application.
* `models.py`: Defines the database models.
* `schemas.py`: Defines the Pydantic schemas for request and response validation.
* `database.py`: Handles the database session and connection logic.
* `crud.py`: Contains the functions for database queries (CRUD operations).
* `sqlite-demo.py`: A simple script to demonstrate database interaction.
* `test.db`: A SQLite database file for local testing.

---

## Getting Started

### Prerequisites

* Python 3.7+
* `pip`

### Installation

1.  Clone the repository:
    ```bash
    git clone <repository_url>
    cd fastapi-crud-template
    ```
2.  Install the required dependencies:
    ```bash
    pip install fastapi "uvicorn[standard]"
    ```
    (You may need to install other dependencies like `sqlalchemy` or a database driver depending on your specific setup.)

### Running the Application

To start the development server, run:
```bash
uvicorn main:app --reload
