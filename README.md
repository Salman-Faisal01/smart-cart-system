# SmartCart Customer Segmentation

This project groups supermarket customers into 4 clusters using K-Means, so each group can be understood on its own.

## What I did

- Removed the columns that weren't needed
- Added new columns from the existing values
- Encoded the categorical columns
- Made a heatmap and a pairplot to explore the data
- Used the elbow method and the silhouette score to find the best number of clusters
- Ran K-Means and formed 4 clusters based on the data
- Plotted the clusters in 3D

## Tools used

Python, Pandas, Seaborn, Matplotlib, Scikit-learn

## Files

- `smart_cart.ipynb` - the full code

## How to run

```bash
git clone https://github.com/Salman-Faisal01/smart-cart-system.git
cd smart-cart-system
pip install pandas seaborn matplotlib scikit-learn jupyter
jupyter notebook smart_cart.ipynb
```
