# Yahoo Finance Web Scraper

## Overview

This project was developed for my CS270 Systems Programming course at North Idaho College. It was my first project written in Python.

The program is a command-line utility that scrapes market index data from Yahoo Finance, stores pricing information locally, and compares current prices with previously recorded prices.

## Features

- Retrieves market index names and current prices.
- Supports multiple symbols in a single command.
- Accepts uppercase and lowercase symbols.
- Automatically creates a `.finance` directory for local storage.
- Calculates price changes since the previous execution.
- Records the date and time of each price check.

## Technologies Used

- Python 3
- Requests
- Beautiful Soup
- Linux
- Python virtual environments

## Installation

From the project directory, run the following commands:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
chmod +x stock
```

## Usage

Check a single market index:

```bash
./stock gspc
```

Check multiple market indices:

```bash
./stock gspc dji rut hsi fchi
```

## Example Output

```text
S&P 500
Current price is $5,554.13
The old price was $5,537.98
Price increased by $16.15 since you last checked on 2024-09-11 12:54:08
```

## Limitations

This program is designed for Linux and relies on the HTML structure of Yahoo Finance. Changes to the website may affect the program's functionality.

## Author

Braxton Prendergast

Developed for CS270 Systems Programming at North Idaho College.