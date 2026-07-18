# 📱 Smartprix Smartphone Data Scraping and Cleaning

An end-to-end data collection project that scrapes smartphone listings from **Smartprix.com**, cleans and transforms the raw scraped data, and prepares an analysis-ready dataset using **Python, Selenium, BeautifulSoup, and Pandas**.

---

## 📌 Project Overview

This project demonstrates a complete data acquisition and data cleaning workflow — from scraping dynamic, JavaScript-rendered web content to producing a structured, analysis-ready dataset.

The scraping notebook uses **Selenium** to load and repeatedly click a "Load More" button on Smartprix's mobiles listing page until all available phones are loaded, then parses the saved HTML with **BeautifulSoup** to extract raw specs. The cleaning notebook then takes this messy, string-heavy raw data and turns it into a fully structured, typed dataset with individual numeric and categorical columns for every spec.

---

## 🎯 Objectives

- Scrape smartphone listing data dynamically from Smartprix.com
- Handle infinite-scroll / "Load More" pagination using Selenium
- Convert unstructured, combined spec strings into structured columns
- Handle missing values, duplicate entries, and inconsistent formats
- Extract clean numeric fields (RAM, storage, battery, camera MP, etc.) from free-text specs
- Produce a high-quality dataset suitable for analysis and machine learning

---

## 📂 Dataset Features

The cleaned dataset (`cleaned_phones.csv`) contains the following columns:

| Column | Description |
|---|---|
| `name` | Smartphone model name |
| `price(rupee)` | Price in Indian Rupees (numeric) |
| `rating` | Product rating |
| `Sim` | Sim configuration (Dual Sim, etc.) |
| `sim_type` | Extracted SIM type |
| `volte` | VoLTE support (Yes/No) |
| `esim` | eSIM support (Yes/No) |
| `network` | Network type (4G/5G) |
| `wifi` | Wi-Fi support (Yes/No) |
| `nfc` | NFC support (Yes/No) |
| `ir_blaster` | IR Blaster support (Yes/No) |
| `processor` | Processor/chipset name and core type |
| `clock_speed` | Processor clock speed (GHz) |
| `ram_gb` | RAM size (GB) |
| `storage_gb` | Internal storage (GB) |
| `battery_mah` | Battery capacity (mAh) |
| `charging_watt` | Fast charging wattage (W) |
| `screen_size_inches` | Display size (inches) |
| `resolution_width` / `resolution_height` | Display resolution (px) |
| `refresh_rate_hz` | Display refresh rate (Hz) |
| `rear_camera_mp` | Primary rear camera resolution (MP) |
| `rear_camera_count` | Number of rear cameras |
| `front_camera_mp` | Front camera resolution (MP) |
| `other_config` | Additional info (memory card support, OS version) |

> Note: Fields are extracted using regex parsing from raw spec strings and may vary slightly depending on how a listing was originally formatted on the source site.

---

## 🗂️ Project Structure

```
smartprix-smartphone-data-scraping/
├── smartphone_scrap.ipynb        # Scrapes raw data using Selenium + BeautifulSoup
├── phones_clean.ipynb            # Cleans and structures the raw data
├── scrapped_smartphones_raw.csv  # Raw scraped dataset (1028 rows)
├── cleaned_phones.csv            # Final cleaned dataset (610 rows, 22 columns)
├── smartprix.html                # Saved raw HTML page source
├── README.md
└── requirements.txt
```

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Selenium (dynamic page loading & pagination)
- BeautifulSoup4 (HTML parsing)
- Pandas
- NumPy
- Regex (`re`)

---

## 🔄 Workflow

**1. Scraping (`smartphone_scrap.ipynb`)**
- Launch a Selenium Chrome WebDriver and open the Smartprix mobiles listing page
- Repeatedly locate and click the "Load More" button until no new listings appear
- Save the fully rendered page source to `smartprix.html`
- Parse the HTML with BeautifulSoup to extract each phone's name, price, rating, and six raw spec fields (sim, processor, ram/storage, battery, display, camera, OS)
- Export the raw data to `scrapped_smartphones_raw.csv`

**2. Cleaning (`phones_clean.ipynb`)**
- Identify and handle missing values and rows with incomplete data
- Detect and remove duplicate phone entries (keeping the most complete record)
- Strip currency symbols and convert price to an integer
- Split combined spec strings into individual, typed columns:
  - SIM info → sim type, network, VoLTE, eSIM, Wi-Fi, NFC, IR Blaster
  - Processor → chipset name and clock speed (GHz)
  - RAM/Storage → RAM (GB) and storage (GB)
  - Battery → capacity (mAh) and fast charging wattage (W)
  - Display → screen size, resolution, refresh rate
  - Camera → rear camera MP, rear camera count, front camera MP
- Rename columns for clarity (e.g. `os` → `other_config`)
- Export the final structured dataset to `cleaned_phones.csv`

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/nikhilkumar210h-debug/smartprix-smartphone-data-scraping.git
```

### 2. Navigate to the Project Directory
```bash
cd smartprix-smartphone-data-scraping
```

### 3. Create a Virtual Environment (Optional)

**Windows**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook
```bash
jupyter notebook
```
Run `smartphone_scrap.ipynb` first to (re)scrape data, then `phones_clean.ipynb` to clean it. Note that scraping requires Google Chrome and a matching ChromeDriver installed.

---

## 📦 Requirements

Create a `requirements.txt` file containing:

```
pandas
numpy
selenium
beautifulsoup4
```

Install all dependencies using:
```bash
pip install -r requirements.txt
```

---

## 📊 Output

The project generates:
- A raw dataset scraped directly from Smartprix (`scrapped_smartphones_raw.csv`)
- A cleaned, fully structured, and typed CSV dataset (`cleaned_phones.csv`)

The cleaned dataset can be used for:
- Exploratory Data Analysis (EDA)
- Price prediction and trend analysis
- Feature-based phone comparison and recommendation systems
- Data visualization
- Machine learning projects

---

## ⚠️ Disclaimer

This project is intended for **educational and research purposes only**. Please review and comply with Smartprix's Terms of Service and `robots.txt` policies before scraping data from their website. The website's structure may change over time, which could require updates to the scraping code.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

To contribute:
1. Fork the repository
2. Create a new branch
   ```bash
   git checkout -b feature-name
   ```
3. Commit your changes
   ```bash
   git commit -m "Add new feature"
   ```
4. Push to your branch
   ```bash
   git push origin feature-name
   ```
5. Open a pull request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👤 Author

**Nikhil Kumar**
GitHub: [@nikhilkumar210h-debug](https://github.com/nikhilkumar210h-debug)
