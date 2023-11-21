Procedure:
========
1. Run `examineData.py` to determine whether certain conditions hold:
    
   1. If one variant of a predictor (say the variant `tave5` in the predictor `tave`) is null, can we say that the other variants are also null?
   2. If (1) holds, then if one type of climate variable (say tave or `vpdave` or precip) is null, are all the other types of variables also null?

        * If these conditions do not hold, then the R model prediction code is in need of manipulation.
        * Fortunately, these conditions do hold for the three crops Potato, Tomato and Sweetcorn.
 

2. Run `showTrend.py` with both a linear and quadratic trend. Assess which trend is better and call the favored trend `t`.
3. Run `preprocessData.py` with this trend `t` to obtain the csv file with preprocessed data.
4. Run `showKnots.py`
    * Assess whether lowess curves for variants in a predictor are linear or quadratic. 
        If it happens that `vpdave5` and `vpdave6` display a quadratic trend
        and `vpdave7`, `vpdave8`, `vpdave9` display a linear trend, claim that `vpdave` generally
        displays a linear trend. More generally, identify the trend that any predictor
        follows based on what the majority of its variants follow.
        ```
        If `vpdave5`, `vpdave6`, `vpdave7` display linear trends, 
        but `vpdave8` and `vpdave9` display quadratic trends,
        then we assume that all vpd variables follow a linear trend
        ```
    * Why do we this? Even though we will consider both quadratic and linear configurations
    when choosing models, we wish to examine whether the better configuration (between
    a quadratic and linear model) is consistent with the better model that we predict using lowess.
5. Run `crop_model_inR.R`:

    * Choose each predictor, one at a time, from `tave`, `precip`, `vpdave`:
        * For this given predictor, call the favored trend determined in the step above `t`.
        * Run `crop_model_inR.R`, exhaustively, on all 16 combinations that can be obtained
            by looking at combinations of 3 out of 5 variants, 4 out of 5 variants and
            then 5 out of 5 variants (these combinations should all respect* the trend `t`) of a particular predictor.
            Whatever combination yields the best leave one out combination (the lowest
            RMSE) will be the combination that we use whenever we make models that
            involve the particular predictor.

        * What do we mean by respect the trend `t`:
          By way of example, suppose that we intend to test the configuration using
          the variants `tave5`, `tave6` and `tave7`. Then if the trend is linear, the
          model configuration will be `yield_ana ~ tave5 + tave6 + tave7`. If the 
          trend is quadratic, then the model configuration will be
                  `yield_ana ~ tave5 + I(tave5^2) + tave6 + I(tave6^2) + tave7 + I(tave7^2)`

	*   Use `printStats.py` to determine which combination yields the lowest RMSE. Call this
	    combination (aka the subset of 5 variants from May to September that we use) the
	    month coverage for a particular predictor.

	
	* Run `crop_model_inR.R` on all 16 combinations of the three predictor combinations Yan
	desired we test: VPDAVE + PRECIP, TAVE + PRECIP, VPDAVE + TAVE + PRECIP (16 is obtained
	by allowing for, in any predictor combination, a predictor to be linear or quadratic).
	Use the month coverage that we determined in the previous step.

        * Move the dataframe containing the prediction results to a folder `entitled predictionResultFrames` (make it if it doesn't exist) in the `dataFiles` directory (accessible from the main directory). Then run `makeScatter_predictedActual.py` to make scatter plots for the 16 models just tested.
	These scatter plots plot actual yield against predicted yield. Consider changing the
	range of each scatter plot. Search up 'Change the range' to see where this can be done.


