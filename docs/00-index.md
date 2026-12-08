# Содержание — редакция 5.0 Final

Актуальная структура повторяет пользовательский PDF **PC Tuning and Overclocking Guide v5.0 (Final)**. Руководство состоит из пяти разделов.

## Раздел 1. Физика плат, ревизии PCB и организация памяти

Файл: [01-pcb-memory-topology.md](01-pcb-memory-topology.md)

- Топологии 1DPC (Direct), Daisy Chain и T-Topology.
- Рекомендуемое расположение двух и четырёх DIMM.
- Single Rank / Dual Rank и Rank/Bank Interleaving.
- Ревизии PCB и особенности микросхем памяти.
- Температурная зависимость IC и необходимость индивидуальной проверки.

## Раздел 2. Методология разгона DDR4 и стабилизация шины

Файл: [02-ddr4-tuning.md](02-ddr4-tuning.md)

- Синхронный режим MCLK = FCLK = UCLK (1:1:1).
- Напряжения SoC, VDDP, VDDG как ориентиры исходника.
- Первичные тайминги и формулы tRAS/tRC.
- Вторичные и третичные тайминги: tRRD, tFAW, tWTR, tWR, tRTP, SCL.
- Баланс tREFI/tRFC и температурная стабильность.
- Gear Down Mode Disabled, Command Rate 1T, Setup Times и терминация.
- Скрытая деградация производительности при слишком жёстких настройках.

## Раздел 3. Оптимизация Ryzen: PBO + Per-Core Curve Optimizer

Файл: [03-ryzen-pbo-co.md](03-ryzen-pbo-co.md)

- PBO вместо фиксированной частоты как один из сценариев настройки.
- PPT/TDC/EDC, Boost Clock Override и Scalar.
- CPPC preferred cores.
- Индивидуальный Negative Curve Optimizer по группам ядер.
- Проверка Effective Clock, WHEA, температур и однопоточных нагрузок.

## Раздел 4. Снижение задержек ОС и изоляция прерываний

Файл: [04-windows-latency.md](04-windows-latency.md)

- Анализ топологии USB через USB Device Tree Viewer.
- XHCI IMOD и проверка частоты опроса устройств.
- MSI Mode и Interrupt Affinity.
- Reserved CPU Sets.
- Timer Resolution и системные запросы таймера.
- Энергосбережение USB/PCIe.
- Очередь рендера GPU и ограничение FPS.

## Раздел 5. Протокол стресс-тестирования и объективного бенчмаркинга

Файл: [05-testing-benchmarking.md](05-testing-benchmarking.md)

- Матрица проверки ОЗУ, ОЗУ под нагревом GPU, CPU PBO/CO, питания и охлаждения.
- Intel Memory Latency Checker.
- PresentMon / FrameView: 1% Low, 0.1% Low, PC Latency и frametime.
- MouseTester.
- Сохранение BIOS-профилей и журнал тестирования.

## Важное примечание

Все конкретные значения в главах помечены как ориентиры, перенесённые из PDF v5.0. Они не гарантируют стабильность и не являются универсально безопасными настройками. Проверяйте применимость к конкретному CPU, материнской плате, памяти, GPU, версии BIOS и ОС.

Файлы с прежней структурой (AMD/Intel reference, GPU, BIOS, Windows, recovery и другие главы редакции 4.0) оставлены в репозитории как исторические материалы. Актуальная навигация v5.0 на них не ссылается.
