# Same medicine, different price

**Which 20 medicines should a health non-profit teach its staff first, so that families save the most by comparing brand prices with Jan Aushadhi?**

Jan Aushadhi is the Indian government's low-price medicine scheme. Many families buy a branded medicine every month without knowing that a Jan Aushadhi version exists. I matched the two price lists, worked out the price of one tablet, and ranked where the saving is largest.

> Price comparison only, not medical advice. Ask your doctor or pharmacist before changing any medicine.

![Top 20 medicines](images/page1_top20.png)

## What I found

- **20 medicines hold 55.3% of the possible saving** across the 64 commonly sold long-term medicines I compared.
- Each of the 20 costs about **₹2,160 to ₹8,744 less per year** at the Jan Aushadhi price than at the typical brand price, at one tablet a day.
- **For 9 of the 20, at least one branded product is already cheaper than Jan Aushadhi.** So the advice is "compare prices", not "always switch".

## How far you can trust it

| Check | Result |
|---|---|
| Match accuracy | **98.4%** on 63 verified pairs |
| Random pairs I looked up | 100: 62 right, 1 wrong, 37 could not be verified |
| AI suggestions I rejected | 19.6% (11 of 56) |

The 37 unverified pairs are not in the accuracy. One wrong match was Xonift: the data said "tablets", but pharmacy sites sell it as a slow-release tablet. Only a check outside the data could find that.

![Data quality](images/page3_data_quality.png)

## How it works

```
Price lists -> Python cleaning -> SQL matching -> AI for unclear names -> my hand check -> Excel and Power BI
```

| Step | Tool | File |
|---|---|---|
| 1. Split 2,026 medicine names into salt, strength, release type and pack size | Python, regex | `notebooks/01_clean_jan_aushadhi.ipynb` |
| 2. Clean 253,973 branded products the same way | Python, pandas | `notebooks/02_clean_brand.ipynb` |
| 3. Match, calculate savings and rank | SQL (SQLite) | `notebooks/03_match.ipynb` |
| 4. Check 100 random pairs by hand | Python, Excel | `notebooks/04_hand_check.ipynb` |
| 5. Family savings calculator | Excel | `data/interim/family_calculator.xlsx` |
| 6. Three-page report | Power BI | `powerbi/jan_aushadhi_savings.pbix` |

## Decisions I made

| Problem | Decision |
|---|---|
| A slow-release tablet is not the same as a normal one | Salt, strength and release type must all be equal |
| "Metoprolol" alone can mean succinate or tartrate | Rejected unless the salt form is clear |
| Ranking every medicine put short-course antiviral and antifungal tablets first | Ranked only long-term medicine groups, sold as 50 or more branded products |
| A few unusual prices pull the average up | Used the median price |
| 66 names did not match by rule | AI suggested 56 matches. I checked each one, and the SQL uses only those I approved |

## Limits

- Prices are from January 2023 (Jan Aushadhi) and about November 2022 (brands). They are not today's prices.
- One tablet a day is assumed for every medicine. Real doses differ.
- The number of branded products is a sign of how common a medicine is. It is not patient data.
- Only single-salt tablets are compared. Capsules, syrups and mixtures are left out.
- Some of the 20, such as citicoline and tolperisone, may be taken for shorter periods. A pharmacist should review the list.

## Run it

```
pip install -r requirements.txt
```

Open the notebooks in order, 01 to 04, and choose **Run All**. Notebooks 03 and 04 create the Power BI files. The calculator export cell in 03 replaces `data/interim/family_calculator.xlsx`, so skip that cell if you only want to look.

## Data

- **Jan Aushadhi prices:** official product list dated 13 January 2023, read from a [copy of the PDF on GitHub](https://github.com/vasudev-work/Swadeshi-Medicine-Store).
- **Brand prices:** [Indian Medicine Dataset](https://github.com/junioralive/Indian-Medicine-Dataset). It gives no price date. About November 2022 is my estimate.

The price data belongs to its publishers.



**Divya Bansal** · [LinkedIn](https://linkedin.com/in/divya-bansal04) · [GitHub](https://github.com/divyabansal5509) · divyabansal5509@gmail.com
