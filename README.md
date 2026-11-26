# 500-Auto-Youtube-Comments-Using-Localhost
500-Auto Youtube Comments Using Localhost Using Python

# 🚀 YouTube Auto Comment Bot (Python + Selenium)

Automate YouTube commenting using Python and Selenium.

## 📺 Tutorial

[Watch the YouTube Tutorial](https://www.youtube.com/watch?v=FVumnHy5Tzo)

Watch up to **3:46**, then follow the instructions below.

## ⚙️ Setup Instructions

**1. Open Chrome directory**

```
cd C:\Users\Hp\AppData\Local\Google\Chrome\Application
```

**2. Start Chrome with remote debugging**

```
chrome.exe --remote-debugging-port=9222 --user-data-dir="C:\Users\Hp\Desktop\Bots\Chromedriver\Localhost"
```

Replace the example path with your own localhost directory.

**3. Run the Python script**

Open a new terminal in your project folder:

```
python h.py
```

**4. Customize the code**

- Line 11–12: Change the comment text.
- Line 21: Replace the YouTube video URL.

## 🧩 Browser Extension

[Download Required Extension](https://shorturl.at/mtAER)

Review its permissions before installing.

## 🐍 Selenium Installation

If the script has compatibility issues with newer Selenium versions:

```
pip uninstall selenium
pip install selenium==4.2.0
```

Verify the version:

```
python -c "import selenium; print(selenium.__version__)"
```

Run Video.py or shorts.py

**Note:** Python's `random` module is built in. No separate installation is required.

## ⚠️ Important Notes

- Configure Chrome and localhost paths correctly.
- Start Chrome before running the script.
- Selenium 4.2.0 is the version used in the original implementation.
- Use automation responsibly and follow YouTube's policies. Avoid spam or artificial engagement.


⭐ If you find this project useful, don't forget to star the repository.

Make the README much shorterKeep only essential setup steps
