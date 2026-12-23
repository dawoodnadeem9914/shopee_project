# Big Data Analytics Case Study: Shopee Malaysia

Experiments for the CCS4406 Big Data Analytics assignment, Universiti Putra Malaysia.

**Author:** Dawood Nadeem

> This project uses a third-party dataset of public Shopee Malaysia product listings. It does not use Shopee's internal data, customer records or sales transactions, and it is not connected with Shopee.

## Experiments

| Notebook | Purpose | Main result |
|---|---|---|
| [Experiment 1](experiments/experiment_1.ipynb) | Data cleaning | 20,312 rows reduced to 15,722 clean listings |
| [Experiment 2](experiments/experiment_2.ipynb) | Exploratory analysis | Discounted listings had a median of 331 to 393 favourites, against 105 without a discount |
| [Experiment 3](experiments/experiment_3.ipynb) | Predicting product popularity | Gradient boosting reached R² = 0.826 |
| [Experiment 4](experiments/experiment_4.ipynb) | Pandas vs PySpark | PySpark was 2.5 times faster on 4.7 million rows; Pandas was faster on small files |
| [Experiment 5](experiments/experiment_5.ipynb) | Three-year cost estimate | Storage design affected cost more than the processing engine |

## Selected results

### Favourites by discount level
![Median favourites by discount level](results/exp2_03_discounts.png)

### Actual and predicted favourites
![Actual and predicted favourites](results/exp3_01_actual_vs_predicted.png)

### Pandas and PySpark run time
![Pandas and PySpark run time](results/exp4_01_run_time.png)

### Estimated three-year cost
![Estimated cost](results/exp5_01_costs.png)

## Proposed architecture

This is a proposal for the assignment, not Shopee's real system.

![Proposed Big Data architecture](https://raw.githubusercontent.com/dawoodnadeem9914/shopee_project/35a86b125adc2d29494512b60cbad779e3692b71/diagrams/Figure_6_Architecture.png)

## Report diagrams

| Report figure | File |
|---|---|
| Figure 1. Data created by buyers, sellers and delivery partners | [Figure_1_Shopee_data_flow.png](diagrams/Figure_1_Shopee_data_flow.png) |
| Figure 2. Data created at each step of a phone order | [Figure_2_Customer_journey.png](diagrams/Figure_2_Customer_journey.png) |
| Figure 5. How the Five Vs affect Shopee Malaysia | [Figure_5_Five_Vs_Shopee.png](diagrams/Figure_5_Five_Vs_Shopee.png) |
| Figure 6. Proposed Big Data architecture | [Figure_6_Architecture.png](https://raw.githubusercontent.com/dawoodnadeem9914/shopee_project/35a86b125adc2d29494512b60cbad779e3692b71/diagrams/Figure_6_Architecture.png) |
| Figure 7. How data leads to business decisions | [Figure_7_Decision_chain.png](diagrams/Figure_7_Decision_chain.png) |
| Figure 8. Data cleaning workflow | [Figure_8_Data_cleaning.png](diagrams/Figure_8_Data_cleaning.png) |
| Figure 9. Model training and evaluation workflow | [Figure_9_Model_workflow.png](diagrams/Figure_9_Model_workflow.png) |
| Figure 11. Data security and privacy framework | [Figure_11_Security_privacy.png](diagrams/Figure_11_Security_privacy.png) |

Figures 3, 4 and 10 are charts in the `results` folder.

## Folders

| Folder | Contents |
|---|---|
| `experiments` | Jupyter notebooks with outputs |
| `results` | Charts, result tables and screenshots |
| `diagrams` | Architecture and workflow diagrams |

## How to run (Windows)

1. Download the [dataset from Kaggle](https://www.kaggle.com/datasets/yoongsin/shopee-sample-data). It is not stored here because it belongs to its publisher. Rename the file to `shopee_my.csv` and put it in a folder called `dataset`.
2. Set up Python:

   ```
   py -m venv .venv
   .venv\Scripts\python -m pip install pandas matplotlib scikit-learn ipykernel pyspark
   ```

3. Install Java 17, 21 or 25 for Experiment 4. The first cell of that notebook looks for Eclipse Temurin 21.
4. Run the notebooks in order, because Experiments 2 to 4 use the cleaned file from Experiment 1.

## Limitations

- `total_sold` and `total_rating` are identical in the dataset, so no claims are made about sales or revenue.
- The model depends heavily on the rating count: R² falls to 0.348 without it.
- The larger files in Experiment 4 repeat the real data, and Spark ran on one computer, not a cluster.
- Experiment 5 is an estimate based on assumptions and public cloud prices.

## Data source

Yoong Sin. (2024). *Shopee sales data Apr – May 2023* [Data set]. Kaggle. https://www.kaggle.com/datasets/yoongsin/shopee-sample-data
