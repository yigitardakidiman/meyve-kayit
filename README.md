# MeyveKayıt

**English** · [Türkçe](README.tr.md)

MeyveKayıt is a simple **Python desktop application** designed to track total fruit purchases (in kilograms) per customer in a fruit market.  
The application stores all records in a file and automatically reloads them when restarted.

## Features

- Add customer name and purchased weight (kg)
- Automatically accumulates kilograms for existing customers
- Saves data to a local file (`kayitlar.txt`)
- Preserves records even after closing the application
- Simple and user-friendly Tkinter interface

## Technologies Used

- Python 3
- Tkinter (GUI)
- File handling (TXT)

## Usage

- Enter the customer name in the Customer Name field.
- Enter the purchased weight in kilograms in the Kg field.
- Click the Add button.
- If the customer already exists, the entered weight is added to the previous total.
- All records are saved in `kayitlar.txt`.

## Developer

Yiğit Arda Kıdıman / yigitardakidiman
