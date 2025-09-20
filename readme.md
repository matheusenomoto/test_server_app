# Test Server App

[![Python](https://img.shields.io/badge/python-3.12-blue)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/flask-4.3.2-lightgrey)](https://flask.palletsprojects.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A simple **Flask web server** project with Docker support, perfect for testing or as a base for APIs.  
It exposes two main routes:

- `/` — Returns a greeting message.
- `/health` — Returns the server health status.



## Technologies

- Python 3.12
- Flask
- Docker (optional, for containerization)



## Project Structure


```sh
test_server_app/
│
├── app.py          # Main Flask application
├── requirements.txt # Python dependencies
└── Dockerfile      # Dockerfile for containerization
```

## API Routes

| Method | Route     | Description                     | Example Response |
|--------|-----------|---------------------------------|-----------------|
| GET    | `/`       | Greeting message                | `{ "message": "Hello from Flask!" }` |
| GET    | `/health` | Server health check             | `{ "status": "ok" }` |


## Running Locally

1. Clone the repository:
    ```sh
    git clone https://github.com/matheusenomoto/test_server_app.git
    cd test_server_app
    ```

2. Create a virtual environment and activate it:

    ```sh
    python -m venv venv
    source venv/bin/activate   # Linux/macOS
    venv\Scripts\activate      # Windows
    ```

3. Install dependencies:
    ```sh
    pip install -r requirements.txt
    ```

4. Start the server:

    ```sh
    python app.py
    ```

The server will be available at `http://localhost:5000`.


## Running with Docker

1. Build the Docker image:

```sh
docker build -t test-server-app .
```

2. Run the container:

```sh
docker run -d \
--name test_server_app \
-p 5000:5000 \
--restart unless-stopped \
test_server_app
```

The server will be available at `http://localhost:5000`.

## Testing the API

You can test the routes using `curl`:

```sh
curl http://localhost:5000/
curl http://localhost:5000/health
```

Or use **Postman** / **Insomnia** to send GET requests to the above routes.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## Contact

Matheus Enomoto
GitHub: [github.com/matheusenomoto](https://github.com/matheusenomoto)
