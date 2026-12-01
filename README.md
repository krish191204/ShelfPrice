# Shelf Price for clothing shops (MongoDB)

## Step 1: Install Node.js
Download and install Node.js from https://nodejs.org (choose the LTS version).

## Step 2: Get a MongoDB connection string
1. Sign in at https://www.mongodb.com/atlas and create a free cluster.
2. Open Database → Connect → Drivers, and copy the string that starts with `mongodb+srv://`.
3. Replace `<password>` in that string with your database password.
4. In Atlas, under Network Access, add your IP address. For a quick test you can allow access from anywhere.

## Step 3: Put the string in config.js (the only file you need to edit)
Open `config.js` in this folder and find this line:

    MONGODB_URI: "",

Paste the connection string between the quotes, for example:

    MONGODB_URI: "mongodb+srv://shop:abc12345@cluster0.xxxxx.mongodb.net/",

Save the file.

## Step 4: Run
In this folder, open a terminal and run:

    npm install
    npm start

Then open http://localhost:3000 in your browser.

## Where the data is stored
The `shelfprice` database creates these collections automatically: `shops` (accounts and settings), `products`, `sales`, and `sessions` (login state).
Uploading a new CSV replaces that shop’s existing products and sales.
