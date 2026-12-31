# Do Heavier Mammals Live Longer?

## About Me
Hi! I am a freshman student interested in data analysis, Python programming, and exploring biological patterns through data. This project is my first Python data story combining Google Colab, Markdown, and GitHub.

## My Question
**Do heavier mammals live longer?** Specifically, in a small sample dataset of mammals, is there a positive correlation between body mass and maximum lifespan?

## My Dataset
The dataset (`data/anage_mammals_sample.csv`) contains **13 mammal species** collected from the **AnAge (Animal Ageing and Longevity Database)**. It includes three columns:
- `Species`: Common name of the mammal species
- `Body_Mass_g`: Adult body mass in grams (ranging from 20.5 g for the house mouse to 3,178,000 g for the Asian elephant)
- `Maximum_Longevity_yr`: Recorded maximum lifespan in years (ranging from 3.8 years for the rat to 122.5 years for humans)

## Python Tools
In Google Colab, I used basic Python along with the following libraries:
- `pandas`: To load the CSV dataset, inspect columns, and compute summary statistics and correlation coefficients
- `numpy`: To apply a $\log_{10}$ transformation to body mass
- `matplotlib`: To create and export scatter plots comparing body mass and maximum longevity

## Results

### Figure 1: Body Mass vs. Maximum Longevity (Raw Scale)
![Mammal Body Mass vs. Maximum Longevity (Raw Scale)](images/scatter_raw.png)

### Figure 2: $\log_{10}$(Body Mass) vs. Maximum Longevity
<img width="788" height="490" alt="體重年齡圖" src="https://github.com/user-attachments/assets/30e54087-9c0b-4ab7-9c63-7231ce8eb6b7" />

### Interpretation
In this 13-species sample, there is a **positive correlation** between body mass and maximum longevity ($r \approx 0.44$ on the raw scale, increasing to $r \approx 0.53$ when body mass is transformed with $\log_{10}$). Larger mammals such as the Asian elephant (88 years) and horse (57 years) generally live longer than small rodents like the house mouse (4.0 years) and rat (3.8 years). However, body size alone does not explain all variation in lifespan—for instance, **humans** (122.5 years) and **naked mole-rats** (37.0 years) live much longer than expected for their body weight.

## Code I Can Explain

1. **Reading the dataset with `pandas`:**
```python
df = pd.read_csv('anage_mammals_sample.csv')
The submitted student repository should also contain an MP4 laptop screen recording demonstrating the project. In the video, briefly show the GitHub README, open/run the notebook, explain the two figures, and explain at least one code block.

Example filename: `video/project_demo.mp4`
