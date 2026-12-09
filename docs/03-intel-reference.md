# Раздел 3 — расширенная справка Intel LGA1700 / LGA1851

> Числовые значения ниже — выдержка из профильных технических руководств редакции 4.0, а не персональный профиль или универсальные рекомендации. Особенно важно проверять актуальный BIOS и микрокод.

## Raptor Lake: Vmin Shift

Для Core i7/i9 13-го и 14-го поколений Intel публиковала рекомендации по обновлению BIOS и настройкам по умолчанию. Начните с официального [обновления Intel о нестабильности Vmin Shift](https://community.intel.com/t5/Blogs/Tech-Innovation/Client/Intel-Core-13th-and-14th-Gen-Desktop-Instability-Root-Cause/post/1633239):
1. Обновить BIOS с микрокодом 0x12B или новее (проверьте актуальные примечания Intel и производителя платы).
2. Найти IA VR Voltage Limit в Internal CPU Power Management / CPU VR Settings. В прежних материалах сообщества встречались 1380–1400 мВ.
3. Ограничить ICCMax: 307 А для i7; 307–400 А для i9 (не оставлять Unlimited 511 А).
4. Установить PL1 = PL2 в диапазоне 180–253 Вт с учётом охлаждения.

Эти значения не заменяют актуальные рекомендации Intel и производителя платы. Применяйте профиль BIOS, предназначенный для точной модели CPU.

## CEP и андервольтинг

CEP (Current Excursion Protection) может влиять на фактическую производительность при снижении напряжения. техническая документация предупреждает о возможном снижении производительности при использовании Global Core SVID Voltage (Adaptive Offset) с включённым CEP.

На некоторых платах для настройки напряжения используют AC Loadline / DC Loadline и LLC. Связь между VID и фактическим VCore зависит от реализации платы и BIOS. Не отключайте IA CEP и другие аппаратные защиты без понимания последствий и подтверждения рекомендаций производителя. Не отключайте аппаратные защиты без понимания последствий и проверки рекомендаций производителя.

Проверяйте Cinebench R23 до и после изменения: отсутствие BSOD само по себе не доказывает сохранение производительности.

## Ring Bus / Uncore

В источнике указано, что Ring связывает P-ядра, E-ядра и L3. Для LGA1700 приводятся:
- базовый диапазон 3800–4000 МГц;
- 4500–4800 МГц как пример повышенного значения;
- до 5000 МГц при отключённых E-ядрах.

Повышение Ring Ratio может менять задержку кэша и производительность, однако эффект зависит от CPU, памяти, напряжения и стабильности. Сверяйте доступные параметры с [официальными спецификациями Intel](https://www.intel.com/content/www/us/en/products/details/processors.html).

## Core Ultra 200S / Arrow Lake / LGA1851

Core Ultra 200S использует архитектуру с межкристальными соединениями. Частоты D2D и NGU зависят от CPU, платы, BIOS, охлаждения и памяти; не воспринимайте частные разгонные результаты как спецификацию.
- D2D (Die-to-Die): от 2.1 до 3.0–3.2 ГГц;
- NGU (Next Generation Uncore): от 2.6 до 3.2–3.4 ГГц;
- DDR5: 7200–8200+ MT/s в Gear 2.

Это ориентиры из технической документации, не гарантированные частоты для любого экземпляра.


## Источники и техническая документация

- Intel — [13th/14th Gen Desktop Processor Vmin Shift Instability Update](https://community.intel.com/t5/Blogs/Tech-Innovation/Client/Intel-Core-13th-and-14th-Gen-Desktop-Instability-Root-Cause/post/1633239).
- Intel — [Intel Default Settings guidance](https://community.intel.com/t5/Processors/Intel-Default-Settings/td-p/1598895).
- Intel — [Processor specifications](https://www.intel.com/content/www/us/en/products/details/processors.html).
