# 🚀 Selenium Website Visitor (Real Browser Traffic Simulator)

> **A high-performance Selenium automation tool that simulates real human website visits using actual Chrome browser instances.**  
Perfect for **SEO testing, load validation, analytics verification, marketing experiments, and QA automation**.

---

## 🔥 Why This Tool?

Most traffic simulators use fake HTTP requests.  
This project uses **real browser instances**, real JavaScript execution, real scrolling, and real page rendering — exactly how an actual user behaves.

✅ Opens **real Chrome browsers**  
✅ Simulates **human-like interaction**  
✅ Supports **20+ visits per minute**  
✅ Works with **any website**  
✅ Built using **pure Selenium + Python**

---

## 🎯 Use Cases

This tool is ideal for:

- 🔍 **SEO behavior testing**
- 📊 **Google Analytics / Plausible / PostHog validation**
- 🧪 **Website load & stability testing**
- 🧠 **Marketing funnel experiments**
- 🖥️ **Frontend performance testing**
- 🧪 **Bot-detection system testing**
- 🧰 **QA automation workflows**

> ⚠️ Always ensure you have permission to test the websites you visit.

---

## ⚙️ Key Features

### ✅ Real Browser Traffic
- Uses **Google Chrome**
- Executes JavaScript
- Loads all assets (JS, CSS, images)

### 🧠 Human-Like Behavior
- Randomized window sizes
- Random scrolling
- Random delays
- Removes Selenium automation flags

### ⚡ High Performance
- **20+ visits per minute**
- Optional **browser reuse mode**
- Optional **new browser per visit** (more uniqueness)

### 🧩 Flexible Architecture
- Easily add multiple URLs
- Adjustable visit frequency
- Headless or visible mode

---

## 🧪 How It Works (Conceptually)

1. Launches a real Chrome browser
2. Navigates to the target URL
3. Waits for page load
4. Scrolls like a real user
5. Logs the visit
6. Repeats continuously

---

## 📦 Installation

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/ikihsan/selenium-website-visitor.git
cd selenium-website-visitor
```
2️⃣ Install Dependencies
pip install selenium

3️⃣ Install Chrome & ChromeDriver

Ensure Google Chrome is installed

ChromeDriver must match your Chrome version

▶️ Usage
Basic Run
python visitor.py

Configuration
WEBSITES = [
    "https://yourwebsite.com",
    "https://another-site.com"
]

VISITS_PER_MINUTE = 20

Modes Available
🚀 Fast Mode (Default)

Reuses one browser

Best for high-speed visits

main()

🧬 Unique Mode

New browser per visit

More unique fingerprints

main_new_browser_each_visit()
