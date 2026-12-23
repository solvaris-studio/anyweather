<p align="center"><img src="docs/store/graphics/feature-he.png" width="720" alt="AnyWeather: כמה תחזיות, תשובה אחת ברורה ליום שלך"></p>

<h1 align="center">AnyWeather</h1>

<p align="center" dir="rtl"><b>כמה תחזיות, תשובה אחת ברורה ליום שלך.</b><br>אפליקציית מזג אוויר חינמית לאנדרואיד ולדפדפן, בעברית ובאנגלית.</p>

<p align="center">
  <a href="https://github.com/solvaris-studio/anyweather/releases/latest"><img src="https://img.shields.io/badge/Download-Android_APK-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="הורדת קובץ ההתקנה לאנדרואיד"></a>
</p>

<p align="center"><a href="README.md">English</a> · <b>עברית</b></p>

<p align="center">
  <img src="docs/store/screenshots/he-1-home.png" width="23%" alt="מסך הבית: מזג האוויר עכשיו והמלצות ליום">
  <img src="docs/store/screenshots/he-2-day.png" width="23%" alt="48 השעות הקרובות ומידת ההסכמה בין המודלים">
  <img src="docs/store/screenshots/he-3-compare.png" width="23%" alt="ארבעה מודלים בגרף אחד">
  <img src="docs/store/screenshots/he-4-week.png" width="23%" alt="עשרת הימים הקרובים">
</p>

<div dir="rtl">

## מה היא עושה

- **תשובות, לא רק מספרים.** מה ללבוש, האם לקחת מטרייה, שעה טובה להליכה או לריצה, והאם הכביסה תתייבש בחוץ.
- **ארבעה מודלים זה לצד זה** (ECMWF, ‏ICON, ‏GFS ו־UKMO), עם שורה פשוטה שאומרת עד כמה הם מסכימים. כשהם לא מסכימים, רואים את זה.
- **עכשיו, 48 שעות ועשרה ימים**, למקומות ששומרים.
- **איכות אוויר, אבק וקרינת UV.**
- **זמני שבת וחג** בישראל.
- **עובדת בלי אינטרנט** עם התחזית האחרונה שנטענה.
- **עברית ואנגלית**, עם תצוגה מלאה מימין לשמאל.

> **עדיין בפיתוח.** האזהרות הרשמיות של השירות המטאורולוגי כבר בנויות אבל עוד לא מופעלות, ולכן האפליקציה לא מציגה אזהרות. לאזהרות יש להשתמש בשירות הרשמי.

## התקנה

מורידים את קובץ ה־APK מ[הגרסה האחרונה](https://github.com/solvaris-studio/anyweather/releases/latest) ופותחים אותו בטלפון אנדרואיד. אנדרואיד יבקש לאשר התקנה שלא מחנות. הקובץ `SHA256SUMS.txt` שלידו מאפשר לבדוק את ההורדה.

## בנייה

נדרשים JDK 21 ו־Android SDK עם פלטפורמה 37.

</div>

```bash
./gradlew :shared:testAndroidHostTest :androidApp:assembleDebug :webApp:wasmJsBrowserDistribution
```

<div dir="rtl">

- מה הלאה: [ROADMAP.md](ROADMAP.md). מה השתנה: [CHANGELOG.md](CHANGELOG.md).
- תמונות, גופנים והרישיונות שלהם: [ASSETS.md](ASSETS.md).

AnyWeather נבנתה בעזרת AI ונסקרה בידי המפתח.

## רישיון

[Apache License 2.0](LICENSE). לגופנים יש רישיונות משלהם, ב־[ASSETS.md](ASSETS.md).

</div>

<!-- solvaris-links:start -->

---

<p align="center" dir="rtl">
  <b>נוצר על ידי Solvaris</b><br>
  <a href="https://solvaris-website.pages.dev/he/projects/anyweather/">דף הפרויקט</a> · <a href="https://solvaris-website.pages.dev/he/">עוד אפליקציות, משחקים ותוספים</a>
</p>

<p align="center">
  <a href="https://www.youtube.com/@solvaris-studio"><img src="https://img.shields.io/badge/YouTube-FF0000?logo=youtube&amp;logoColor=white" alt="YouTube"></a>
  <a href="https://www.instagram.com/sol.varis/"><img src="https://img.shields.io/badge/Instagram-E4405F?logo=instagram&amp;logoColor=white" alt="Instagram"></a>
  <a href="https://www.tiktok.com/@solvaris1"><img src="https://img.shields.io/badge/TikTok-000000?logo=tiktok&amp;logoColor=white" alt="TikTok"></a>
</p>

<p align="center" dir="rtl">
  הפרויקט חינמי. אם הוא עוזר לכם, אפשר לתמוך בפיתוח שלו:
</p>

<p align="center">
  <a href="https://ko-fi.com/solvaris1"><img src="https://img.shields.io/badge/Ko--fi-FF5E5B?logo=kofi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/solvaris"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?logo=buymeacoffee&amp;logoColor=black" alt="Buy Me a Coffee"></a>
  <a href="https://www.patreon.com/c/Solvaris"><img src="https://img.shields.io/badge/Patreon-FF424D?logo=patreon&amp;logoColor=white" alt="Patreon"></a>
</p>

<!-- solvaris-links:end -->
