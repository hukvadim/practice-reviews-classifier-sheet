# AGENTS.md — Розібрати 100 відгуків про кав'ярню: що хвалять і що лають

Завдання DevGuide: https://devguide.com.ua/practice/reviews-classifier-sheet · starter v1.0.0 · категорія: ai

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- complete-data: У результаті 100 унікальних ID і жодного пропущеного відгуку.
- valid-labels: Теми й тональність відповідають заданому списку.
- evidence: Для кожного рядка є коротка точна цитата з відгуку.
- manual-sample: 20 випадково вибраних відгуків перевірено вручну; ціль не більше трьох розбіжностей.
- multi-topic: Правило для кількох тем та іронії записане й застосоване.
- chart-report: Діаграма і висновок містять числа, які збігаються з таблицею.

Паспорт: `task.slug` = `reviews-classifier-sheet`, `task.version` = `1.0.0`.
