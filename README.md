Jiji

Overview

This project scrapes product listings from Jiji Nigeria.
It collects key product details and compiles them into a structured Pandas DataFrame for analysis or export.
Features

Extracts product information including:

Product Name

Price

Location

Category / Type

Product Image URL

Handles missing data gracefully using NaN.

Uses BeautifulSoup for parsing HTML and requests for fetching pages.

Outputs a clean Pandas DataFrame ready for analysis or CSV export.

Dependencies

Python 3.x

BeautifulSoup4
 (bs4)

requests

pandas

numpy

Install dependencies with:
pip install beautifulsoup4 requests pandas numpy

Usage

1. Import libraries

import requests
from bs4 import BeautifulSoup
import pandas as pd
import numpy as np

2. Fetch the Jiji marketplace page

url = 'https://jiji.ng/vehicles'  # Example category
response = requests.get(url)
page_soup = BeautifulSoup(response.content, 'html.parser')

# Find product containers
containers = page_soup.find_all('div', {'class': 'flex flex-wrap col-span-1 mb-5 ...'})

3. Extract product details safely
   def safe_text(tag):
    return tag.text.strip() if tag else np.nan

product_name = []
product_price = []
product_loc = []
product_type = []
product_img = []

for cont in containers:
    name = cont.find('p', {'class': 'b-advert-title-inner'})
    product_name.append(safe_text(name))
    
    price = cont.find('div', {'class': 'qa-advert-price'})
    product_price.append(safe_text(price))
    
    loc = cont.find('span', {'class': 'b-list-advert__region__text'})
    product_loc.append(safe_text(loc))
    
    typ = cont.find('div', {'class': 'b-list-advert-base__item-attr'})
    product_type.append(safe_text(typ))
    
    img = cont.find('source', {'type': 'image/webp'})
    product_img.append(img['srcset'] if img else np.nan)

  4. Create a DataFrame
     df = pd.DataFrame({
    'Product Name': product_name,
    'Price': product_price,
    'Location': product_loc,
    'Category': product_type,
    'Image URL': product_img
})

print(df.head())

5. Export to CSV
   df.to_csv('jiji_products.csv', index=False)


**Notes**

Some listings may have missing fields; these are stored as NaN.

Ensure your scraper respects Jiji’s website rules and rate limits.

If Jiji updates its HTML structure, CSS selectors may need updating.
