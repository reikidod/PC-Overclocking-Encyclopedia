# Раздел 3. Платформы Intel LGA1700 и LGA1851

В этой главе собраны принципы настройки Intel LGA1700 и LGA1851. Частоты и параметры из пользовательских разгонных отчётов не следует применять без проверки актуального BIOS, микрокода и рекомендаций Intel для конкретной модели. См. [официальное обновление Intel по Vmin Shift](https://community.intel.com/t5/Blogs/Tech-Innovation/Client/Intel-Core-13th-and-14th-Gen-Desktop-Instability-Root-Cause/post/1633239).

## 3.1. Raptor Lake (13-е и 14-е поколения)

Для процессоров Intel 13-го и 14-го поколений учитывайте официальные рекомендации по BIOS, микрокоду и настройкам по умолчанию. См. [обновление Intel по Vmin Shift](https://community.intel.com/t5/Blogs/Tech-Innovation/Client/Intel-Core-13th-and-14th-Gen-Desktop-Instability-Root-Cause/post/1633239):
1. Установить BIOS с соответствующим актуальным микрокодом.
2. Проверить наличие и смысл параметра IA VR Voltage Limit.
3. Не оставлять токовые и энергетические лимиты бездумно в Unlimited.

В документе приведены конкретные ориентиры по IA VR Voltage Limit, ICCMax и PL1/PL2. Перед использованием сверяйте их с актуальными рекомендациями Intel и производителя платы: значения могут различаться по CPU, SKU, BIOS и профилю питания.

## 3.2. CEP и андервольтинг

CEP (Current Excursion Protection) может влиять на поведение процессора при изменении напряжения. При настройке следует оценивать не только стабильность, но и фактическую производительность после изменения напряжения.

Для диагностики сравнивайте:
- результат Cinebench R23 до и после изменения;
- фактическую частоту и напряжение под одинаковой нагрузкой;
- температуры и потребление;
- отсутствие ошибок и неожиданных ограничений.

Отключение защитных механизмов не является универсальной рекомендацией и может повышать риск нестабильности или деградации.

## 3.3. Ring Bus, D2D и NGU

профильные технические руководства рассматривает Ring/Uncore на LGA1700 и межкристальные шины D2D/NGU у Core Ultra 200S. Доступность и пределы частот зависят от конкретного CPU, платы, охлаждения и памяти.

Не переносите частоты из разгонных отчётов как готовую настройку. Изменяйте параметры постепенно и измеряйте реальный эффект в приложениях, для которых настраивается система.


## Источники и техническая документация

- Intel — [13th/14th Gen Desktop Processor Vmin Shift Instability Update](https://community.intel.com/t5/Blogs/Tech-Innovation/Client/Intel-Core-13th-and-14th-Gen-Desktop-Instability-Root-Cause/post/1633239).
- Intel — [Intel Default Settings guidance](https://community.intel.com/t5/Processors/Intel-Default-Settings/td-p/1598895).
- Intel — [Processor specifications](https://www.intel.com/content/www/us/en/products/details/processors.html).
