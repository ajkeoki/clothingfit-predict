# Clothing Fit Prediction on RentTheRunway

CSE 158/258 Assignment 2. Predicts whether a rented clothing item will be **small**, **fit** or **large**
for a customer, using the RentTheRunway dataset (Misra, Wan & McAuley, RecSys 2018).

## Files
- `workbook.ipynb`: all code, results and discussion
- `workbook.html`: the notebook exported as HTML (open in a browser)
- `figures/`: plots saved by the notebook

## Run it
```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace workbook.ipynb
```
The dataset is downloaded into `data/` automatically. 
A full run takes about 6 minutes on a CPU.
