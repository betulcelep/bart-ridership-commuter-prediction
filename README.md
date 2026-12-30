# BART Ridership and Commuter Prediction

How many people travel between any two stations on a weekday morning? This project uses 13.3 million hourly station-to-station records from **BART**, the rail system of the San Francisco Bay Area (January 2016 to May 2017), from the [BART Ridership dataset](https://www.kaggle.com/datasets/saulfuh/bart-ridership) on Kaggle.

## Questions
- **A. How far apart are the stations?** Straight-line distances between every pair of stations, calculated from their coordinates with the Haversine formula. The closest are Embarcadero and Montgomery St. (0.5 km), the farthest Millbrae and Pittsburg/Bay Point (60.6 km).
- **B. Can the number of commuters between two stations be predicted?** Commuters are defined as weekday passengers between 6:00 and 10:00. The target is the average number per morning in 2017 for 1,980 station pairs.

## Approach
- **Inputs:** distance, coordinates of both stations, and how busy each station was on weekday mornings in 2016.
- **Models:** five machine learning models and a Keras neural network, trained on the log-transformed target and tested on 20% of the station pairs.

## Results
| Model | R² | RMSE | MAE (passengers) |
|---|---|---|---|
| **XGBoost** | **0.954** | **41.4** | **15.1** |
| Random Forest | 0.927 | 52.4 | 18.0 |
| Keras neural network | 0.924 | 53.6 | 19.1 |
| Decision Tree | 0.917 | 56.0 | 21.2 |
| AdaBoost | 0.539 | 131.8 | 39.6 |
| Linear Regression | 0.397 | 150.7 | 52.4 |

- In the Random Forest model, how busy the destination is matters most (importance 0.69), far more than distance (0.09).
- The busiest morning route is Dublin/Pleasanton to Embarcadero, with about 1,719 passengers per weekday.

**Limitations:** the 2017 data ends on 3 May, so seasonal changes may be missed. Warm Springs station has no 2016 data and is not in the model. Station activity in 2016 includes the passengers of the pair being predicted, which may make the results slightly better than they should be. The data shows only people who already use BART, so areas with few passengers may need better service, not less.

## Files
- `BART_Ridership_Prediction.ipynb` – full notebook with data preparation, analysis, models and conclusion

## Tools
Python · pandas · scikit-learn · XGBoost · TensorFlow / Keras · Seaborn · Google Colab

---
Part of my [data science portfolio](https://betulcelep.github.io/projects.html), completed during the *Mastering Applied Data Science with Deep Learning* programme.
