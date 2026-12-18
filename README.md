# Land ledger dashboard

A one-page dashboard of the land business cash book: money in and out, cash in hand, land payments and partner capital.

## Update the numbers
1. Open `Land_Ledger_Balance_Sheet.xlsx`, go to the **Cash Book** sheet.
2. File → Save As → **CSV UTF-8**, name it `cash_book.csv`.
3. In this repository, open the `data` folder, choose **Add file → Upload files**, upload `cash_book.csv` (replace the old one) and commit.
4. The site updates within a minute or two.

Keep the column headings as they are (Page, Date, Particulars, Party, Received, Paid, Running cash balance, Note, Type).

## Publish
Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.

Note: a GitHub Pages site is public. Anyone with the link can see every name and amount.
