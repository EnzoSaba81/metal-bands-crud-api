# Metal Bands CRUD API

REST API developed with Python and FastAPI to manage information about metal bands. It allows users to create, retrieve, update, and delete records stored in a database.

This project was developed to practice REST API development, database management, and CRUD operations.

## Technologies

- **Python:** Main programming language.
- **FastAPI:** Framework for building the REST API.
- **SQLModel:** ORM for database interactions.
- **Pydantic:** Data validation and management.
- **SQLAlchemy:** Database toolkit and ORM.
- **PyMySQL:** MySQL database driver.
- **python-dotenv:** Environment variable management.
- **Uvicorn:** ASGI server.

## Features

The API supports the following operations:

| Method | Endpoint | Description |
|---|---|---|
| POST | `/bandas/` | Create a new band. |
| GET | `/bandas/` | Retrieve all bands. |
| GET | `/bandas/{banda_id}` | Retrieve a band by its ID. |
| PATCH | `/bandas/{banda_id}` | Update an existing band's information. |
| DELETE | `/bandas/{banda_id}` | Delete a band. |

### Band attributes

Each record contains the following fields:

- `id`: Unique identifier.
- `nombre`: Band name.
- `genero`: Music genre.
- `pais`: Country of origin.

The endpoint for retrieving all bands supports pagination through the `offset` and `limit` parameters.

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

Activate the virtual environment:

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

Create a `.env` file in the project's root directory:

```env
DATABASE_URL=mysql+pymysql://username:password@localhost:3306/metal_bands
```

Replace the connection details with your own database credentials. The database must be created beforehand.

**Important:** Do not commit your `.env` file or expose database credentials in the repository.

### 5. Run the API

If your main Python file is named `main.py`, start the server with:

```bash
uvicorn main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```

## Interactive Documentation

FastAPI automatically generates interactive API documentation.

Once the application is running, access:

- **Swagger UI:** http://127.0.0.1:8000/docs
- **ReDoc:** http://127.0.0.1:8000/redoc

## Example Request

### Create a band

**POST** `/bandas/`

```json
{
  "nombre": "Metallica",
  "genero": "Heavy Metal",
  "pais": "United States"
}
```

### Retrieve all bands

**GET** `/bandas/`

Pagination example:

```text
/bandas/?offset=0&limit=10
```

## Author

**Enzo Saba**

Computer Science Student at Universidad de la República (Udelar).

- GitHub: [@EnzoSaba81](https://github.com/EnzoSaba81)
