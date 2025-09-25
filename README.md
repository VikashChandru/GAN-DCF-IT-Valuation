# GAN-DCF-IT-Valuation
GAN-Based Valuation of Indian IT Sector Stocks
This project applies Generative Adversarial Networks (GANs) to generate synthetic return data for leading Indian IT companies and performs a basic Discounted Cash Flow (DCF) valuation based on the simulated data.
________________________________________
Overview
•	Historical stock data is collected using the yfinance API.
•	Daily returns are calculated and normalized.
•	A GAN model is trained to learn the return distribution.
•	Synthetic return data is generated and converted to price estimates.
•	A DCF model is applied to estimate intrinsic value.
•	NPVs for each company are compared through a bar chart.
________________________________________
Technologies Used
•	Python
•	TensorFlow
•	yfinance
•	NumPy, Pandas, Matplotlib
________________________________________
How to Use
1.	Ensure all required packages are installed:
2.	pip install yfinance pandas numpy matplotlib tensorflow
3.	Run the Python script or notebook.
4.	The script will output:
o	GAN training progress
o	Synthetic data samples
o	NPV results and sensitivity analysis
o	A comparison chart of NPVs
________________________________________
Disclaimer
This project is for educational and research purposes only. The financial assumptions are simplified and may not reflect real-world conditions.
