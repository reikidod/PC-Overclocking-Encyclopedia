# Раздел 2. Платформы AMD AM4 и AM5

В этой главе собраны общие принципы настройки AMD AM4 и AM5. Числовые диапазоны из материалов сообщества приведены только как примеры и не являются гарантированно безопасными или применимыми к каждому CPU и плате. Для проверки используйте [документацию AMD Ryzen Master](https://docs.amd.com/r/en-US/68886-ryzen-master-user-guide/CPU?contentId=ZHHNpH3fA9FExEEipQ4tgQ).

## 2.1. Синхронизация FCLK / UCLK / MCLK

### AM4 (Zen 2 / Zen 3)

На AM4 часто стремятся к синхронному режиму 1:1:1 — MCLK = UCLK = FCLK. Достижимая частота FCLK зависит от экземпляра CPU, платы, BIOS и числа модулей; отдельные значения могут не проходить тренировку, тогда как соседние работают. См. [AMD Ryzen Master User Guide](https://docs.amd.com/r/en-US/68886-ryzen-master-user-guide/CPU?contentId=ZHHNpH3fA9FExEEipQ4tgQ) и [Corsair Ryzen 3000 Memory Overclocking Guide](https://downloads.corsair.com/Files/Memory/Ryzen3000_MemoryOverclockingGuide_v2.pdf).

### AM5 (Zen 4 / Zen 5)

Для DDR5 на AM5 выбор соотношения MCLK, UCLK и FCLK зависит от контроллера, BIOS и частоты памяти. Режимы 1:1 и 1:2 необходимо проверять на конкретной платформе; см. [AMD Ryzen Master User Guide](https://docs.amd.com/r/en-US/68886-ryzen-master-user-guide/CPU?contentId=ZHHNpH3fA9FExEEipQ4tgQ).

## 2.2. PBO и кривая напряжения

В профильных материалах приведены ориентиры PPT/TDC/EDC, Curve Optimizer и напряжений SoC/шин для нескольких групп AM4 и AM5. Эти значения нельзя переносить между процессорами как готовый профиль: пределы зависят от модели, охлаждения, BIOS и экземпляра кристалла.

Особое внимание уделяется:
- раздельной настройке Curve Optimizer по ядрам;
- контролю Effective Clock, температур и результатов тестов;
- соотношению VSOC, VDDG и VDDP;
- возможному эффекту чрезмерно высокого EDC на Ryzen 5000.

## 2.3. Особенности X3D

В линейке Ryzen выделяются разные поколения X3D с отличиями в тепловом поведении и доступности ручного разгона в тепловом поведении и доступности ручного разгона. Конкретные ограничения зависят от модели и версии BIOS. Перед настройкой X3D проверяйте официальные спецификации AMD и документацию платы.

## Контроль перед применением

- Уточнить точную модель CPU и поколение архитектуры.
- Проверить доступные параметры BIOS именно на своей плате.
- Не повышать напряжение ради одной только частоты.
- Сверять Effective Clock и производительность, а не только заданный множитель.
- Проверять стабильность памяти до настройки ядер.


## Источники и техническая документация

- AMD — [Ryzen Master User Guide](https://docs.amd.com/r/en-US/68886-ryzen-master-user-guide/CPU?contentId=ZHHNpH3fA9FExEEipQ4tgQ).
- AMD — [Curve Optimizer FAQ](https://www.amd.com/content/dam/amd/en/documents/products/software-tools/faq-curve-optimizer.pdf).
- Corsair — [Ryzen 3000 Series Memory Overclocking Guide](https://downloads.corsair.com/Files/Memory/Ryzen3000_MemoryOverclockingGuide_v2.pdf).
