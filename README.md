# Проектный менеджмент - практика

Материалы и результаты практики по проектированию программного продукта.

## Команда

- Мосалов Артём
- Александров Дмитрий

## О практике

В рамках практики нужно придумать программный проект, выбрать концепцию формальными методами, оценить объём и трудозатраты, построить календарный план. Фазы 2 и 4 - мета: объектом планирования становится собственная работа по фазам 3 и 5.

## Выбранная концепция

**A1 - AI Друг**: кроссплатформенный мини-апп-враппер над LLM с AI-персонажами, долговременной памятью и фримиум-монетизацией. Оба метода - нечёткий TOPSIS и чёткий коллективный МАИ - поставили эту концепцию на первое место.

## Фазы

| Фаза | Папка | Содержание | Статус |
|---|---|---|---|
| 1. Выбор концепции | `phases/phase1/` | ≥4 концепции и ≥4 критерия, трёхточечные оценки, TOPSIS и МАИ, сравнение результатов | завершена |
| 2. Распределение работы (мета) | `phases/phase2/` | декомпозиция работ фазы 3, экспертная оценка сложности, предпочтения, задача распределения, RACI | завершена |
| 3. Оценка проекта | `phases/phase3/` | ≥10 Use Cases, COSMIC FP и Use Case Points, коллективная оценка, покер, выводы | завершена |
| 4. Прогнозирование (мета) | `phases/phase4/` | декомпозиция работ фазы 5, трёхточечные оценки, две модели Монте-Карло | план |
| 5. Планирование | `phases/phase5/` | 20–25 задач, ресурсы, предшествование, эвристики, календарный план | план |

## Структура репозитория

```
project-management/
  README.md
  phases/
    phase1/
      README.md
      topsis-and-mai-calculation.xlsx
      phase-1.docx
    phase2/
      README.md
      phase2-distribution.xlsx
      phase-2.docx
      phase2_tasks.json
      phase2_results.json
      phase2_calc.py
      make_phase2_xlsx.py
      make_phase2_docx.py
    phase3/
      README.md
      phase3-estimation.xlsx
      phase-3.docx
      usecases.json
      phase3_results.json
      phase3_delphi.json
      phase3_calc.py
      make_phase3_xlsx.py
      make_phase3_docx.py
      make_phase3_puml.py
      puml/
        usecases-all.puml
        uc-01.puml ... uc-15.puml
        png/
          usecases-all.png
          uc-01.png ... uc-15.png
```

## Материалы фазы 1

- [Отчёт по фазе 1](phases/phase1/README.md)
- [Книга расчётов TOPSIS и МАИ](phases/phase1/topsis-and-mai-calculation.xlsx)
- [Word-версия отчёта](phases/phase1/phase-1.docx)

## Материалы фазы 2

- [Отчёт по фазе 2](phases/phase2/README.md)
- [Книга расчётов распределения](phases/phase2/phase2-distribution.xlsx)
- [Word-версия отчёта](phases/phase2/phase-2.docx)

## Материалы фазы 3

- [Отчёт по фазе 3](phases/phase3/README.md)
- [Книга оценок](phases/phase3/phase3-estimation.xlsx)
- [Word-версия отчёта](phases/phase3/phase-3.docx)
- [Общая диаграмма Use Cases (PlantUML)](phases/phase3/puml/usecases-all.puml)
- [Диаграммы Use Cases в PNG](phases/phase3/puml/png/)

## Статус

Фазы 1–3 завершены. Следующая — фаза 4: декомпозиция работ фазы 5 и прогнозирование
двумя моделями Монте-Карло.
