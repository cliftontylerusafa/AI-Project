Contents:
Jupyter notebook with python code implementation
.parquet data file containing network traffic in the form of SiLK netflow
.parquet data file containing injected beaconing traffic, which the algorithm is trying to find

Instructions:
Install necessary python packages listed in jupyter notebook, then run all cells.

Current Progress:
This is a very basic implementation of our algorithm, most of the work so far has been research,
data collection, and feature engineering. We still need to better implement the data, possibly with
multiple beaconing scenarios, and further tune our model. Current results get up to 40% detection
rate, which is expected to improve with better data cleaning and model tuning. Testing different
beaconing scenarios could also help.

Clifton - Did the majority of the research, implemented data collection, and basic coding
implementation

Bonilla - Assisted with research, helped with bug fixing, currently looking for improvements
to be made for final product

Wong - Worked on code implementation and bug fixes, currently helping to implement more
beaconing scenario tests

Documentation: Coded in collaboration with ChatGPT, and Yilmaz et al. article (cited in notebook)
provided basis for model implementation.