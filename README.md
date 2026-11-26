# 🎂 Birthday Notifier

A simple Python desktop application that automatically checks birthdays from an Excel file and sends a desktop notification with a voice reminder when someone's birthday matches today's date.

## Features

✅ Reads birthday data from an Excel spreadsheet

✅ Shows desktop notifications

✅ Speaks birthday wishes using text-to-speech

✅ Notifies when there are no birthdays today

✅ Easy to customize and extend

---

## Screenshot

Desktop Notification:

```
Birthday Alert
It's John's birthday today.
```

Voice Output:

```
Deepanshu !! It's John's birthday today.
```

---

## Project Structure

```
birthday-notifier/
│
├── birthday_notifier.py
├── Birthday-dates.xlsx
├── happy_birthday_penguin.ico
├── requirements.txt
└── README.md
```

---

## Requirements

- Python 3.x

Install dependencies using:

```bash
pip install -r requirements.txt
```

---

## Required Libraries

- pandas
- plyer
- pyttsx3
- openpyxl

Install manually:

```bash
pip install pandas plyer pyttsx3 openpyxl
```

---

## Excel File Format

Create an Excel file named:

```
Birthday-dates.xlsx
```

### Example

| Name | Birthday |
|--------|---------|
| John | 15-05 |
| Alice | 20-08 |
| Michael | 27-12 |
| END | END |

### Important

- Birthday format must be:

```
DD-MM
```

Example:

```
05-01
21-07
31-12
```

- The last row should contain:

| Name | Birthday |
|--------|---------|
| END | END |

This is used by the program to determine when it has reached the end of the list.

---

## Icon File

Place an icon file named:

```
happy_birthday_penguin.ico
```

in the project directory.

Update this line if your icon is located elsewhere:

```python
app_icon="happy_birthday_penguin.ico"
```

---

## How It Works

1. Reads all records from `Birthday-dates.xlsx`
2. Gets today's date in `DD-MM` format
3. Compares today's date with each birthday
4. If a match is found:
   - Shows a desktop notification
   - Announces the birthday using text-to-speech
5. If no match is found:
   - Shows a "No birthday today" notification
   - Speaks the message

---

## Run the Application

```bash
python birthday_notifier.py
```

---

## Example Output

### Birthday Found

```
Birthday Alert
It's Sahil's birthday today.
```

Voice:

```
Deepanshu !! It's Sahil's birthday today.
```

### No Birthday Found

```
Birthday Alert
There is no one's birthday today.
```

Voice:

```
Deepanshu !! There is no one's birthday today.
```

---

## Customization

Change the greeting:

```python
speak(f"Deepanshu !! It's {a}'s birthday today.")
```

Example:

```python
speak(f"Hey! Don't forget it's {a}'s birthday today.")
```

Change notification title:

```python
notification1("Birthday Alert", message)
```

---

## Future Improvements

- Add email notifications
- Add WhatsApp reminders
- Add recurring birthday calendar
- GUI using Tkinter
- Automatic startup with Windows
- Multiple reminder times

---

## Author

Deepanshu

---

## License

This project is open-source and free to use for educational purposes.
