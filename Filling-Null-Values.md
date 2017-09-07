The next step is to fill null values. Most of the data we dropped was due to the extreme amounts of missing values, and here will will fill the missing values of what remains.

We will start with the missing tax values. There is one missing value from taxvaluedollarcnt and landtaxvaluedollarcnt, six missing from taxamount, and 380 missing from stricturetaxvaluedollarcnt. Examining the missing data, we see taxvaluedollarcnt and landtaxvaluedollarcnt are missing from the same row, but all other missing values are from different rows.


Figure 1: Regression line between taxvaluedollarcnt and taxamount
![Figure 1](https://github.com/markertsean/zillow/blob/master/images/Regression/reg_taxvaluedollarcnt.png)


Examining Figure 1, we see there is a very tight relationship between taxvaluedollarcnt and and taxamount. Similarly, there is a tight relation between structuretaxvaluedollarcnt and taxamount. We use these relationships to predict the missing values, via the regression lines.

calculatedbathnbr contains 1182 missing values, but correlates fairly well with strucretaxvaluedollarcnt. Over 80% of the values fall within 1-3 bathrooms, and there is < 1% missing values. Since there are half baths, the simple way of filling this in is to round the regression to twice the number of baths to the nearest integer, as seen in Figure 12.


Figure 2: Regression for calculatedbathnbr
![Figure 2](https://github.com/markertsean/zillow/blob/master/images/Regression/reg_calculatedbathnbr.png)


To fill the 32,000 missing values in unit_sqft, we will a simple multivariate regression. Two values that correlate pretty well are n_bath and structuretaxvaluedollarcnt (Figures 3 and 4), and we use that regression to fill these values.


Figure 3: log of unit_sqft vs log of structuretaxvaluedollarcnt 
![Figure 3](https://github.com/markertsean/zillow/blob/master/images/Regression/reg_unit_sqft2.png)



Figure 4: log of unit_sqft vs number of baths in the unit
![Figure 4](https://github.com/markertsean/zillow/blob/master/images/Regression/reg_unit_sqft.png)


Finally, nearly half of the values for roomcnt are 0. Most homes and apartments have more than one room, so it's more likely these values are just missing. It's easy to reason that the number of bathrooms can be easily tied to the number of bathrooms, as well as square footage of the interior. We perform another multivariate regression using the calculatedbathnbr, and unit_sqft. Figure 15 shows the difference in the number of total rooms and number of bathrooms for the dataset with complete values. We compare this to Figure 16, which overlaps the regressed data in red, and shows good overlap.


Figure 5: The differential between rooms and bathrooms, complete data 

![Figure 5](https://github.com/markertsean/zillow/blob/master/images/Regression/room_bath_diff.png)


Figure 6: The differential between rooms and bathrooms, regressed data

![Figure 6](https://github.com/markertsean/zillow/blob/master/images/Regression/room_bath_diff_interp.png)