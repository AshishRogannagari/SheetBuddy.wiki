

### Introduction

SheetBuddy Version 3.1.0 introduces several new features and enhancements designed to improve your data analysis workflow. This version focuses on enhanced visualizations, outlier detection, and better readability through structured summaries and custom headings.

### New Features and Enhancements

#### Outlier Detection and Visualization 📊

SheetBuddy now supports outlier detection in numerical columns using two popular methods: z-score and IQR (Interquartile Range). This feature helps you identify anomalies in your dataset and visualize them effectively.

**How to Use:**
1. **Detect Outliers:**
   ```python
   outliers = sheet_buddy.detect_outliers(method='iqr', threshold=1.5)
   print(outliers)
   ```

2. **Visualize Outliers with Boxplots:**
   The `add_outliers_plot` method is integrated into the EDA sheet to create boxplots for outliers.
   ```python
   start_row = sheet_buddy.add_outliers_plot(eda_sheet, sheet_buddy.data, 'column_name', start_row)
   ```

#### Enhanced EDA Sheet Visualizations 🖼️

Version 3.1.0 provides comprehensive visualizations to give a deeper understanding of your data. The EDA sheet now includes:
- **Histograms:** Displaying the distribution of numerical columns.
- **Boxplots:** Highlighting outliers in the data.
- **Correlation Heatmaps:** Understanding relationships between numerical columns.

**How to Use:**
1. **Add Histogram:**
   ```python
   start_row = sheet_buddy.add_histogram(eda_sheet, sheet_buddy.data, 'column_name', start_row, 'blue')
   ```

2. **Add Correlation Heatmap:**
   ```python
   start_row = sheet_buddy.add_correlation_heatmap(eda_sheet, sheet_buddy.data, start_row)
   ```

#### Custom Text Headings for Visualizations 📝

To improve the readability of your EDA reports, descriptive titles are added for each visualization section.

**How to Use:**
- **Add Custom Text Headings:**
  ```python
  start_row = sheet_buddy.add_text_heading(eda_sheet, 'Your Custom Heading', start_row)
  ```

#### Structured Dataset Summary 🗂️

The new Dataset Info sheet provides a structured summary of your dataset, including the name, format, number of rows and columns, description, and data link.

**How to Use:**
- **Generate Dataset Info:**
  ```python
  sheet_buddy.add_dataset_info(workbook)
  ```

### Detailed Example

Here’s an example of how to generate a comprehensive EDA report with the new features:

```python
from sheetbuddy import SheetBuddy

# Initialize SheetBuddy with your dataset
sheet_buddy = SheetBuddy('path_or_url_to_dataset.csv')

# Generate EDA report
output_file_name = 'eda_report.xlsx'
sheet_buddy.generate_eda_report(output_file_name)

print(f"EDA report generated: {output_file_name}")
```

### Requirements 📦

Ensure you have the following dependencies installed to use SheetBuddy:

```
pandas==1.3.3
requests==2.26.0
openpyxl==3.0.9
tqdm==4.62.3
matplotlib==3.4.3
seaborn==0.11.2
scipy==1.7.1
```

### Note 📝

SheetBuddy is designed specifically for numerical data analysis. Ensure your datasets are primarily numerical to make the most of SheetBuddy's capabilities. This version requires Python 3.7.

---

This content provides a comprehensive overview of the new features, usage instructions, and detailed examples for users to understand and leverage the enhancements in SheetBuddy Version 3.1.1.