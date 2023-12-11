Some ideas

1. Feature Engineering:
   * Lag 
   * Primitive datetime features extraction (day, month, hour ... etc)
   * Output of statistical models as a feature (Exponential Smoothing, ARIMA, ... etc). Essentially a stacking estimator with no features. 
   * Holidays based on the provided dates. 
   * Aggregated features: mean, median of a variable for a given period. These could also be commutative as well.
   * Including TSFresh
   * Forier Transformations

2. Component design and interface:
   * If components are to be used in Sklearn or AMLTK, they must have the Sklearn interface: fit, predict, transform ... etc. Also, when constructing a class they probably need to inherit from sklearn's BaseEstimator, TransformerMixin. 

3. Issues: 
   * Lag: when constructing lags we shift a column (probably into the future). This means some of our training data is going to end up in our testing data. The workaround for this is not to include shifting from training to test data. 


4. LSTM-Transformation 


