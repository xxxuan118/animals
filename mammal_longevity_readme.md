# Do Heavier Mammals Live Longer?



## About Me

Hi! I am a freshman student interested in data analysis, Python programming, and exploring biological patterns through data. This project is my first Python data story combining Google Colab, Markdown, and GitHub.



## My Question

**Do heavier mammals live longer?** Specifically, in a small sample dataset of mammals, is there a positive correlation between body mass and maximum lifespan?



## My Dataset

The dataset (`data/anage_mammals_sample.csv`) contains **13 mammal species** collected from the **AnAge (Animal Ageing and Longevity Database)**. It includes three columns:

`Species`: Common name of the mammal species
`Body_Mass_g`: Adult body mass in grams (ranging from 20.5 g for the house mouse to 3,178,000 g for the Asian elephant)
`Maximum_Longevity_yr`: Recorded maximum lifespan in years (ranging from 3.8 years for the rat to 122.5 years for humans)


## Python Tools

In Google Colab, I used basic Python along with the following libraries:

`pandas`: To load the CSV dataset, inspect columns, and compute summary statistics and correlation coefficients
`numpy`: To apply a $\log_{10}$ transformation to body mass
`matplotlib`: To create and export scatter plots comparing body mass and maximum longevity


## Results



### Figure 1: Body Mass vs. Maximum Longevity (Raw Scale)

![Mammal Body Mass vs. Maximum Longevity (Raw Scale)](./體重年齡圖1.png)



### Figure 2: $\log_{10}$(Body Mass) vs. Maximum Longevity

![Log10 Body Mass vs. Maximum Longevity](./體重年齡圖2.png)



### Interpretation

In this 13-species sample, there is a **positive correlation** between body mass and maximum longevity ($r \approx 0.44$ on the raw scale, increasing to $r \approx 0.53$ when body mass is transformed with $\log_{10}$). Larger mammals such as the Asian elephant (88 years) and horse (57 years) generally live longer than small rodents like the house mouse (4.0 years) and rat (3.8 years). However, body size alone does not explain all variation in lifespan—for instance, **humans** (122.5 years) and **naked mole-rats** (37.0 years) live much longer than expected for their body weight.



## Code I Can Explain



**Reading the dataset with `pandas`:**
```python

df = pd.read_csv('anage_mammals_sample.csv')

```

This line reads the CSV file and stores the data table in a pandas DataFrame named `df` so I can analyze it in Python.



2. **Transforming body mass to a $\log_{10}$ scale:**

```python

df['log10_Body_Mass_g'] = np.log10(df['Body_Mass_g'])

```

Because mammal body weights span several orders of magnitude (from ~20 g to over 3,000,000 g), this line calculates the base-10 logarithm of `Body_Mass_g` and saves it as a new column so smaller species are easier to compare visually.



3. **Creating a scatter plot with `matplotlib`:**

```python

plt.scatter(df['log10_Body_Mass_g'], df['Maximum_Longevity_yr'])

```

This line draws a scatter plot with $\log_{10}$-transformed body mass on the x-axis and maximum longevity on the y-axis, helping visualize the overall positive trend across species.



## How I Used GenAI

During this project, I used generative AI to help structure my workflow, troubleshoot Colab errors (such as `FileNotFoundError` when uploading the CSV file and `KeyError` before creating the `log10_Body_Mass_g` column), and decide how to visualize wide-ranging body weights using a $\log_{10}$ scale. Through this process, I learned how to read Python error messages, verify column names, and interpret statistical results in plain language.



## What I Learned

Through this project, I learned how to move from a raw CSV dataset to a complete, reproducible data story. I practiced loading and summarizing data with `pandas`, building informative charts with `matplotlib`, and organizing code, images, and documentation cleanly on GitHub using Markdown.



## Notebook

[View My Colab/Jupyter Notebook](notebook/mammal_longevity.ipynb)


## Project Demo Video

[Watch Project Demonstration Video](video/project_demo.mp4)
