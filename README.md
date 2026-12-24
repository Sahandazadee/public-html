# Public HTML Project Pages

| Project | Folder | URL | Notes |
|---------|--------|-----|-------|
| Hello Sahand | hello-sahand/ | [open](https://sahandazadee.github.io/public-html/hello-sahand/) | — |
| Distance Sensor PCB | distance-sensor-pcb/ | [open](https://sahandazadee.github.io/public-html/distance-sensor-pcb/) | — |
| PCB Routing Guide | distance-sensor-pcb/routing-guide.html | [open](https://sahandazadee.github.io/public-html/distance-sensor-pcb/routing-guide.html) | — |
| Peyksafar | peyksafar/ | [open](https://sahandazadee.github.io/public-html/peyksafar/) | — |
| Project Structure Generator | project-structure-generator/ | [open](https://sahandazadee.github.io/public-html/project-structure-generator/) | — |
| Habit Tracker | habit-tracker/ | [open](https://sahandazadee.github.io/public-html/habit-tracker/) | — |
| Perry Clock | perry-clock/ | [open](https://sahandazadee.github.io/public-html/perry-clock/) | — |
| Digital Clock | digital-clock/ | [open](https://sahandazadee.github.io/public-html/digital-clock/) | — |
| NPPE Game | nppe-game/ | [open](https://sahandazadee.github.io/public-html/nppe-game/) | — |
| 3D Simulator | 3dsimulator/ | [open](https://sahandazadee.github.io/public-html/3dsimulator/) | — |
| Phil's Lab PCB Rules | github.com/Sahandazadee/pcb-rules | [open](https://sahandazadee.github.io/pcb-rules/) | منتقل شد به ریپوی جدا |
| **KiCad 9 Tutorial** | kicad-9-tutorial/ | [open](https://sahandazadee.github.io/public-html/kicad-9-tutorial/) | 11 درس، FA/EN |
| **C برای میکروکنترلر** | c-az-sefr/ | [open](https://sahandazadee.github.io/public-html/c-az-sefr/) | 39 درس + جعبه‌ابزار، واژه‌نامه، برگه خلاصه، عیب‌یابی و منابع؛ C از صفر تا رجیستر و وقفه روی STM32 و ESP32 (ESP-IDF)؛ فارسی RTL؛ همه کدها با کامپایلر واقعی وارسی شده‌اند |
| **ESP32 Persian Masterclass** | esp32-masterclass/ | [open](https://sahandazadee.github.io/public-html/esp32-masterclass/) | 24 درس ESP32 از صفر تا IoT (کارگاه عملی، موتورها، FreeRTOS/OTA، همه مدل‌های ESP32) + نقشه پایه، واژه‌نامه، جعبه‌ابزار و لیست خرید، برگه خلاصه PDF؛ دوزبانه فارسی و انگلیسی با دکمه تغییر زبان |
| **MY PUZZLE** | my-puzzle/ | [open](https://sahandazadee.github.io/public-html/my-puzzle/) | بازی پازل سه‌بعدی: ۱۰ عکس، ۵۴/۹۶/۱۵۰ قطعه، روبیک ۱۰×۱۰ با امتیاز؛ انگلیسی |
| **job-finder (ورود)** | job-finder/ | [open](https://sahandazadee.github.io/public-html/job-finder/) | دکمهٔ ورود به وب‌اپ خصوصی جست‌وجوی کار؛ بدون داده |
| **Toile** | toile/ | [open](https://sahandazadee.github.io/public-html/toile/) | ماشین حساب سود فروش سهام، صندوق، طلا و بیت‌کوین؛ انگلیسی و فارسی؛ داده‌ها فقط روی دستگاه هر کاربر |

---

## Structure

Each project gets its own folder:
```
public-html/
  PROJECTNAME/
    index.html
```

Original files stay in their private repos.
Only copies live here for public rendering via GitHub Pages.

## Rule (CRITICAL)

This README table must ALWAYS exactly mirror the HTML files in each folder —
every `.html` page gets exactly one row. No missing rows, no dead links.

Every time an HTML file is added / renamed / removed in any project folder:
1. Update this README table in the SAME commit (add/rename/remove the row)
2. Use a descriptive page name (not "index"), and the github.io URL
3. Verify each linked file actually exists before committing
4. Add the github.io link in the project's private repo README too
