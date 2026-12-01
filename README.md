# Shelf Price for clothing shops (MongoDB)

Shelf Price is a small shop tool. A shop signs in, uploads a product catalog and a sales log, and gets a ranked list of what sold plus a price suggestion for each product.

The page is one file, `public/index.html`. The server is `server.js`. The extra sales check lives in `public/stats.js`. MongoDB stores the shop, the uploads, and the login.

## Run it

1. Install Node.js from https://nodejs.org (the LTS version).
2. Sign in at https://www.mongodb.com/atlas and create a free cluster. Under Database → Connect → Drivers, copy the string that starts with `mongodb+srv://`. Replace `<password>` with your database password. Under Network Access, add your IP address.
3. Open `config.js` and paste that string between the quotes on `MONGODB_URI`.
4. In this folder, run `npm install`, then `npm start`. Open http://localhost:3000.

The `shelfprice` database creates four collections: `shops` (the account and the three settings), `products`, `sales`, and `sessions`. Uploading again deletes that shop’s products and sales, then saves the new file.

## What you do in the browser

1. Create a shop or log in. The shop name is the account. The password is hashed on the server and is not stored as typed. A login lasts 7 days.
2. Answer three questions: overhead in dollars for the same period as the sales file, the margin you are aiming for, and the lowest margin you will accept.
3. Upload two CSV files at once.
   - Catalog columns: `SKU`, `Product_Name`, `Category`, `Color`, `Size`, `Unit_Cost`, `Retail_Price`.
   - Sales columns: `Order_ID`, `Sale_Date`, `SKU`, `Qty_Sold`, `Unit_Price`, `Discount`, `Status`.
4. The table ranks products by units sold. Click a product for the suggestion. Download XLSX writes the same numbers to a spreadsheet.

The CSV reader finds the header row by looking for `SKU` or `Order_ID`, and it skips total lines. Column names have to match. `cost` is not treated as `Unit_Cost`.

## How a product gets its rank

This part is `analyse()`, `marginAt()`, `bestDiscount()`, and `verdict()` in `public/index.html`. Those four functions decide the Price check label in the table. Nothing else is allowed to change them.

Catalog rows are dropped when the SKU is empty, the SKU itself says total, or the retail price is zero or negative. If the same SKU appears twice, the later row wins.

A sale counts only when its SKU is in that catalog and the status is `completed`. A blank status counts as completed. Pending, returned, and cancelled rows are left out. A negative quantity still changes units and revenue. `Discount` is taken off once for the whole row, not once per unit.

Variants are folded together by product name. Units and revenue are added. Cost and list price are a plain average, one vote per SKU, including sizes that sold nothing.

Overhead is spread across the shop in proportion to sales: overhead dollars divided by net sales. Margin at a price is `(price after that overhead share − cost) / price`.

The Price check label is one of four:

- **Margin too low.** The margin is under the lowest margin you accepted. The advice is to raise the price.
- **Selling slowly.** This product sold no more than 70% of the middle product, and there is more than one product. The advice is the cheapest price that still keeps your minimum margin.
- **Margin high.** The margin is more than 5 points above your target. The page tries 5, 10, 15, 20, 25, and 30 percent off. It assumes each 1% price cut brings about 2% more units, keeps the cut only if total profit goes up and the minimum margin holds, and rounds to $5 at or above $100 and $1 below that.
- **Healthy margin.** None of the above. No price change.

## The price in the product detail

Opening a product runs a second check in `public/stats.js`. It does not change the table label.

It uses the actual sale prices for that product, not the averaged list price. Rows with a price or quantity of zero or less are left out. Returns are counted and mentioned, but they are not used in the fit. Extreme prices can be left out with the usual 1.5 × IQR rule. If that would leave fewer than three different prices, the extreme prices stay in.

On the rows that remain, it fits `ln(quantity) = a + b × ln(price)`. Here `b` is how quantity moves when the price moves. The profit-max price, when overhead takes a share `r` of the shelf price, is:

`cost × b / ((b + 1) × (1 − r))`

With no overhead, that is `cost × b / (b + 1)`.

That price is shown only when all of this is true: at least 8 sales, at least 3 different prices, `b` is below −1, the result is statistically clear (p ≤ 0.05), overhead is under 100% of sales, and the rounded price stays above cost, keeps your minimum margin, and is at most 3× the catalog price. Rounding uses the same $5 / $1 step as the table.

If the file cannot support that, the detail keeps today’s suggestion and says so. The fixed 2% guess is hidden under “How this price was checked” unless it is a different price. The spreadsheet keeps its original columns and adds a final sheet named Price check.
