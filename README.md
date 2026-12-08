Residential electricity demand forecasting through recurring routines, structural dynamics and historical analogues

1.Research focus and evidence base
A household's demand for the subsequent day is not governed by a solitary, repetitive trend. The same time on the clock can represent different tasks, but abrupt alterations in device utilization generate unpredictable surges. This study examines which form of temporal memory most effectively predicts the following 24 hours: the repetition of previous routines, statistical parameters, similarity to historical demand trends, adaptive aggregations, or established temporal awareness. A collective of eleven models is evaluated via a common temporal analysis. Residential statistical and educational forecasting provides a relevant methodological framework (Imam et al., 2026), even though net load and active power represent separate goals.
2.From minute records to reliable hourly observations
The UCI Individual Household Electric Power Consumption dataset (UCI Machine Learning Repository, n.d.) contains 2,075,259 records at minute intervals, covering the period from December 16, 2006, at 17:24:00 to November 26, 2010, at 21:02:00. The date and time were consolidated into a unified chronological record, lacking any missing timestamps. All seven quantitative variables exhibited 25,979 missing data (1.252%). Hourly averages of Global_active_power (kW) and additional metrics were computed solely for complete hours that included at least 45 valid minutes. Two boundary hours were removed; forward filling produced 436 hours and 3052 measurements without include prospective data. The resulting 34,587 hourly observations displayed no missing data. All 336 examination objectives were genuinely overseen.
3.Demand signatures are context-dependent

Figures 1–2. Monthly demand distributions and weekday–weekend demand clock

Among 33,815 documented training hours, the mean was 1.091 kW, the median was at 0.8 kW, and the standard deviation measured 0.898 kW. December had the highest monthly median. Demand on weekdays peaked at 07:00 (1.816 kW), whereas on weekends, it reached its maximum at 19:00 (1.992 kW). This alteration signifies that a singular daily structure is insufficient; situating the calendar may aid in identifying similar demand trends. It does not specify precise behavior of devices or residents.
4.Separating repeating structure from persistence
MSTL decomposition was applied to 2,016 hours of training data encompassing 24- and 168-hour periods. This aligns with the rationale of extracting interpretable load structure (Liu et al., 2025), although in this case, MSTL functions as an exploratory diagnostic instead of a neural forecaster targeting certain components. Daily strength (0.3866) exceeded weekly strength (0.0664) and trend strength (0.1023). The remaining standard deviation was quantified as 0.5670 kW. The window consisted of 136 reconstructed data points, hence persistent gaps may distort the calculated components.


Figure 3. Latent trend and signed daily and weekly seasonal contributions
Stationarity: evidence rather than assumption
Transformation	ADF statistic	ADF p	KPSS statistic	KPSS p	Decision
Original	-18.1827	0.0	1.2533	0.01	Inconclusive
First difference	-67.8921	0.0	0.0208	0.10	Stationary
Daily difference	-49.1433	0.0	0.0090	0.10	Stationary
Combined difference	-54.4561	0.0	0.0344	0.10	Stationary
Table 1. Joint ADF and KPSS Stationarity Assessment Across Temporal Transformations
The ADF test rejects the unit-root hypothesis for the initial series, whereas the KPSS test negates level stationarity, indicating conflicting statistical results. All three differencing transformations satisfy the unified stationarity criterion, advocating for the investigation of differencing rather than its automatic application. The ACF coefficients at 1, 24, and 168 hours are 0.7162, 0.4368, and 0.4521, respectively, demonstrating the existence of short-term temporal dependence alongside cyclical daily and weekly consumption patterns.

Figure 4. ACF and PACF persistence profiles with approximate significance bands
5.Forecasting protocol and statistical memory
The time segmentation designates the final 14 days (336 hours), yielding 34,251 training examples. At 14 origins, each model produces a unique 24-hour prediction before the next block becomes accessible. 
Benchmarks leverage an expanding historical dataset; statistical states are updated after each block, regression models retain fixed training parameters, and TiRex adopts a rolling context. RMSE highlights substantial variances; MAE measures total deviation; sMAPE expresses proportional error; MASE adjusts MAE concerning training-specific 24-hour seasonal fluctuations.
Benchmark evidence and AIC selection
Mean calculates the average value, Naive replicates the most recent observation, daily and weekly seasonal naive methods pertain to historical hours, and Drift extends the previous trend. The Weekly Seasonal Naive exhibits the lowest RMSE of 0.8275, outperforming the Daily Seasonal Naive at 0.8953 and the Naive method at 1.3465. Weekly coordination maintains the distinctive practices linked to each day, but daily repetition neglects to acknowledge, even though the daily aspect is more apparent during the condensed MSTL timeframe. 

All 147 non-seasonal permutations of p and q, ranging from 0 to 6, and d from 0 to 2, were executed throughout the concluding 672 training hours. Ninety of these converged, whereas fifty-seven did not. The AIC for the ARIMA(2,0,5) model was recorded as 1172.740. Eight seasonal models were assessed during period 24; the chosen SARIMA(2,0,5)(1,0,0)24 attained a score of 1149.576. The candidate exhibiting an AIC of 1142.493 was omitted due to lack of convergence. The organized search systems incur expenses yet do not signify a worldwide collaborative seasonal investigation. The selected zero differencing orders tackle the contradictory stationarity indicators by empirical fitting instead than presuming that differencing is invariably advantageous. 

SARIMAX includes seven components: reactive power with a 24-hour lag, voltage, current, along with daily and weekly sine and cosine factors. UCM denotes a localized structure that integrates deterministic daily and weekly harmonics with an AR(1) element. All three modified models reached convergence.


Figure 5. Standardised innovation autocorrelation and empirical distribution against a normal reference.
Model	Ljung–Box p (24)	p (48)	95% coverage (%)	Width (kW)
SARIMA	0.1830	0.6225	96.1310	3.1008
SARIMAX	0.0897	0.5383	96.4286	2.9879
UCM	0.0000	0.0022	96.4286	3.0620
Table 2. Statistical diagnostics and empirical test interval coverage
SARIMAX enhances SARIMA, attaining a weekly standard with an RMSE of 0.7269, indicating a 12.1525% improvement over the baseline, while its reduced interval maintains above 95% coverage. The Ljung-Box tests fail to dismiss the hypothesis of residual independence at the designated lags for SARIMA or SARIMAX; however, UCM demonstrates dependence. These diagnostics reveal a lack of model-specific degrees-of-freedom adjustments and do not demonstrate comprehensive model adequacy.
6.Learning which historical observations matter
Seventeen variables encompass five demand lags (24, 48, 72, 168, and 336 hours), rolling averages and standard deviations for 24 and 168 hours, five cyclical/calendar characteristics, and three postponed electrical measurements. Following the removal of incomplete attributes and the reconstruction of targets, 33,479 training samples remain. KNN utilizes normalization and distance-weighted averaging across 24 neighboring points. This illustrates the historical similarity concept analyzed by Al-Qahtani and Crone (2013). AdaBoost utilizes 40 regression trees, each with a depth of four, and a learning rate set at 0.1. Jia et al. (2025) promotes the use of ensemble forecasting in energy applications; however, voting ensembles and the demand for electric car charging diverge from this adaptive home model.

Figures 6–7. Feature-Group Ablation and TiRex Probabilistic Household Electricity Demand Forecasting.
Feature group	Features	KNN RMSE	AdaBoost RMSE
Lags	5	0.6483	0.6555
+ Rolling	9	0.6528	0.6575
+ Calendar	14	0.6326	0.6553
+ Measurements	17	0.6148	0.6527
Table 3. Feature-Group Ablation and Predictive Performance of KNN and AdaBoost Regression Models
The exclusive application of rolling statistics slightly undermines both models, consistent with the idea of reducing informative fluctuations or introducing unnecessary distances. Calendar encoding produces the most substantial consecutive RMSE improvement for KNN, while the addition of measured variables further enhances both methods. Lagged intensity, voltage, and reactive power can proficiently define electrical operating conditions; yet, the hierarchical structure can not differentiate their individual causal effects. AdaBoost has slight fluctuations across stages, suggesting a reduced incremental benefit within its existing structure. Predefined comprehensive configurations were employed, instead than being selected based on testing results.
Transferable memory without household-specific training
TiRex is evaluated in a zero-shot approach employing 2,048 historical hours for every source and indigenous quantile predictions on CUDA. Mirsahi et al. (2026) contrasts TiRex with conventional techniques through rolling-origin assessment in production demand, advocating for the comparative framework rather than utilizing its results for this household. TiRex achieves a Root Mean Square Error (RMSE) of 0.6265 and a Mean Absolute Error (MAE) of 0.4167. It outperforms all standards and statistical frameworks regarding RMSE and even surpasses AdaBoost; nevertheless, it does not surpass KNN. Its reduced absolute error and heightened RMSE relative to KNN suggest a differing error trade-off. Nominal 80% intervals produce an empirical coverage of 72.32%, signifying undercoverage despite robust point accuracy.
Information available at the forecast origin
Calendar variables are designated for all forthcoming hours; deferred demand and electricity metrics are recognized as all offsets are a minimum of 24 hours. The identification of rolling characteristics must be finalized prior to the initiation of the forecast. Employing real future Global_reactive_power, Voltage, or Global_intensity would result in a conditional forecast dependent on data not accessible at the moment of execution, rather than a genuine operational estimation. Forward filling and training-specific normalization uphold the temporal limitation.
7.Where forecast reliability is gained and lost
Rank	Model	RMSE	MAE	sMAPE (%)	MASE	Improvement (%)
1	KNN	0.6148	0.4279	38.8272	0.6673	25.7107
2	TiRex	0.6265	0.4167	37.3968	0.6497	24.2876
3	AdaBoost	0.6527	0.5008	47.0286	0.7809	21.1215
4	UCM	0.6970	0.5160	47.5806	0.8046	15.7722
5	SARIMAX	0.7269	0.5626	52.0742	0.8773	12.1525
6	SARIMA	0.7735	0.6078	56.6525	0.9477	6.5212
7	Weekly Seasonal Naive	0.8275	0.5690	46.7779	0.8873	0.0000
8	Historical Mean	0.8297	0.6684	62.2449	1.0423	-0.2643
9	Daily Seasonal Naive	0.8953	0.5765	48.7376	0.8989	-8.1929
10	Drift	1.3463	1.1404	79.2003	1.7783	-62.6981
11	Naive	1.3465	1.1406	79.2023	1.7786	-62.7201
Table 4. Comparative Forecasting Performance and Relative RMSE Improvement Across Eleven Models

Figure 8. Signed Forecast Error Distributions Across Eleven Modelling Approaches.
KNN attains the top rank in RMSE, exceeding the most resilient benchmark by 25.7107%. TiRex demonstrates superior performance in MAE (0.4167), sMAPE (37.3968), and MASE (0.6497). The error distributions demonstrate the importance of choosing appropriate measures: 
KNN shows a favorable bias of 0.0639 kW, while TiRex has an unfavorable bias of -0.1025 kW. KNN achieves the lowest peak RMSE of 1.2078 kW across 33 high-demand cases with a training limit of 2.347 kW; TiRex registers 1.3923 kW. These results confirm historical analyzes indicating that substantial demand deficits lead to increased costs. 

The RMSE for KNN lead-time increases from 0.3814 kW in the 1–6 hour interval to 0.8678 kW in the 19–24 hour span; TiRex demonstrates a similar pattern, rising from 0.4311 to 0.8762 kW. Both face challenges as the day unfolds, corresponding with the unpredictability of future demand activities. The recorded execution durations are 0.1377 seconds for KNN, 6.6256 seconds for TiRex, and 9.3667 seconds for AdaBoost. These timings are indicative rather than dictated by hardware specs; benchmark intervals were not documented.
Scope and reproducibility
The main limitations are reliance on a single residence, a short evaluation period, inferred missing observations, restricted statistical fitting durations, unclear overlap in foundational model pretraining, and the absence of calibrated KNN prediction intervals. Subsequent inquiries should expand rolling-origin validation to include diverse families and seasons, optimize hyperparameters by training-exclusive validation folds, and improve uncertainty calibration. Notwithstanding the successful conclusion of all 15 structural verification evaluations, independent execution in isolation remains crucial for guaranteeing thorough computational repeatability.
8.Deployment judgement and unobserved demand

Figure 9. Comparative Retrospective and Future 24-Hour Electricity Demand Forecasts Across Eleven Models.
The forecast for the following day spans from 2010-11-26 21:00:00 to 2010-11-27 20:00:00. KNN predicts 33.603 kWh with a peak demand of 2.755 kW at 17:00, whereas TiRex estimates 24.598 kWh with a maximum of 1.887 kW at 18:00. Weekly Seasonal Naive forecasts suggest 35.501 kWh and a peak of 5.627 kW. Each model produces future predictions that are non-negative. Retrospective analyzes reveal neglected significant peaks alongside comparatively smoother statistical and enduring forecasts; yet, future predictions remain unsubstantiated due to a lack of empirical evidence. KNN is recommended for point forecasting because of its low test RMSE, maximum RMSE, and established runtime, while offering understandable forecasts based on prior neighbors. Notwithstanding the requirement for maintained and standardized historical characteristics, the straightforward implementation of KNN enables practical usage. TiRex remains a notable choice when emphasizing absolute error and probabilistic forecasting; nonetheless, its increased complexity is not justified by the RMSE outcomes in this assessment, necessitating additional calibration of prediction intervals.
References
Al-Qahtani, F.H. and Crone, S.F. (2013) ‘Multivariate k-nearest neighbour regression for time series data — A novel algorithm for forecasting UK electricity demand’, 2013 International Joint Conference on Neural Networks (IJCNN), Dallas, TX, USA, pp. 1–8. doi: 10.1109/IJCNN.2013.6706742.
Imam, T., Sifat, A.I., Chowdhury, M.R. and Ferdaus, F. (2026) ‘Residential net-load forecasting with statistical and learning-based models’, 2026 58th North American Power Symposium (NAPS), Houghton, MI, USA, pp. 1–6. doi: 10.1109/NAPS73692.2026.11799801
