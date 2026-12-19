# Price Tracker

A web-based e-commerce price monitoring application built with **Python** and **Django** that lets users track product prices, set target price alerts, and visualize historical price changes from a clean dashboard.

## Project Overview

Price Tracker helps buyers stop checking product pages manually. You can add products to monitor, compare the current price against your target price, view check counts and monitoring status at a glance, and follow price trends over time on an interactive chart.

## Architecture & Flow

### Dashboard & Monitoring Features
- **Top Navigation Bar:** Quick access to the `Dashboard` and an `+ Add Product` action button.
- **Status Overview Cards:** Displays total **Tracked Products**, **Price Monitoring** state (`Active`), and **Tracker Status** (`Online`).
- **Product Tracking Cards:** Shows the product name, current price (in ₹), target price, active tracking badge, and a direct `View product →` link.
- **Price History Chart:** Line chart plotting historical price checks over time so drops and stability are easy to spot.

### Application Flow
1. **Add a Product:** Click `+ Add Product` (or `+ Track another`) to register a product URL and desired target price.
2. **Price Checks:** The backend periodically records product prices and stores check timestamps in the database.
3. **Visualization:** The Django dashboard renders live status metrics and plots recorded price history for each tracked item.

## UI Preview

![Price Tracker Dashboard](ecommerce-price-tracker.png)

## Technologies Used

- **Backend:** Python, Django
- **Frontend:** HTML5, CSS3, JavaScript (dark-theme dashboard UI with interactive price history chart)
- **Database:** Configure per `settings.py` (SQLite for local development)

## Getting Started

### 1. Installation

Clone the repository, create a virtual environment, and install dependencies:

```bash
git clone [https://github.com/vishnukp08/E_commerce_price_tracker.git](https://github.com/vishnukp08/E_commerce_price_tracker.git)
cd E_commerce_price_tracker
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
