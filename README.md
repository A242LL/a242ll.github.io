# Credit Card Churn Prediction | توقّع إلغاء البطاقات الائتمانية

Live site: https://a242ll.github.io

A data science project that predicts which credit card customers will cancel, so a bank's retention team can call them before they leave.

- Data: [Credit Card Customers (BankChurners)](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers), 10,127 customers, 16% cancelled
- First model: Random Forest, caught 239 of the 325 customers who cancelled in the test set
- Final model: LightGBM without the bank-contacts column, caught 291 of 325 (recall 89.5%, precision 90.9%, accuracy 96.9%)
- Notebook: [Google Colab](https://colab.research.google.com/drive/1CL2wTRNt0Sqs5IyHWJYL0s220X2OiRNx)

The site tells the project as a scroll story in Arabic and English, with a 3D card, a risk meter, and the final model running in the browser (`model.json`).

Abdalla Gamal Elkasrawy · [LinkedIn](https://www.linkedin.com/in/abdalla-g-a-elkasrawy-347946419)
