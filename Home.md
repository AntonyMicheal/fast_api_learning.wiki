

# Learning FastAPI from Scratch : GET Request

## Virtual Environment

A virtual environment in Python is a self-contained environment that allows you to work on projects with their own dependencies without affecting other projects.

## Installing Dependencies

- **pip**: Python's package manager.
- Ensure you have the latest version of pip installed.

To install the required packages for FastAPI:
```bash
pip install fastapi uvicorn[standard]
```
You can check installed packages with:
```bash
pip list
```
To install dependencies from a `requirements.txt` file:
```bash
pip install -r requirements.txt
```

## Creating Your First FastAPI Application

### Setting Up Your FastAPI App

1. **Create a new Python file**, e.g., `books.py`.

2. **Import FastAPI**:
   ```python
   from fastapi import FastAPI
   ```

3. **Instantiate FastAPI**:
   ```python
   app = FastAPI()
   ```

### Creating a GET Endpoint

1. **Define a function** that returns a value (to be consumed by clients):
   ```python
   async def first_api():
       return {"message": "Hello World!!"}
   ```

   - **Note**: `async` keyword is not necessary here, but good practice.

2. **Use a decorator** to specify the API endpoint URL:
   ```python
   @app.get("/endpoint-name")
   async def read_route():
       return {"message": "Hello World!!"}
   ```

### Running Your FastAPI Application

Execute the following command in your terminal:
```bash
uvicorn books:app --reload
```
This starts the server with automatic reloading enabled for development.

