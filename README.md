# OnlineCourse — Онлайн курс сайты

**Ештеңе орнатпайсыз.** Тек браузер керек.

## Қалай ашу

### 1-ші әдіс (ең оңай)
`САЙТТЫ_АШУ.bat` файлын екі рет басыңыз — сайт браузерде ашылады.

### 2-ші әдіс
`index.html` файлын екі рет басыңыз (Chrome, Edge, Firefox).

## Беттер

| Бет | Файл |
|-----|------|
| Басты | index.html |
| Курстар | courses.html |
| Курс | course.html?id=1 |
| Кабинет | dashboard.html |
| Төлем | payment.html |
| Админ | admin.html |
| Байланыс | contact.html |
| FAQ | faq.html |

## Demo кіру

| | Email | Құпия сөз |
|---|-------|-----------|
| Студент | student@onlinecourse.kz | student123 |
| Админ | admin@onlinecourse.kz | admin123 |

## Мүмкіндіктер

- Курстар, пікірлер, мұғалімдер
- Промокод: `STUDENT10`, `WELCOME2026`, `DESIGN20`
- Кіру / тіркелу (браузерде сақталады)
- Төлем (демо)
- Қазақ / орыс тілі (KZ/RU батырмасы)
- Қараңғы режим (🌙)
- WhatsApp және Telegram сілтемелері

## Қалта құрылымы

```
проект/
  index.html      ← басты бет
  courses.html
  dashboard.html
  css/style.css
  js/data.js      ← курстар деректері
  js/app.js       ← жалпы функциялар
  САЙТТЫ_АШУ.bat
```

---

>Eski React нұсқасы `src/` қалтасында қалған болуы мүмкін — ол **қажет емес**, npm орнатпай-ақ жоғарыдағы HTML файлдарын қолданыңыз.
