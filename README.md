# Computer-Student
Cumputer studet girl 
import smtplib
from email.mime.text import MIMEText
from datetime import datetime
import time

sender = "sanikasonavane146@gmail.com"
password = "ctwm nrao vqwh feit"

receiver = input("Enter receiver email: ")
name = input("Enter receiver name: ")

# USER input date & time
date = input("Enter date (DD/MM/YYYY): ")
time_input = input("Enter time (HH:MM AM/PM): ")

# Convert user input into datetime format
schedule_time = datetime.strptime(date + " " + time_input, "%d/%m/%Y %H:%M %p")

print("\n⏳ Waiting until:", schedule_time)

# WAIT until time comes
while datetime.now() < schedule_time:
    time.sleep(1)  # check every second

# ----- SEND EMAIL -----
msg = MIMEText(f"Happy Birthday {name}! 🎉\nHave a great day!\n\nDate: {date}\nTime: {time_input}")

msg['Subject'] = "Happy Birthday!"
msg['From'] = sender
msg['To'] = receiver

server = smtplib.SMTP_SSL("smtp.gmail.com", 465)
server.login(sender, password)
server.send_message(msg)
server.quit()

print("\n📩 Email sent successfully at:", datetime.now().strftime("%H:%M %p"))

