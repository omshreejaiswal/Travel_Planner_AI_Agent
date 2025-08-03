# Travel_Planner_AI_Agent

| Column Name             | Data Type       | Description                                                           |
| ----------------------- | --------------- | --------------------------------------------------------------------- |
| user_id                 | Integer         | Unique identifier for the user (e.g., 10001, 10002)                   |
| origin_city             | Categorical     | User’s starting city (e.g., Mumbai, Delhi, Chennai)                   |
| destination_city        | Categorical     | Travel destination city (e.g., Manali, Goa, Jaipur)                   |
| travel_mode             | Categorical     | Mode of travel (`Train`, `Flight`, `Bus`, `Car`)                      |
| transport_provider      | Categorical     | Name of airline/train/bus (e.g., IRCTC, Indigo, Vistara, RedBus)      |
| departure_date          | Date            | Planned start date of the trip                                        |
| return_date             | Date            | Planned return date                                                   |
| travel_duration_days    | Integer         | Trip length in days                                                   |
| hotel_name              | Categorical     | Name of the suggested hotel at destination                            |
| hotel_rating            | Float (1.0–5.0) | Hotel rating (e.g., 3.8, 4.5)                                         |
| restaurant_name         | Categorical     | Popular restaurant near the hotel                                     |
| famous_food             | Categorical     | Must-try local dish (e.g., Biryani, Thukpa)                           |
| total_budget_estimate   | Integer         | Full estimated budget (in ₹)                                          |
| weather_condition       | Categorical     | Expected weather (`Sunny`, `Rainy`, `Snowy`, `Cloudy`)                |
| average_temperature     | Float (°C)      | Avg. temperature at destination during travel                         |
| event_festival          | Categorical     | Event/Festival during that time (e.g., Holi, Christmas)               |
| event_date              | Date            | Date of the event/festival (can be null if none)                      |
| top_attraction          | Categorical     | Most famous place in the city (e.g., Red Fort, Baga Beach)            |
| user_preference_tags    | List of Tags    | Personal interests (`adventure`, `relaxing`, `heritage`, etc.)        |
| is_favorite             | Boolean         | Whether this plan is marked as favorite (target column: `True/False`) |
