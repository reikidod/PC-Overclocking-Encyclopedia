# Раздел 8 — оптимизация Windows для задержки и FPS

Этот раздел воспроизводит направления настройки из профильных технических руководств редакции 4.0. Численные проценты прироста из профильных источников не являются гарантией для вашей системы. Изменения, снижающие безопасность или надёжность, требуют отдельного обоснования.

## Двухчиплетные X3D

Для Ryzen 9 7900X3D / 7950X3D / 9950X3D профильные источники рекомендует:
- схему питания Balanced («Сбалансированная»);
- актуальный драйвер чипсета AMD с AMD 3D V-Cache Performance Optimizer;
- включённую Xbox Game Bar для распознавания игрового процесса и парковки неигрового чиплета.

План «Максимальная производительность» не является универсально оптимальным для двухчиплетных X3D: поведение парковки зависит от поколения CPU, драйвера чипсета, Xbox Game Bar и сборки Windows. Проверяйте рекомендации AMD для своей модели и измеряйте результат до и после изменения.

## VBS / Memory Integrity

профильные источники утверждает, что VBS / Memory Integrity может влиять на производительность и задержку памяти, и приводит проценты. Это зависит от конфигурации и версии Windows; такие числа нельзя переносить на все системы.

Отключение Memory Integrity снижает уровень защиты Windows. Не отключайте функцию только ради предполагаемого FPS: сравните измерения и оцените риски безопасности.

## Above 4G Decoding / Resizable BAR

В профильные источникие предлагается включить Above 4G Decoding и Re-Size BAR Support в BIOS. Польза зависит от видеокарты, драйвера, платы и игры. Проверьте поддержку устройства и корректную работу после изменения.

## MSI Mode Utility

профильные источники предлагает проверить режим MSI (Message Signaled Interrupts) для видеокарты с помощью MSI Mode Utility v3, запущенной от имени администратора, и приводит варианты приоритета Undefined / Normal. Менять режим прерываний следует только при понимании драйвера и возможности отката: некорректная настройка может вызвать нестабильность.

## HPET и useplatformclock

В профильные источникие рекомендуется не отключать аппаратный таймер вручную в диспетчере устройств, а проверить BCD на наличие принудительного useplatformclock. Для просмотра указанная команда:

```cmd
bcdedit /enum
```

В профильные источникие также указана команда удаления параметра:

```cmd
bcdedit /deletevalue useplatformclock
```

Не выполняйте изменение BCD автоматически. Сначала убедитесь, что параметр действительно установлен принудительно, и создайте точку восстановления/план отката.


## Источники и техническая документация

- Microsoft — [VBS overview](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-vbs).
- Microsoft — [Memory integrity](https://learn.microsoft.com/en-us/windows/security/hardware-security/enable-virtualization-based-protection-of-code-integrity).
- Microsoft — [BCDEdit](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit).
- AMD — [Chipset Drivers](https://www.amd.com/en/support/download/drivers.html).
- NVIDIA — [Resizable BAR support](https://www.nvidia.com/en-us/geforce/news/geforce-rtx-30-series-resizable-bar-support/).
