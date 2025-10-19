## סיכום עם LaTeX + השלמות AI 
### מה יש ברפו?
- `testing.tex`: דוגמה למסמך LaTeX דו־לשוני (עברית/אנגלית) עם כמה הדגמות.
- `testing.pdf`: ה־PDF שנוצר מהקובץ לדוגמה.
- `latex.json`: קובץ קיצורי דרך (snippets) ל־VS Code עבור LaTeX, כולל תמיכה נוחה לעברית/אנגלית, רשימות, מתמטיקה, תמונות ועוד.
- `testing.aux`, `testing.fls`, `testing.fdb_latexmk`, `testing.log`, `testing.out`, `testing.synctex.gz`: קבצי ביניים של הקימפול (נוצרים אוטומטית; לא חייבים אותם ב־git).

### למה בכלל?
- **השלמות AI באדיטור**: מתחילים משפט/נוסחה — והאדיטור משלים, כך קל יותר לשמור על הקצב של המרצה.
- **שאלות בזמן אמת**: אפשר לשאול ChatGPT/LLM ישירות על החומר בזמן הסיכום.
- **הוספת תמונות לוח**: שולחים תמונה ל־AI ומבקשים לנסח/להרחיב את התוכן.

ב־LaTeX מקבלים שליטה גבוהה על התוצר, וה־snippets עוזרים להתגבר על מורכבויות (שפות, מתמטיקה, מבנה).

## איך מתחילים

### מקדים (אדיטור ו־Copilot)
1. מתקינים VS Code.
2. נרשמים ל־GitHub Student Pack שמכיל גם GitHub Copilot Pro בחינם: [מדריך GitHub Student Pack](https://www.linkedin.com/feed/update/urn:li:activity:7322884180877418496/)
3. נכנסים ל־VS Code עם החשבון שקיבל את ההטבה.

### מסלול LaTeX (נבחן ב־macOS)
1. מתקינים MacTeX: [MacTeX](https://www.tug.org/mactex/morepackages.html)
2. מתקינים הרחבות ב־VS Code:
   - LaTeX Workshop
   - LaTeX language support
3. מפעילים את קיצורי הדרך (`latex.json`):
   - ב־VS Code פותחים Command Palette ומחפשים “Preferences: Configure User Snippets”.
   - בוחרים LaTeX ומדביקים את תוכן `latex.json` מכאן, או שמים את הקובץ בתיקיית ה־snippets של המשתמש.
4. פותחים את `testing.tex` ומקמפלים דרך LaTeX Workshop ליצירת `testing.pdf`.

### קבצי ביניים והתעלמות מגיט
בקובץ `.gitignore` נוסף סינון אוטומטי לקבצי ביניים של LaTeX: `*.aux`, `*.fdb_latexmk`, `*.fls`, `*.log`, `*.out`, `*.synctex.gz`. ניתן להשאיר `*.pdf` במעקב (ברירת מחדל), או להוסיפו ל־`.gitignore` במידת הצורך.

## עבודה דו־לשונית ב־LaTeX
- החלפת שפה בכל מקום במסמך באמצעות:
  - `\\selectlanguage{hebrew}` לעברית
  - `\\selectlanguage{english}` לאנגלית
- בטקסט מעורב (בתוך שורה) אפשר להשתמש בסביבת מתמטיקה כדי לייצב כיווניות כשצריך 2–3 תווים באנגלית.

## קיצורי דרך (snippets) שימושיים
ה־snippets ב־`latex.json` נכתבו כדי לחסוך זמן, גם עם מקשים בעברית. דוגמאות נבחרות:
- **שפות**: `en` → `\\selectlanguage{english}`, `he`/`hebrew` → `\\selectlanguage{hebrew}`
- **כותרות**: `se` → `\\section{...}`, `ss` → `\\subsection{...}`, `sss` → `\\subsubsection{...}`
- **ללא מספור**: `ns` → `\\section*{...}`, `nss` → `\\subsection*{...}`, `nsss` → `\\subsubsection*{...}`
- **רשימות**: `il` → `itemize`, `el` → `enumerate`
- **מתמטיקה**: `ma` → משוואה, `te` → `\\text{...}` בתוך מתמטיקה
- **עיצוב**: `bo`/`bt` → `\\textbf{...}`, `un` → `\\underline{...}`, `tc` → צבע טקסט
- **קישורים/תמונות**: `li`/`lio` לקישורים, `im`/`imo` לתמונות (מטפל אוטומטית בהחלפת שפה סביב הדמות)
- **מסמכים ודפים**: `newdoc` ל־Boilerplate דו־לשוני; `np` → `\\newpage`
- **נוספים**: `ver` → `verbatim`, `no` → `\\noindent`, `nl` → שורה חדשה

טיפ: חלק מהקיצורים קיימים גם ב"גרסת מקלדת עברית" כדי להקל בעת מעבר בין פריסות מקלדת.

## תקלות נפוצות וטיפים
- ערבוב RTL/LTR: אם הטקסט נראה הפוך/קופץ, החליפו לשפה הנכונה עם `\\selectlanguage{...}` או השתמשו בסביבת מתמטיקה למקטעים קצרים באנגלית.
- חבילות חסרות: ודאו ש־MacTeX מותקן ומעודכן; לעתים יש צורך בחבילת LaTeX נוספת.




