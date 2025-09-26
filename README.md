This project processes and cleans student review data stored in an Excel file (`MIDSEM.xlsx`). 
The preprocessing pipeline is designed for sentiment analysis, topic modeling, and other NLP-related tasks.

## Steps Performed in the Script

1. **Load Dataset**
   - The dataset is imported using `pandas.read_excel()`.

2. **Handle Missing Values**
   - Rows with missing values in the `Review Text` column are removed.

3. **Tokenization**
   - Each review is tokenized using NLTK’s `word_tokenize()`.

4. **Lowercasing**
   - All tokens are converted into lowercase for consistency.

5. **Special Character Removal**
   - Non-alphanumeric characters are removed using regex.

6. **Save Processed Data**
   - The processed dataset is saved back into an Excel file named `MIDSEM.xlsx`.

## Requirements

- Python 3.x
- Libraries:
  - pandas
  - nltk
  - re (built-in)

## NLTK Dependencies

The script downloads the following NLTK resources if not already installed:
- `stopwords`
- `punkt`

## Output

After running the script:
- A cleaned and tokenized version of reviews will be available in the same `MIDSEM.xlsx` file with new columns:
  - `Review Text_no_missing`
  - `tokenized`
  - `lowercased`
  - `no_special_chars`

This ensures the reviews are ready for further **sentiment analysis** and **topic modeling**.
