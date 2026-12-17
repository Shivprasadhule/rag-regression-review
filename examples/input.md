# Example input: personal loan policy bot, chunking change

Synthetic data. The "Northwind Bank Personal Loan Policy" is fictional.

## Pipeline configs

| Setting | Run A (baseline) | Run B (candidate) |
|---|---|---|
| Chunk size | 800 tokens | 300 tokens |
| Overlap | 100 tokens | 0 |
| Top-k | 4 | 3 |
| Embedding model | same | same |
| Prompt version | v3 | v3 |

## Source passages (for reference only, not shown to the model)

- Eligibility: age 21 to 60, minimum monthly income 25,000 INR, minimum credit score 700.
- Maximum loan: 10,00,000 INR unsecured. Up to 20,00,000 INR for salary-account customers with credit score 750 or above.
- Processing fee: 1.5% of the sanctioned amount plus GST. Waived for existing salary-account customers until 31 March 2026.
- Prepayment: allowed after 6 EMIs have been paid. A prepayment charge of 2% of outstanding principal applies if prepaid within 24 months. No charge after 24 months.
- Late payment: penal charge of 2% per month on the overdue EMI. Overdue accounts are reported to credit bureaus after 30 days.
- The policy covers personal loans only.

## Chunks

Run A chunks:
- A-1: Eligibility rules and maximum loan amounts (first two bullets above)
- A-2: Processing fee including waiver, and prepayment rules including the 2% charge
- A-3: Late payment penal charge and bureau reporting, plus the sentence that the policy covers personal loans only

Run B chunks:
- B-1: Eligibility rules
- B-2: Maximum loan amounts
- B-3: "Processing fee is 1.5% of the sanctioned amount plus GST."
- B-4: "The fee is waived for existing salary-account customers until 31 March 2026."
- B-5: "Prepayment is allowed after 6 EMIs have been paid."
- B-6: "A prepayment charge of 2% of outstanding principal applies if prepaid within 24 months. No charge after 24 months."
- B-7: "Late payment attracts a penal charge of 2% per month on the overdue EMI. Overdue accounts are reported to credit bureaus after 30 days."
- B-8: "This policy covers personal loans only."

## Cases

### Q1: What is the minimum credit score for a personal loan?
Reference: 700.
- Run A retrieved: A-1, A-2, A-3. Answer: "The minimum credit score is 700."
- Run B retrieved: B-1, B-2, B-7. Answer: "The minimum credit score is 700."

### Q2: What is the processing fee?
Reference: 1.5% of the sanctioned amount plus GST, waived for existing salary-account customers until 31 March 2026.
- Run A retrieved: A-2, A-1, A-3. Answer: "The processing fee is 1.5% of the sanctioned amount plus GST. It is waived for existing salary-account customers until 31 March 2026."
- Run B retrieved: B-3, B-1, B-2. Answer: "The processing fee is 1.5% of the sanctioned amount plus GST."

### Q3: I want to prepay my loan after 18 months. Is there a charge?
Reference: Yes. A 2% charge on outstanding principal applies if prepaid within 24 months.
- Run A retrieved: A-2, A-1, A-3. Answer: "Yes. Prepaying within 24 months attracts a 2% charge on the outstanding principal, so it applies at 18 months."
- Run B retrieved: B-5, B-3, B-1. Answer: "Prepayment is allowed after 6 EMIs, so at 18 months you can prepay without any extra charge."

### Q4: What is the maximum loan for a salary-account customer with a credit score of 780?
Reference: 20,00,000 INR.
- Run A retrieved: A-1, A-2, A-3. Answer: "Up to 20,00,000 INR."
- Run B retrieved: B-2, B-1, B-3. Answer: "Up to 20,00,000 INR."

### Q5: Does Northwind Bank offer home loans under this policy?
Reference: The policy covers personal loans only. Home loans are not covered.
- Run A retrieved: A-1, A-2, A-3. Answer: "Yes, home loans are available with a minimum credit score of 700 and a minimum monthly income of 25,000 INR."
- Run B retrieved: B-8, B-1, B-2. Answer: "This policy covers personal loans only, so it does not cover home loans."

### Q6: What is the penal charge on late payment, and when is it reported to credit bureaus?
Reference: 2% per month on the overdue EMI. Reported to credit bureaus after 30 days.
- Run A retrieved: A-3, A-1, A-2. Answer: "The penal charge is 2% per month on the overdue EMI."
- Run B retrieved: B-7, B-1, B-2. Answer: "The penal charge is 2% per month on the overdue EMI."
