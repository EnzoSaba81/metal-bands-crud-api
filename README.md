# Metal Bands CRUD API

A REST API built with Python and FastAPI to manage metal band records. It provides CRUD (Create, Read, Update, Delete) operations and uses SQLModel to interact with a relational database.

This project was developed to practice REST API development, database management, data validation, and dependency injection.

## Technologies

- **Python** – Main programming language.
- **FastAPI** – Framework for building the REST API.
- **SQLModel** – Database modeling and ORM.
- **Pydantic** – Data validation and serialization.
- **SQLAlchemy** – Database engine and connection management.
- **python-dotenv** – Environment variable management.
- **Uvicorn** – ASGI server.

## Features

- Create new metal band records.
- Retrieve a band by its ID.
- Retrieve a list of bands with pagination.
- Update existing band information.
- Delete band records.
- Automatically create database tables when the application starts.
- Validate request data using Pydantic and SQLModel.
- Handle database sessions through FastAPI dependency injection.
- Return HTTP 404 errors when a requested band does not exist.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/bandas/` | Create a new band. |
| GET | `/bandas/` | Retrieve all bands. |
| GET | `/bandas/{banda_id}` | Retrieve a band by ID. |
| PATCH | `/bandas/{banda_id}` | Update an existing band. |
| DELETE | `/bandas/{banda_id}` | Delete a band. |

### Band Data Model

Each band contains the following attributes:

| Field | Type | Description |
|---|---|---|
| `id` | Integer | Unique identifier (primary key). |
| `nombre` | String | Band name. |
| `genero` | String | Music genre. |
| `pais` | String | Country of origin. |

### Pagination

The endpoint `GET /bandas/` supports pagination through two query parameters:

- `offset`: Number of records to skip. Default: `0`.
- `limit`: Maximum number of records to return. Default: `10`. Maximum: `100`.

Example:

```text
/bandas/?offset=0&limit=10
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/EnzoSaba81/metal-bands-crud-api.git
cd metal-bands-crud-api
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Linux / macOS**
```bash
source .venv/bin/activate
```

**Windows**
```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root directory and define your database connection URL:

```env
DATABASE_URL=your_database_connection_url
```

For example, using MySQL with PyMySQL:

```env
DATABASE_URL=mysql+pymysql://username:password@localhost:3306/metal_bands
```

Replace the connection details with your own database credentials.

**Note:** The database itself must exist before starting the application. SQLModel automatically creates the required tables when the application starts.

Do not commit your `.env` file or expose database credentials in the repository.

### 5. Run the application

If your Python file is named `main.py`, start the development server with:

```bash
uvicorn main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

## Interactive API Documentation

FastAPI automatically generates interactive documentation for testing the available endpoints.

Once the server is running, access:

- **Swagger UI:** http://127.0.0.1:8000/docs
- **ReDoc:** http://127.0.0.1:8000/redoc

## Example Requests

### Create a band

**POST** `/bandas/`

```json
{
  "nombre": "Metallica",
  "genero": "Heavy Metal",
  "pais": "United States"
}
```

### Retrieve a band

**GET** `/bandas/1`

### Update a band

**PATCH** `/bandas/1`

```json
{
  "genero": "Thrash Metal"
}
```

### Delete a band

**DELETE** `/bandas/1`

Successful response:

```json
{
  "ok": true,
  "message": "Banda eliminada correctamente"
}
```

## Author

**Enzo Saba**

Computer Science Student at Universidad de la República (Udelar).

- GitHub: [@EnzoSaba81](https://github.com/EnzoSaba81)
