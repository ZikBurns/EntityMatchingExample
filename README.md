# Datasets

Taken from [DeepMatcher](https://github.com/anhaidgroup/deepmatcher/blob/master/Datasets.md):

| Type       | Dataset           | Domain      | Size    | # Pos. | # Attr. | Download                                                                                                                     |
| ---------- | ----------------- | ----------- | ------- | ------ | ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Structured | BeerAdvo-RateBeer | beer        | 450     | 68     | 4       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Structured/Beer/beer_exp_data.zip)                        |
| Structured | iTunes-Amazon1    | music       | 539     | 132    | 8       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Structured/iTunes-Amazon/itunes_amazon_exp_data.zip)      |
| Structured | Fodors-Zagats     | restaurant  | 946     | 110    | 6       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Structured/Fodors-Zagats/fodors_zagat_exp_data.zip)       |
| Structured | DBLP-ACM1         | citation    | 12,363  | 2,220  | 4       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Structured/DBLP-ACM/dblp_acm_exp_data.zip)                |
| Structured | DBLP-Scholar1     | citation    | 28,707  | 5,347  | 4       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Structured/DBLP-GoogleScholar/dblp_scholar_exp_data.zip)  |
| Structured | Amazon-Google     | software    | 11,460  | 1,167  | 3       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Structured/Amazon-Google/amazon_google_exp_data.zip)      |
| Structured | Walmart-Amazon1   | electronics | 10,242  | 962    | 5       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Structured/Walmart-Amazon/walmart_amazon_exp_data.zip)    |
| Textual    | Abt-Buy           | product     | 9,575   | 1,028  | 3       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Textual/Abt-Buy/abt_buy_exp_data.zip)                     |
| Textual    | Company           | company     | 112,632 | 28,200 | 1       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Textual/Company/company_exp_data.zip)                     |
| Dirty      | iTunes-Amazon2    | music       | 539     | 132    | 8       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Dirty/iTunes-Amazon/dirty_itunes_amazon_exp_data.zip)     |
| Dirty      | DBLP-ACM2         | citation    | 12,363  | 2,220  | 4       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Dirty/DBLP-ACM/dirty_dblp_acm_exp_data.zip)               |
| Dirty      | DBLP-Scholar2     | citation    | 28,707  | 5,347  | 4       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Dirty/DBLP-GoogleScholar/dirty_dblp_scholar_exp_data.zip) |
| Dirty      | Walmart-Amazon2   | electronics | 10,242  | 962    | 5       | [Download](https://pages.cs.wisc.edu/~anhai/data1/deepmatcher_data/Dirty/Walmart-Amazon/dirty_walmart_amazon_exp_data.zip)   |

# Requirements

Install Miniconda:
```bash
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm -rf ~/miniconda3/miniconda.sh
~/miniconda3/bin/conda init bash
source ~/.bashrc
conda create -n python311 python=3.11
```


Install the required packages:
```bash
conda activate python311
pip install requirements.txt
```

# Usage
To run the code, an IDE such as PyCharm or Jupyter Notebook can be used. The main code is in `beer_qwen_batch.ipynb`, which uses BeerAdvo-RateBeer to perform Entity Matching.
