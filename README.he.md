<img width="1280" height="640" alt="SearchPlus" src="https://explor3universe.github.io/SearchPlus/img/banner.png" />

# SearchPlus

[English](README.md) | [Русский](README.ru.md) | [Українська](README.uk.md) | **עברית**

סקיל שהופך את סוכן ה-AI שלכם לאמן בחיפוש ובאיסוף מידע, ופותר את בעיית החיפוש ה"טיפש" של מערכות AI מודרניות. הוא נותן לסוכן את היכולת למצוא ברשת גם את המידע הנדיר, הנישתי או המוכר פחות — ולבדוק אם הוא עדיין נכון.

הסקיל מבוסס על מחקר מעמיק של הבעיות שסוכני AI מודרניים נתקלים בהן כשהם מחפשים באינטרנט, ושל הסיבות להן. כדי לבנות אותו פותחה מתודולוגיית-נגד: היא מתקנת את בעיות החיפוש ה"טיפש" ובונה מאפס אלגוריתם לחיפוש מעמיק של מידע נדיר וקשה לאיתור ברשת.

הסקיל עצמו כתוב באנגלית; אפשר לשאול את הסוכן בכל שפה.

## בנצ'מרק: עם הסקיל ובלעדיו

<img width="1240" alt="כל ריבוע הוא תשובה אחת: 126 תשובות בלי הסקיל ו-126 עם הסקיל, לפי מודל" src="https://explor3universe.github.io/SearchPlus/img/every-square.png" />

| תשובות (מתוך 126) | בלי הסקיל | עם הסקיל |
|---|:-:|:-:|
| נכונה ואומתה מול המקור הראשוני | 14 | **91** |
| נכונה, אך לא אומתה במלואה | 91 | 30 |
| שגויה או מטעה | 21 | **5** |

בנצ'מרק עיוור: 7 מודלים בשתי רמות חשיבה, 252 תשובות שקיבלו ציון. [התוצאות, השיטה והמגבלות](benchmark/README.md) (באנגלית) · [גרסה אינטראקטיבית](https://explor3universe.github.io/SearchPlus/)

## עקרונות הפעולה הבסיסיים

- **מה שנמצא הוא טענה, לא תשובה.** המודל מקבל איסור מפורש לעצור מוקדם מדי, גם אם נדמה לו שהתשובה נמצאה.
- **שאילתות בריבוי גרסאות.** הסוכן מנסח את השאילתה מחדש פעמים רבות וחוזר על החיפוש ב-2–3 שפות, כולל השפה של המקום או של בעל המידע.
- **שאילתת מוות ושאילתת סיבה.** את כל מה שמצא הסוכן בודק בחיפוש "X נסגר / בוטל / כבר לא עובד + שנה", ומברר מה הסיבה לשינוי.
- **שקילה, לא ספירת קולות.** השופט העיקרי הוא "בעל המצב": מקור שמתעדכן כשהדבר עצמו משתנה. עשרה עותקים של אותו טקסט הם קול אחד, לא עשרה.
- **תשובה למצב של המשתמש.** כל הבדיקות נעשות לא "לעכשיו באופן כללי" אלא לתאריך ולתנאים של המשתמש.
- **דפים, לא קטעי תקציר.** טענה בתשובה נשענת על ציטוט מילולי מהדף.
- **את הכישלון צריך להוכיח.** עצם העובדה שהמידע אינו קיים צריכה להיות מוכחת.
- **הבדיקה הסופית של התשובה.** לכל עובדה, מספר ופקודה צריך להיות מקור. כל מה שלא אומת מסומן.

## התקנה

התקנה ב-Claude Code:

```
/plugin marketplace add Explor3Universe/SearchPlus
/plugin install searchplus@searchplus
```

התקנה ב-Codex:

```bash
codex plugin marketplace add Explor3Universe/SearchPlus
codex plugin add searchplus@searchplus
```

התקנה ב-Gemini CLI:

```bash
gemini extensions install https://github.com/Explor3Universe/SearchPlus
```

הסקיל מופעל מעצמו בשאלות מתאימות. דרכים נוספות — בפרק [התקנה](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.he.md#התקנה).

## פרטים נוספים

- [אבחון: הבעיות העיקריות בחיפוש של סוכני AI](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.he.md#אבחון-הבעיות-העיקריות)
- [המתודולוגיה המלאה ואיך נפתרו הבעיות](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.he.md#המתודולוגיה-החדשה-ואיך-נפתרו-הבעיות)
- [דוגמה מהבדיקות](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.he.md#דוגמה-מהבדיקות)
- [תוצאות הבדיקות](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.he.md#תוצאות-הבדיקות)
- [בנצ'מרק עיוור: 7 מודלים, 252 תשובות](benchmark/README.md) · [גרסה אינטראקטיבית](https://explor3universe.github.io/SearchPlus/)
- [מגבלות](https://github.com/Explor3Universe/SearchPlus/blob/gh-pages/docs/DETAILS.he.md#מגבלות)
- [Changelog](CHANGELOG.md)

## רישיון

[Apache License 2.0](LICENSE)
