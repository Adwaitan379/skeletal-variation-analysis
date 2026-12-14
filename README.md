# 🦴 Human & Animal Skeleton Data Analysis

A Python data exploration project using **pandas** to analyze bone structures across the adult human skeleton, birds, and mammals.

## 📌 Project Overview
In this notebook, I explored anatomical datasets to answer questions about bone distribution, bone fusion during growth, and neck vertebrae counts across different species.

## 🔍 Key Findings
* **Bone Distribution:** Humans have more bones in their legs (8) than in their arms (6), and a total of 24 ribs.
* **Bone Fusion:** The sternum, sacrum, and C2 vertebra fuse together from the highest number of separate pieces during development.
* **Animal Comparison:** Among the bird species analyzed, the **blue-and-yellow macaw** has the fewest neck vertebrae (10).

## 🛠️ Tools & Libraries Used
* **Python 3**
* **pandas** (`value_counts()`, `sort_values()`, `.query()`, `.str.contains()`, `.shape`)
* **Google Colab**

## 📂 Files in This Repository
* `cisco_skeletal_variation.ipynb` — Main Jupyter Notebook containing all code, filtering steps, and answers.
* `adult-human-skeleton.csv` — Dataset of all 206 adult human bones, their regions, and fusion counts.
* `bird-neck-bones.csv` — Dataset comparing neck vertebrae counts across bird species.
* `mammal-neck-bones.csv` — Dataset comparing neck vertebrae counts across mammal species.

## 🚀 How to Run
1. Click the **Open in Colab** badge at the top of the notebook (or download the `.ipynb` file).
2. Make sure the `.csv` dataset files are uploaded to your session storage.
3. Run all cells from top to bottom!
