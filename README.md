# E-Commerce Sales and Customer Purchase Behaviour Analysis Using Power BI

## Project Overview
This project proposes a descriptive analysis of e-commerce customer session data using Microsoft Excel and Power BI. It focuses on sales performance and customer purchase behaviour, including revenue, purchase conversion, product categories, marketing channels, customer types, devices, and cart abandonment.

The selected `Ecommerce.csv` dataset is described in its public repository documentation as simulated data covering 2024. The repository profile reports 25,000 sessions and 29 columns. These published figures and preliminary KPIs must be verified against the raw CSV before being treated as final findings.

## Research Objectives
1. Understand the structure and quality of the selected e-commerce dataset.
2. Calculate total revenue, sessions, completed purchases, conversion rate, and average order value.
3. Analyse revenue across product categories and marketing channels.
4. Compare purchase conversion across device types and customer types.
5. Examine monthly patterns in sessions, purchases, and revenue.
6. Develop an interactive Power BI dashboard.
7. Provide recommendations based on verified results.

## Tools
- Microsoft Excel — initial data inspection and cross-checks
- Microsoft Power BI Desktop — data preparation, KPI measures, visualisations, and dashboard

## Planned Dashboard Pages
1. **Overview:** KPI cards for sessions, purchases, revenue, conversion rate, average order value, and cart abandonment; monthly trend.
2. **Product and Channel Performance:** revenue by product category and marketing channel, with purchase and conversion measures.
3. **Customer and Device Behaviour:** comparisons across customer and device types.
4. **Purchase Funnel:** sessions, cart additions, abandoned carts, and completed purchases, where field definitions are consistent.

## Key KPI Formulas
- Conversion Rate = Completed Purchase Sessions / Total Sessions × 100
- Average Order Value = Revenue from Completed Purchases / Number of Completed Purchases
- Cart Abandonment Rate = Abandoned Carts / Sessions with Cart Additions × 100 (only if the dataset definitions support this denominator)

## Repository Structure
```text
ECommerce-Sales-Customer-Behaviour-Analysis/
├── README.md
├── Synopsis.pdf
├── Dataset/
│   └── Add Ecommerce.csv here
├── PowerBI_Dashboard/
│   └── Add the validated .pbix file here
├── Screenshots/
│   └── Add dashboard screenshots here
└── Analysis/
    └── Add calculations, notes, and findings here
```

## Data Limitations
The source repository describes the dataset as simulated. Findings should therefore be interpreted as patterns in this dataset, not as verified results for a named company or all Indian online shoppers. A session is not automatically an order or a unique customer. Final conclusions should be based on checks of the raw CSV, field definitions, and reproducible KPI calculations.

## Data Source
Public repository and dataset documentation:
https://github.com/nikhilranjanchoubey/Ecommerce-Data-Analytics

## References
- Lemon, K. N., & Verhoef, P. C. (2016). Understanding customer experience throughout the customer journey. *Journal of Marketing, 80*(6), 69–96. https://doi.org/10.1509/jm.15.0420
- Wedel, M., & Kannan, P. K. (2016). Marketing analytics for data-rich environments. *Journal of Marketing, 80*(6), 97–121. https://doi.org/10.1509/jm.15.0413
- Verhoef, P. C., et al. (2021). Digital transformation: A multidisciplinary reflection and research agenda. *Journal of Business Research, 122*, 889–901. https://doi.org/10.1016/j.jbusres.2019.09.022
- Microsoft Power BI documentation: https://learn.microsoft.com/power-bi
