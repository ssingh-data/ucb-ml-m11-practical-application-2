# What Drives the Price of a Used Car?

Required Assignment 11.1.

**Full analysis:** [car_price_analysis.ipynb](car_price_analysis.ipynb)

## About the project

A used car dealership wants to know what makes a car more or less expensive, so it can stock the cars customers value and set the right price.

This project looks at 301,270 used car listings from across the US (after cleaning) to find which details of a car push the price up and which push it down. The data is a sample of a Kaggle dataset of used car listings, provided by the course. I treated this as a regression problem: build models that predict the price of a car from its details, then use the models to explain the price.

## Summary

- **Age matters most** - a typical car loses about 44% of its value in the first 5 years. After that it loses value more slowly.
- **Mileage lowers the price steadily** - every 10,000 miles takes off about 3%.
- **Condition and title history matter a lot** - a car in fair condition sells for about half the price of the same car in excellent condition. A salvage, rebuilt or missing title takes off 22% to 32%.
- **Trucks, pickups and off-road vehicles sell for more** - about 20% to 30% more than SUVs. Sedans and hatchbacks sell for 11% to 15% less.
- **The model is a good first price check** - for half of the cars it is within 2,844 dollars (about 20%) of the real price.

![Features that raise or lower price most](images/price_drivers.png)

## The data and how I cleaned it

The data had 426,880 listings and 18 columns. I found these problems:

- **Bad prices** - 32,895 cars listed at a price of 0, and a highest price of 3.7 billion dollars. I kept prices between 1,000 and 100,000 dollars.
- **Duplicates** - 56,202 listings were the same car posted more than once. I removed them.
- **Missing values** - `size` was 72% missing, `cylinders` 42% and `condition` 41%. I dropped `size` and filled the other text columns with "unknown", so I kept those rows.
- **Unrealistic values** - odometer readings up to 10 million miles and model years back to 1900. I kept cars from 1990 onward with 1 to 300,000 miles.
- **Age instead of year** - I replaced `year` with `age`: the age of the car when it was listed (2022 minus the model year, because 2022 is the newest year in the data).

After cleaning, 301,270 listings were left (71%).

## How I built the models

- I used 80% of the data to train the models and held back 20% as a test set the models never see.
- I prepared the data the same way for every model, inside a pipeline. Text columns are one-hot encoded. `age` and `odometer` get squared terms, because a car loses value fast in its first years and slower later, and then they are scaled.
- I predicted log(price) instead of price, because prices are skewed (many cheap cars, a few expensive ones). The predictions are converted back to dollars.
- I compared a baseline (the median price for every car) with Linear Regression, Ridge and Lasso. I tuned Ridge and Lasso with GridSearchCV and 5-fold cross-validation.
- **My main measure is Mean Absolute Error (MAE) in dollars**, because a dealer can understand it: "on average the model is off by X dollars". I also show R².

| Model | MAE (dollars) | R² |
| --- | --- | --- |
| Baseline (median price) | 11,186 | -0.045 |
| Linear Regression | 4,771 | 0.718 |
| Ridge (alpha = 100) | **4,763** | **0.721** |
| Lasso (alpha = 0.0001) | 4,767 | 0.719 |

All three models are about equally good, and they cut the baseline error by more than half. I used Ridge to explain the price drivers.

## What drives the price

**Raise the price:**

- Newer cars - a typical car is predicted at about 39,500 dollars when new, 22,200 at 5 years and 13,800 at 10 years
- Low mileage - the same car drops from about 21,300 dollars at 0 miles to 15,800 at 100,000 miles
- Off-road vehicles (+29%), trucks (+20%) and pickups (+19%), compared with SUVs
- Premium brands - Porsche (+66%), Tesla (+47%) and Lexus (+28%)
- Diesel engines and bigger engines - most diesel vehicles are heavy-duty trucks

**Lower the price:**

- Fair condition - about 47% below excellent condition
- A salvage, rebuilt or missing title - 22% to 32% below a clean title
- Sedans and hatchbacks - 11% to 15% below SUVs
- 4-cylinder engines - about 36% below 10-cylinder engines

![Predicted price by age and mileage](images/price_by_age_and_mileage.png)

## How good is the model?

- For half of the cars, the model is within 2,844 dollars (about 20%) of the real price.
- The cross-validation MAE (4,734 dollars) is very close to the test MAE (4,763 dollars), so I expect similar accuracy on new listings.
- It works best for cars between 5,000 and 40,000 dollars (median error 18% to 19%). That is the core of a typical used car lot.
- It is weakest for cars under 5,000 dollars (median error 43%) and over 40,000 dollars (24%). Cheap cars often have problems the listing doesn't describe, and expensive cars depend on trim and options that aren't in the data.
- The drivers make business sense - newer cars, low mileage, good condition, clean titles and trucks all sell for more, as a dealer would expect.

![Predicted vs actual price, and error by price band](images/model_errors.png)

## Recommendations

- **Stock newer cars with low mileage** - I think cars 3 to 6 years old are a good choice: they have already lost most of their early value, and they still sell for a good price.
- **Stock more trucks, pickups and off-road vehicles** - buyers pay more for them.
- **Pay less for cars with a salvage, rebuilt or missing title**, or don't buy them - they sell for much less.
- **Check the condition before buying** - excellent and fair condition can be about half the price apart.
- **Use the model as a first price check, not the final price** - I would price cars under 5,000 or over 40,000 dollars by hand.

## Next steps

- **Retrain on current listings** - these prices are from around 2021–2022, and used car prices have changed since then.
- **Add more details about each car** - trim level, options and accident history are not in the data, and they explain much of the remaining error.
- **Use actual sale prices** instead of asking prices, if the dealership has them.
- **Compare prices by state** to see where it is better to buy and where to sell.

## Repository contents

| File / folder | What it is |
| --- | --- |
| `car_price_analysis.ipynb` | Jupyter notebook with the full analysis |
| `data/vehicles.zip` | Used car listings (zipped CSV; pandas reads it directly, no need to unzip) |
| `images/` | Charts used in this README, and images used in the notebook |
