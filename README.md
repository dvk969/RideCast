# RideCast – ML-Based Ride Request Forecasting
Data File Link: https://drive.google.com/file/d/17Wkljr22Su5zYd8CDmYcCaE0OjZtRxC-/view?usp=sharing


Business Problem

Ride-sharing platforms often face challenges in fulfilling user ride requests due to poor demand forecasting and inefficient driver allocation. When ride demand spikes in specific locations and time windows, insufficient driver availability leads to canceled or unfulfilled rides.

Goal

The objective of this project is to predict the number of ride requests (demand forecast) for a particular latitude–longitude region during a future time window.
This forecasting system helps optimize driver distribution and improve operational efficiency.

Data Description

The dataset contains historical ride request information including booking time and geographic pickup/drop locations.

Data Fields

number – Unique identifier for each user

ts – DateTime of ride booking (IST)

pick_lat – Pickup latitude

pick_lng – Pickup longitude

drop_lat – Drop latitude

drop_lng – Drop longitude

Defining a Valid Ride Request

To ensure data quality and avoid fraudulent or duplicate requests, the following rules are applied:

If a user makes multiple bookings from the same latitude and longitude within 1 hour, count only one ride request.

If bookings occur within 8 minutes of the previous booking, count only one request regardless of location.

If the geodesic distance between pickup and drop locations is less than 50 meters, classify the request as a fraud ride request.

Any ride where pickup or drop coordinates fall outside the India bounding box
['6.2325274', '35.6745457', '68.1113787', '97.395561']
is considered a system error.

Karnataka is the primary service region. Ride requests outside Karnataka with pickup–drop distance greater than 500 km are excluded.
Karnataka bounding box:
['11.5945587', '18.4767308','74.0543908', '78.588083']

Prediction Task

After developing the forecasting model, a prediction pipeline is built for deployment.

To evaluate the model:

Cleaned ride request data from 2021-03-26 is provided.

The system must predict the initial hours of ride demand for 2021-03-27.

The RideCast model analyzes historical booking patterns, location data, and time-based features to forecast future ride demand accurately.
