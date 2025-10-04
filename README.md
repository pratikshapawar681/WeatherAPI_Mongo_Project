# WeatherAPI_Mongo_Project

This project fetches live weather data for a city using the OpenWeather API and stores it in MongoDB (`sales_weatherinfo_db` → `weather` collection). 

## Requirements
- Python 3.x
- Packages: requests, pymongo, pandas
- MongoDB (local or Atlas)
- OpenWeather API key

## How to Run
1. Install packages: `pip install requests pymongo pandas`
2. Update `API_KEY` and `CITY` in `weather_to_mongo.py`
3. Run: `python weather_to_mongo.py`
4. Check stored data in MongoDB Compass
