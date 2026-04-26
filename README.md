# California House Price Prediction

A full-stack machine learning application that predicts California house prices using a trained regression model, served via a Flask REST API, containerised with Docker, and deployed with a CI/CD pipeline using GitHub Actions and Heroku.

---

## Live Demo

The application exposes two ways to interact with it:

- **Web UI** — fill in house features through a form and get an instant price prediction
- **REST API** — send a JSON payload to `/predict_api` and receive a numeric prediction programmatically

---

## Project Highlights

- Trained a regression model on the California Housing dataset and serialised it with pickle
- Built a **Flask REST API** with separate endpoints for web form input (`/predict`) and JSON requests (`/predict_api`)
- Applied **StandardScaler** for feature scaling, saved alongside the model to ensure consistent preprocessing at inference time
- **Dockerised** the application using Python 3.11, with **Gunicorn (4 workers)** as the production WSGI server
- Configured **Heroku deployment** via `Procfile` for one-click cloud hosting
- Set up a **GitHub Actions CI/CD pipeline** (`.github/workflows/`) to automate testing and deployment on every push

---

## Tech Stack

| Layer | Technology |
|---|---|
| ML Model | scikit-learn |
| Data Processing | pandas, numpy |
| Visualisation | matplotlib |
| Web Framework | Flask |
| Production Server | Gunicorn |
| Containerisation | Docker |
| CI/CD | GitHub Actions |
| Deployment | Heroku |

---

## Project Structure

```
californiahousepricing/
├── .github/
│   └── workflows/          # GitHub Actions CI/CD pipeline
├── templates/
│   └── home.html           # Web UI frontend
├── Notebook.ipynb          # EDA, model training, and evaluation
├── app.py                  # Flask application — web UI + REST API endpoints
├── model.pkl               # Trained regression model
├── scaling.pkl             # Fitted StandardScaler
├── requirements.txt        # Python dependencies
├── Dockerfile              # Container build instructions
├── Procfile                # Heroku process configuration
└── README.md
```

---

## API Reference

### `POST /predict`

Accepts form data from the web UI and returns a rendered page with the predicted price.

### `POST /predict_api`

Accepts a JSON body and returns a raw numeric prediction.

**Request**
```json
{
  "data": {
    "MedInc": 8.3252,
    "HouseAge": 41.0,
    "AveRooms": 6.984,
    "AveBedrms": 1.024,
    "Population": 322.0,
    "AveOccup": 2.555,
    "Latitude": 37.88,
    "Longitude": -122.23
  }
}
```

**Response**
```json
4.526
```

---

## Running Locally

### Option 1 — Python (standard)

```bash
# Clone the repo
git clone https://github.com/gandharvk422/californiahousepricing.git
cd californiahousepricing

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the Flask dev server
python app.py
```

Open `http://localhost:5000` in your browser.

### Option 2 — Docker

```bash
# Build the image
docker build -t california-house-pricing .

# Run the container
docker run -e PORT=5000 -p 5000:5000 california-house-pricing
```

Open `http://localhost:5000` in your browser.

---

## CI/CD Pipeline

Every push to `main` triggers the GitHub Actions workflow which automates the build and deployment process to Heroku. The pipeline ensures the application is always in a deployable state without any manual steps.

---

## Dataset

The [California Housing dataset](https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset) contains data drawn from the 1990 California census. Each record represents a block group (the smallest geographical unit for which the US Census Bureau publishes sample data).

**Features used for prediction:**

| Feature | Description |
|---|---|
| `MedInc` | Median income in the block group |
| `HouseAge` | Median house age in the block group |
| `AveRooms` | Average number of rooms per household |
| `AveBedrms` | Average number of bedrooms per household |
| `Population` | Block group population |
| `AveOccup` | Average number of household members |
| `Latitude` | Block group latitude |
| `Longitude` | Block group longitude |

**Target:** Median house value in hundreds of thousands of dollars.

---

## Author

Developed by **Gandharv Kulkarni**
