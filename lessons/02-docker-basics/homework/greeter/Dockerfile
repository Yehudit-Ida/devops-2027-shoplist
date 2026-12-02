# משתמשים בגרסת Python מדויקת כבסיס ל-image.
FROM python:3.11-slim
# מגדירים את תיקיית העבודה בתוך ה-container.
WORKDIR /app
# מעתיקים קודם את רשימת התלויות כדי לאפשר שימוש חוזר ב-cache.
COPY requirements.txt .
# מתקינים את Flask לפני העתקת קוד האפליקציה.
RUN pip install --no-cache-dir -r requirements.txt
# מעתיקים את קוד שרת greeter לתיקיית העבודה.
COPY app.py .
# מתעדים שהשרת מאזין בתוך ה-container בפורט 8000.
EXPOSE 8000
# מפעילים את שרת Flask בצורת exec.
CMD ["python", "app.py"]
