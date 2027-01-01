# A/B Test Results Submission

This folder contains the completed, executed notebook and the requested slide presentation in both PDF and editable PowerPoint formats. The dataset is included so the notebook runs from this folder.

## Main result

Treatment converted at 15.53% versus 10.53% for control, a +5.01 percentage point difference. The one-sided pooled two-proportion z-test gives p = 3.05e-86. The 95% Wald confidence interval for the treatment-minus-control difference is +4.51 to +5.50 percentage points. The notebook also performs the project-required 500-draw null simulation and explains its 0.002 p-value resolution.

## Re-run

Open `analyze_ab_test_results_project.ipynb` with Jupyter from this folder with pandas, NumPy, Matplotlib, SciPy and statsmodels installed. It reads `ab_data.csv` beside the notebook.

The exploratory logistic regression found no clear evidence that the treatment odds ratio varies by country (interaction p = 0.5554).
