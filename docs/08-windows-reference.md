# Раздел 8 — оптимизация Windows для задержки и FPS

Этот раздел описывает параметры Windows, которые иногда проверяют при диагностике задержек и производительности. Универсального процента прироста нет: результат зависит от CPU, драйверов, версии Windows и приложений. Изменения, снижающие безопасность или надёжность, требуют отдельного обоснования.

## Двухчиплетные X3D

Для двухчиплетных Ryzen X3D проверьте актуальные рекомендации AMD по драйверу чипсета, планировщику и Xbox Game Bar. Конкретное поведение зависит от модели и версии ПО.
- схему питания Balanced («Сбалансированная»);
- актуальный драйвер чипсета AMD с AMD 3D V-Cache Performance Optimizer;
- включённую Xbox Game Bar для распознавания игрового процесса и парковки неигрового чиплета.

План «Максимальная производительность» не является универсально оптимальным для двухчиплетных X3D: поведение парковки зависит от поколения CPU, драйвера чипсета, Xbox Game Bar и сборки Windows. Проверяйте рекомендации AMD для своей модели и измеряйте результат до и после изменения.

## VBS / Memory Integrity

VBS и Memory Integrity являются функциями безопасности Windows. Их влияние на производительность зависит от нагрузки и конфигурации; Microsoft описывает назначение и настройку в документации ниже. Это зависит от конфигурации и версии Windows; такие числа нельзя переносить на все системы.

Отключение Memory Integrity снижает уровень защиты Windows. Не отключайте функцию только ради предполагаемого FPS: сравните измерения и оцените риски безопасности.

## Above 4G Decoding / Resizable BAR

Above 4G Decoding и Resizable BAR включайте только при поддержке видеокарты, платы, BIOS и драйвера; совместимость проверяйте по документации производителя GPU и платы. Польза зависит от видеокарты, драйвера, платы и игры. Проверьте поддержку устройства и корректную работу после изменения.

## MSI Mode Utility

Режим MSI (Message Signaled Interrupts) и приоритет прерываний меняйте только при наличии конкретной диагностической причины и понимании драйвера. Для Windows используйте документацию Microsoft по [Interrupt Affinity](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/interrupt-affinity-and-priority). Менять режим прерываний следует только при понимании драйвера и возможности отката: некорректная настройка может вызвать нестабильность.

## HPET и useplatformclock

Не отключайте аппаратный таймер вручную. Если диагностируете параметры BCD, сначала проверьте, задан ли useplatformclock принудительно, и изучите документацию [Microsoft BCDEdit](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/bcdedit). Для просмотра указанная команда:

```cmd
bcdedit /enum
```

Если параметр действительно был задан вручную и требуется его удалить, команда BCDEdit выглядит так:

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
