Here we will go through the normalization process used in our analysis, 
for the data in which we have information of the transactions. This is 
one of the later steps in the process, so at this point all of the data 
has been cleaned. We rescale the data for use in the machine learning 
algorithms. Having not decided on a method yet, it is good to rescale
the data now for the likely scenario of selecting a method that requires
scaling. It also provides us with a better understanding of what data 
we are working with.

Let's first examine which data needs rescaling. We have 16 binary variables, 
5 independent flags indicating amenities present, 1 flag for tax delinquency, 
3 that describe the bin for the number of units in a building, 4 describing 
the quality of the building, and 3 describing the number of stories in a 
building. These are all a simple 1-hot encoding, and do not require any further 
handling. There are 12 continuous variables, 2 of which are time related, 4 
provide square footage, 2 that provide room counts, and 4 that provide tax 
information. These will all require some form of rescaling.

Let's start with the date/time variables. For the variable indicating the day 
of the week, we can uniquely normalize this so Saturday (the least busy day 
for transactions) is -1, and Friday is 1 (the day with the most transactions). 
While ordinarily anything with periodicity should require more delicate handling, 
given the extremely large difference between the days and constant ramp up, this 
should suffice to start. The time_since_built flag, or more simply put, age of 
the home, is continuous and discreet. The distribution can be seen in Figure 1.

![Figure 1](https://github.com/markertsean/zillow/blob/master/images/Normalization/age_base.png)

While ordinarily variables with a large difference in range such as here (1-100)
would warrant taking the log of the data, doing so leaves the distribution with
a long low-value tail. We thus choose to perform a simple z-scaling of the data. 
This can be seen in Figure 2, where there is an overlaid Gaussian centered on the
data (the height of the Gaussian curve is arbitrary).

![Figure 2](https://github.com/markertsean/zillow/blob/master/images/Normalization/age_scaled.png)


The four square footage variables are for the pool, unit size, lot size, and
garage. They vary over a large range of values, so we will perform our z-scaling
on the base 10 logarithm of the values. We use a custom z-scaling function, that 
ignores far outliers in the calculation of the standard deviation to use in
the scaling. This prevents the scaled distribution from becoming skewed during the
scaling process. A good example of this is unit_sqft. We can see this in Figure 3, 
where there are some outlying points at log( unit_sqft )~0.5.

![Figure 3](https://github.com/markertsean/zillow/blob/master/images/Normalization/unit_base.png)


Examining the z-scaling function, we see the distribution winds up well centered on 
the median of the unit_sqft distribution in Figure 4.

![Figure 4](https://github.com/markertsean/zillow/blob/master/images/Normalization/unit_scaled.png)


Z-scaling is not a good option for n_bath, the number of bathrooms. The distribution is
non-normal, and has a few high value outliers requiring a logarithm to compensate
(Figure 5).

![Figure 5](https://github.com/markertsean/zillow/blob/master/images/Normalization/bath_base.png)

Instead we choose to perform a straight up normalization of the data from -1 to 1, 
visible in Figure 6.

![Figure 6](https://github.com/markertsean/zillow/blob/master/images/Normalization/bath_scaled.png)


We handle n_rooms slightly differently. This distribution follows a normal distribution,
seen in Figure 7, and we need only run a simple z-scaling onto the data.

![Figure 7](https://github.com/markertsean/zillow/blob/master/images/Normalization/room_base.png)


The final set of variables to handle is the tax variables. We saw from eariler
exploration these are extremely highly correlated. Given that, we run a PCA on the 
log of z-scaled values. In this PCA analysis, there is 83% of the information 
contained in the first principle component, and 13% in the second. These components 
can be seen in Figures 8 and 9. Collapsing these four variables to two is all we
need for 96% of the same information.

![Figure 8](https://github.com/markertsean/zillow/blob/master/images/Normalization/tax_pca_0.png)
![Figure 9](https://github.com/markertsean/zillow/blob/master/images/Normalization/tax_pca_1.png)

That completes the normalization section. It was a simple and straightforward
step.