# Раздел 5 — ProcODT, RTT и четыре модуля

> Таблица содержит примеры стартовых ориентиров для AM4 из материалов сообщества. Это не универсальные настройки: нагрузка на контроллер зависит от числа рангов, разводки платы, CPU и модулей. Сверяйтесь с [MemTestHelper DDR4 OC Guide](https://github.com/integralfx/MemTestHelper/blob/oc-guide/DDR4%20OC%20Guide.md) и руководством своей платы.

| Конфигурация | ProcODT | RTT_NOM | RTT_WR | RTT_PARK | Command Rate / GDM |
|---|---:|---|---|---|---|
| 2×8 ГБ Single Rank | 36.9–43.6 Ом | Disabled | Disabled (или RZQ/3) | RZQ/5 (48 Ом) | GDM Enabled (или 1T при AddrCmdSetup 56) |
| 2×16 / 2×32 ГБ Dual Rank | 40.0–48.0 Ом | RZQ/7 (34 Ом) | RZQ/3 (80 Ом) | RZQ/1 (240 Ом) | GDM Enabled |
| 4×8 ГБ Single Rank | 43.6–53.3 Ом | RZQ/7 (34 Ом) | RZQ/3 (80 Ом) | RZQ/1 (240 Ом) | GDM Enabled (или 2T при сбоях старта) |

## CAD_BUS

профильные технические руководства приводит стартовую связку ClkDrvStren / AddrCmdDrvStren / CsOdtDrvStren / CkeDrvStren:

- Для большинства плат AM4: 24-20-24-24.
- Для Dual Rank / 4 DIMM иногда помогает 24-24-24-24.

В некоторых пользовательских профилях встречаются Power Down Mode = Disabled и BankGroupSwapAlt = Enabled, однако влияние этих параметров зависит от платы, BIOS и конфигурации памяти. См. [MemTestHelper DDR4 OC Guide](https://github.com/integralfx/MemTestHelper/blob/oc-guide/DDR4%20OC%20Guide.md) и руководство производителя платы. Их применимость и стабильность следует проверять на конкретной системе.

## Практический порядок

1. Установить тип модулей, количество рангов и используемые слоты.
2. Начинать с Auto или штатного профиля.
3. Менять сопротивления последовательно и сохранять рабочие профили.
4. Проверять не только нагрузку, но и тренировку памяти, холодный запуск и перезапуск.
5. При сбоях старта вернуть последнее подтверждённое значение.


## Источники и техническая документация

- MemTestHelper — [DDR4 OC Guide](https://github.com/integralfx/MemTestHelper/blob/oc-guide/DDR4%20OC%20Guide.md): сигнальные параметры и настройка памяти.
- RAMGuide — [Advanced PCB DDR4](https://github.com/RAMGuide/TheRamGuide-WIP-/blob/main/Advanced%20PCB%20DDR4.md): топология и особенности разводки.
- Руководство производителя материнской платы — источник для конкретных настроек BIOS и ограничений.
