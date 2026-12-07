# Раздел 6 — расположение настроек BIOS

Пути меню ниже воспроизводят таблицу исходного справочника редакции 4.0. Производитель может менять расположение и названия пунктов в зависимости от модели и версии BIOS.

| Параметр | MSI Click BIOS 5 | ASUS UEFI BIOS | Gigabyte Easy / Advanced | ASRock UEFI |
|---|---|---|---|---|
| PBO / Curve Optimizer | OC → Advanced CPU Configuration → AMD Overclocking | Ai Tweaker → Precision Boost Overdrive | Tweaker → AMD Overclocking → PBO | Advanced → AMD Overclocking → PBO |
| LLC | DigitALL Power: Mode 1 (макс.) → Mode 8 (мин.); исходный оптимум Mode 4–5 | DIGI+ VRM: Level 7/8 (макс.) → Level 1 (мин.); исходный оптимум Level 4–5 | Advanced Voltage: Extreme / Turbo → High → Medium → Low | OC Tweaker → Voltage: Level 1 (макс.) → Level 5 (мин.); исходный оптимум Level 2–3 |
| CPPC / Preferred Cores | OC → Advanced CPU Configuration → AMD CBS → CPU Common Options | Advanced → AMD CBS → CPU Common Options | Settings → AMD CBS → CPU Common Options | Advanced → AMD CBS → CPU Common Options |
| Gear Down Mode / RTT | OC → Advanced DRAM Configuration | Ai Tweaker → DRAM Timing Control | Tweaker → Advanced Memory Settings | OC Tweaker → DRAM Timing Configuration |

## Дублирование AMD Overclocking

Исходник предупреждает: на платах ASUS и Gigabyte настройки PBO могут присутствовать как в основном разделе разгона платы, так и в инженерном разделе Settings → AMD Overclocking. Автор исходника рекомендует вводить значения только в одном меню, а второе оставлять Auto, чтобы избежать конфликтов.

Перед применением:
- проверьте руководство к точной модели платы;
- убедитесь, что названия меню совпадают с вашей версией BIOS;
- сохраните исходные значения;
- не задавайте противоречивые параметры в дублирующихся разделах.
