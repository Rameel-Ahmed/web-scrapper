# 🎸 Tour Notifier Bot – Python Web Scraper with SQLite and Email Alerts

This project is a smart Python bot that checks a tour listing website for new band events. If it finds a new event, it:

✅ Extracts the event info  
✅ Checks if it already exists in the database  
✅ If not, stores it and sends you an email notification  

Perfect for learning **web scraping**, **SQLite**, and **automated alerts**.

---

## 📦 What This Project Does

1. Scrapes this page: `http://programmer100.pythonanywhere.com/tours/`
2. Extracts tour info (band name, city, date)
3. Stores each new event into a local SQLite database (`data.db`)
4. Sends an email if the event is new
5. Repeats this check every 2 seconds using a loop

---

## 🛠 Technologies Used

- `requests` – To fetch the website HTML
- `selectorlib` – To extract tour info from HTML using CSS selectors
- `sqlite3` – For saving and checking events in a database
- `smtplib` and `ssl` – To send email alerts via Gmail
- `time` – To repeat the check every few seconds

---

## 📁 Project Structure

```
tour-notifier/
├── main.py            # Main Python script
├── extract.yaml       # Selector config to extract data from HTML
├── data.db            # SQLite database (created automatically)
├── README.md          # You’re reading it now
```

---

## 🔧 Setup Instructions

### 1. Install Required Packages

```bash
pip install requests selectorlib
```

### 2. Create the Selector File

Create a file named `extract.yaml` in the same folder with:

```yaml
tours:
    css: ".card-body p"
    type: Text
```

This tells selectorlib what part of the HTML to extract.

---

### 3. Set Up Email

In `main.py`, replace the email settings with your real Gmail account and an **App Password**:

```python
username = "your_email@gmail.com"
password = "your_app_password"  # Use Gmail App Password
receiver = "your_email@gmail.com"
```

If you don't have an App Password, follow this guide:  
[Generate Gmail App Password](https://support.google.com/accounts/answer/185833?hl=en)

---

### 4. Create the SQLite Table

Run this Python code once to set up your database table:

```python
import sqlite3
connection = sqlite3.connect("data.db")
cursor = connection.cursor()
cursor.execute("CREATE TABLE events (band TEXT, city TEXT, date TEXT)")
connection.commit()
connection.close()
```

---

### 5. Run the Bot

```bash
python main.py
```

Now it checks for new events every 2 seconds. If it finds one, you’ll get an email and it’ll save it to the database.

---

## 📥 What the `read()` Function Does

The `read()` function checks whether the new tour is already in the database using this SQL line:

```sql
SELECT * FROM events WHERE band=? AND city=? AND date=?
```

- If the result is empty, it means the event is new → store it and send email.
- If the result is not empty, do nothing (already saved before).

---

## 📧 Sample Email Output

```text
Subject: New form submission

Hey, new event was found!
```

---

## ⚠️ Important Notes

- Do **not** use this on websites like LinkedIn — they block scraping and it violates their Terms.
- Only use this method on open, scrape-friendly sites like the one in this demo.
- This script runs in an infinite loop — press `Ctrl + C` to stop it.

---

## 📌 Summary of SQL Commands Used

| SQL Command | What it does                          |
|-------------|----------------------------------------|
| `INSERT`    | Adds new events to the `events` table |
| `SELECT`    | Checks if an event already exists     |

---

## 🧠 What I Learned from This Project

- How web scraping works using `requests` and `selectorlib`
- How to use `sqlite3` to store and check data
- How to send emails using Python
- Why proper data handling (like avoiding duplicates) is important
- How real-time automation works using loops and timers

---

## 🙌 Credits

- Website used for scraping: [programmer100.pythonanywhere.com](http://programmer100.pythonanywhere.com/tours/)
- Guide inspiration: [Python Web Scraping by Ardit Sulce]

---

## 📬 Contact

Feel free to connect with me if you want to build more bots, automate stuff, or learn real-world Python applications.
