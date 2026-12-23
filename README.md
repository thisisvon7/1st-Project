# Amazon to Pinterest Ad Automation (Make.com) 
STATUS: in development, this project  is a working progress and I'm building it step by step 

A Make.com automation that pulls product data from Amazon, turns each product into a Pinterest-ready image ad, and publishes it as a pin that links back to the product.
What it does
1.  Reads a list of product ASINs from a Google Sheet.
2.  Fetches product details (title, price, image, rating, link) from the Amazon Product Advertising API.
3.  Generates a short pin title and description from the product data.
4.  Builds an image ad by placing the product image on a branded template, with the title and price as text.
5.  Publishes the finished image to a Pinterest board with the affiliate link.
6.  Marks the product as posted in the sheet so it is not pinned twice.
Architecture
Google Sheets, then Amazon Product Advertising API, then text generation, then image template rendering, then Pinterest API, then Google Sheets status update.
Requirements
• A Make.com account
• A Google Sheets account
• An Amazon Associates account with access to the Product Advertising API
• A Pinterest business account connected to Make
• An image template tool, such as Canva or a template-based image generator with a Make module
Google Sheet columns
• ASIN: the Amazon product ID
• Category: used to pick the Pinterest board
• Status: empty at first, set to “posted” by the scenario
Scenario steps
1.  Google Sheets, Search Rows. Find rows where Status is empty.
2.  HTTP module, Amazon Product Advertising API. Request the product by ASIN and read the title, price, main image, and affiliate link.
3.  Text step. Build the pin title and description from the product data.
4.  Image step. Render the ad image from the template, with the product photo, title, and price.
5.  Pinterest, Create a Pin. Choose the board by Category and attach the affiliate link.
6.  Google Sheets, Update a Row. Set Status to “posted”.
Setup
1.  Create the Google Sheet with the columns above.
 2.  Get your Amazon Associates and Product Advertising API credentials.
3.  Build the scenario in Make.com and connect each account.
4.  Run it on a single row to test, then schedule it.
Roadmap
[ ] Basic scenario: sheet to Amazon to Pinterest
[ ] Image ad template
[ ] Multiple boards by category
[ ] Error handling and retry
[ ] Export the Make blueprint to this repository
Important notes
• Use only the official Amazon API. Do not scrape Amazon pages.
• Follow the Amazon Associates program rules, including affiliate disclosure on pins.
• Never commit API keys, tokens, or secrets to this repository.
