**# Task 01: Clean transaction records**



Simulated retail practice case.



**## Input**

retail-sales-raw.csv: 525 records, 8 fields (kept unchanged).

data-dictionary.xlsx: field meanings. Dates are ISO (yyyy-mm-dd); order\_id is text. All data is synthetic.



**## Tool**

Microsoft Excel.



**## Steps (raw to output)**

1\. Made a working copy of the raw file.

2\. Removed 25 exact duplicate rows, keeping the first copy.

3\. Moved 17 rows with an invalid date and/or missing unit\_price to quarantine.csv.

4\. Fixed spacing and capitalisation in 8 category labels.

5\. Added revenue: =IF(returned=0, quantity\*unit\_price, 0).

6\. Saved dates as yyyy-mm-dd.



**## Results**

525 raw = 483 clean + 17 quarantined + 25 duplicates.

Clean file: 444 non-returned and 39 returned orders. Revenue: 699180.



**## Files**

retail-sales-raw.csv, retail-sales-clean.csv, quarantine.csv, quality-log.csv, validation-log.csv, test screenshots.



**## Assumptions**

\- Returned orders have revenue 0.

\- Missing values are not estimated.



**## Limitations**

\- Cleaning and tests were done manually.

\- The invalid-row test checks only the date and price rules.

\- No currency is stated in the data dictionary.

\- unit\_cost is kept but profit is not calculated in this task.

