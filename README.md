# 🌦️ Weather Forecast Web App

A simple and interactive weather forecasting web application built using
**Python**, **Streamlit**, and the **OpenWeather API**.

------------------------------------------------------------------------

## 🚀 Features

-   Search weather by city name\
-   Select forecast duration (1--5 days)\
-   View interactive temperature charts\
-   Display sky conditions (Clear, Clouds, Rain, Snow)\
-   Clean and user-friendly interface

------------------------------------------------------------------------

## 🛠️ Tech Stack

-   Python\
-   Streamlit\
-   Plotly\
-   OpenWeather API\
-   Requests

------------------------------------------------------------------------

## 📁 Project Structure

    weather-forecast-app/
    │
    ├── main.py
    ├── backend.py
    ├── images/
    └── README.md

------------------------------------------------------------------------

## ⚙️ Installation & Setup

### 1. Clone the Repository

``` bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Install Dependencies

``` bash
pip install streamlit plotly requests
```

### 3. Setup API Key

Get your API key from https://openweathermap.org/api and update in
`backend.py`:

``` python
API_KEY = "your_api_key_here"
```

### 4. Run the App

``` bash
streamlit run main.py
```

------------------------------------------------------------------------

## 📊 How It Works

-   backend.py fetches weather data\
-   main.py builds the UI\
-   Plotly visualizes temperature\
-   Icons show sky conditions

------------------------------------------------------------------------

## 🎯 Use Case

Ideal for beginners learning:

-   API integration\
-   Streamlit apps\
-   Data visualization


------------------------------------------------------------------------

## 📌 Future Improvements

-   Add humidity & wind speed\
-   Improve UI\
-   Add location detection

------------------------------------------------------------------------

## 👨‍💻 Author

Anish Kumar

------------------------------------------------------------------------

## 📄 License

MIT License
