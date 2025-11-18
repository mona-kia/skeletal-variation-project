# Skeletal Variation in Humans, Mammals, and Birds

This repository contains a small data analysis project exploring how bones are
distributed in the adult human skeleton, and how neck vertebrae counts vary
across mammals and birds.

The project is implemented as a single Jupyter notebook:

- `skeletal_variation.ipynb`

The notebook walks through exploratory data analysis using **pandas** and
**matplotlib**, and ends with a set of additional analyses and conclusions.

---

## Project goals

Using three CSV datasets, the notebook investigates questions such as:

- What proportion of adult human bones are located in the hands and feet?
- How many bones do human infants have before ossification and fusion?
- How many cervical (neck) vertebrae do humans have?
- Do most mammals share the same number of neck vertebrae?  
  - Are giraffes an exception?
- How much variation is there in neck vertebrae counts among birds?
- Which bird species has the highest number of neck vertebrae?
- In humans, are there more bones in the arms or in the legs?
- How many rib bones appear in the adult human skeleton?

The notebook answers these questions using:

- filtering with `query`
- `value_counts`
- sorting with `sort_values` and `sort_index`
- column aggregation with `sum`
- simple bar plots with pandas/Matplotlib

---

## Repository structure

```text
.
├── data/
│   ├── adult-human-skeleton.csv
│   ├── mammal-neck-bones.csv
│   └── bird-neck-bones.csv
├── skeletal_variation.ipynb
└── README.md
```

---

## How to run the notebook

### Requirements

* Python 3
* Jupyter Notebook / JupyterLab / VS Code (with Jupyter extension)
* `pandas`
* `matplotlib`

Install dependencies:

```bash
pip install pandas matplotlib
```

### Running

1. Clone the repository

   ```bash
   git clone <your-repo-url>.git
   cd <your-repo-folder>
   ```

2. Open the notebook in Jupyter or VS Code

3. Run all cells from top to bottom

---

## Summary of findings

* Over half of the bones in the adult human skeleton are in the hands and feet.
* Human infants have an estimated ~305 bones, many of which fuse during
  development into the 206 bones of the adult skeleton.
* Humans have 7 cervical (neck) vertebrae.
* Most mammals in the dataset also have 7 cervical vertebrae; manatees and
  sloths are notable exceptions.
* Birds show much greater variation, ranging from 10 up to 23 vertebrae.
  The mute swan has the highest count in this dataset.
* Humans have more bones in their legs than in their arms.
* The dataset includes 24 rib bones (12 pairs) for the adult human skeleton.

---

## Data sources

### Mammal neck bones

Mammal neck vertebrae counts come from:

> Williams, Scott A., et al.
> "Increased variation in numbers of presacral vertebrae in suspensory mammals."
> *Nature Ecology & Evolution* 3.6 (2019): 949–956.

### Bird neck bones

Bird vertebrae data compiled from multiple DOIs (sample excerpt):

```
American darter                 10.1098/rsos.181588
American flamingo               10.1098/rsos.181588
Barn swallow                    10.1007/s11692-020-09495-w
Blue-and-yellow macaw           10.1098/rsos.181588
Mute swan                       10.1098/rsos.181588
... (full list in data/README.txt)