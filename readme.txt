Contents:
Jupyter notebook with python code implementation
features.parquet data file containing network traffic in the form of SiLK netflow
truth.parquet data file containing injected beaconing traffic, which the algorithm is trying to find
window.parquet data file describing the timing windows used, from 1 day to 21 days

Instructions:
Load the notebook and data files into your preferred environment. Install packages in cell 1, then
run all cells. Adjust the following hyper parameters as desired:
SCENARIO - Beaconing scenario to test on. v2_full is default, and includes the full array of scenarios
FALSE_ALARM_BUDGET - maximum calibration alerts per data-day, per window size
MIN_EVENTS - Minimum connections for a host-pair to be scored
CV_MAX - Coefficient of Variance gate, which cuts off any connections below for focused training
N_ESTIMATORS - Number of decision trees
MAX_SAMPLES - Samples in each tree
SEED - Random seed to be used
N_BOOT - Number of bootstrap samples for detection rate
CONTAMINATION - Expected proportion of test cases

Current Progress:
This is a full standalone implementation of an Isolation Forest algorithm that utilizes a CV-Gate
to detect suspicious network traffic across various beaconing scenarios. The repository includes
real network data with synthetic beaconing injections, intended to simulate a real network breach.
Using hyperparameters in cell one of the notebook, the algorithm is highly customizable to changing requirements. In its default operating state, it is optimized for high precision and detection rate,
allowing a team of analysts to look into a focused list of the most suspicious connections.

Clifton - Did the majority of the research, implemented data collection and overall algorithm implementation

Bonilla - Assisted with research and bug fixing, assisted in tuning the model and prepared
visual results for presentation

Wong - Worked on code implementation and bug fixes, helped load more beaconing scenarios for testing,
conducted clean-up to ensure the project was ready for presentation, wrote most of technical write-up

Documentation: Coded in collaboration with ChatGPT, and Yilmaz et al. article (cited in notebook)
provided basis for model implementation.
