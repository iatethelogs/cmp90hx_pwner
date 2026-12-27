```text
  ____   __  __   ____     ___     ___    _   _  __  __
 / ___| |  \/  | |  _ \   / _ \   / _ \  | | | | \ \/ /
| |     | |\/| | | |_) | | (_) | | | | | | |_| |  \  /
| |___  | |  | | |  __/   \__, | | |_| | |  _  |  /  \
 \____| |_|  |_| |_|        /_/   \___/  |_| |_| /_/\_\

      ____   __        __  _   _   _____   ____
     |  _ \  \ \      / / | \ | | | ____| |  _ \
     | |_) |  \ \ /\ / /  |  \| | |  _|   | |_) |
     |  __/    \ V  V /   | |\  | | |___  |  _ <
     |_|        \_/\_/    |_| \_| |_____| |_| \_\

```

Инструмент для CMP 90HX с независимыми действиями: установка compute unlock, ручное включение PCIe Gen2 и ручное включение P2P.

## Совместимость

- NVIDIA CMP 90HX (`10de:220d`)
- Ubuntu 20.04 / 22.04 / 24.04
- Debian 11 / 12
- NVIDIA driver 610.43.03
- Secure Boot должен быть отключен

![developers](images/main.jpg)

## Главное меню

```text
1) COMPUTE UNLOCK
2) PCIe GEN2
3) ENABLE P2P
4) VERIFY
5) INSTALL CUDA TOOLKIT
6) INSTALL 4-BEEP AT START
7) INSTALL FAN/GPU HELPERS
8) UNINSTALL
9) INSTALL NVIDIA PSTATED
0) EXIT
```
![mainmenu](images/menu.jpg)


### COMPUTE UNLOCK

Устанавливает NVIDIA 610.43.03, активирует патченный драйвер и проверяет снятие вычислительных ограничений.

При первом запуске скрипт блокирует `nouveau`. Если `nouveau` уже был загружен и не смог выгрузиться, Compute Unlock может завершиться сообщением:

`nouveau is still loaded. Reboot once, then run installer again.`

Это ожидаемое поведение. Перезагрузите сервер, снова запустите `cmp90hxpwner.sh` и повторите `COMPUTE UNLOCK`. После перезагрузки блокировка `nouveau` уже будет действовать.



### PCIe GEN2

Последовательно обрабатывает обнаруженные CMP 90HX, пытается включить PCIe Gen2 и после завершения проверяет фактическое состояние PCIe link.

Не пугайтесь, если отдельные попытки во время прохода завершаются `FAIL`. Скрипт использует несколько способов включения Gen2 для каждой карты, поэтому промежуточная неудача сама по себе не означает, что итоговый проход не сработает.

Не ориентируйтесь на промежуточный результат. Даже если после первого прохода, например, 4 из 5 карт уже работают в Gen2, работа ещё не закончена: скрипт выполнит дополнительные проходы для оставшихся карт и затем повторно проверит весь набор GPU.

Не прерывайте программу после первых успешных карт. Дождитесь полного завершения всех проходов и именно итогового результата в логе:

`SUCCESS: GEN2 all/all`

или окончательного сообщения о неудаче.

На системе с несколькими CMP 90HX полный процесс может занимать около 20–30 минут.

Если после полного прохода Gen2 включился не на всех картах, перезагрузите сервер и повторите `PCIe GEN2`. Состояние карт после загрузки может отличаться, поэтому иногда может потребоваться несколько циклов перезагрузки и повторного запуска.

Если появляются явно нетипичные ошибки, карты пропадают из системы или повторные запуски начинают вести себя некорректно, полностью выключите и обесточьте сервер на несколько минут. Это позволяет полностью сбросить состояние GPU. После этого включите сервер и попробуйте снова.

После того как Compute Unlock и Gen2 стабильно работают, я не рекомендую выключать или перезагружать сервер без необходимости. Compute Unlock сохраняется, но PCIe Gen2 после каждой загрузки нужно включать заново.

### ENABLE P2P

**Экспериментальный BAR1 P2P.** Встроенный патч 0200 восстановлен по исходникам драйвера NVIDIA 610.43.03, на котором 28.09.2026 успешно прошёл двунаправленный CUDA SM read и 27.12.2026 NInfer обнаружил P2P между всеми пятью CMP 90HX. Патч содержит девять изменений в трёх файлах; штатные значения в `kernel_bif.c` не меняются. BAR1 выбирается параметром `RMPcieP2PType=1` только при ENABLE P2P.

При COMPUTE UNLOCK патч 0200 применяется после 0014/0015 и перед Gen2-патчами 0016/0017, в одном модуле. На проверенном сентябрьском драйвере патчей Gen2 0016/0017 не было; совместная сборка с ними требует отдельной проверки на железе. ENABLE P2P проверяет SHA256 актуального патча и установленных модулей (nvidia и nvidia-uvm) и пересобирает драйвер при отсутствии или несовпадении квитанции сборки.

`nvidia-smi topo -p2p` и `cudaMemcpyPeer` **не подтверждают** прямой доступ CUDA-ядер к памяти соседней GPU. В пункте меню `3) ENABLE P2P` CUDA-тест выполняется автоматически, если установлен `nvcc`: `SIGBUS`, ошибка чтения или неверные данные означают провал. Без `nvcc` совместимость SM/LLM остаётся непроверенной. BAR1 должен покрывать весь framebuffer (10 GiB на CMP 90HX).

Включает peer-to-peer обмен между CMP 90HX для текущей сессии драйвера. P2P требует уже установленный Compute Unlock: пункт использует тот же патченный `nvidia.ko`, но перезагружает его один раз с параметрами P2P и выставляет IOMMU groups в `identity`.

P2P не прописывается в автозапуск. При ручном Gen2 уже активные параметры BAR1 передаются через все перезагрузки патченного модуля; после перезагрузки сервера или внешней выгрузки драйвера P2P нужно включать заново через `ENABLE P2P`.

Рекомендуемый порядок:

```text
1) COMPUTE UNLOCK - выполнить один раз
3) ENABLE P2P - включить BAR1
2) PCIe GEN2 - включить Gen2 с активным BAR1
4) VERIFY - проверить compute unlock, P2P status и PCIe link
```

Сначала включите P2P, затем Gen2: повторная загрузка драйвера для P2P может сбросить скорость PCIe. На проверенной паре CMP 90HX `0000:02:00.0 -> 0000:03:00.0` и обратно был получен реальный peer copy около `6.70 GB/s` при `buffer size: 256 MiB, iterations: 32` на PCIe Gen2.

Для ручной проверки можно использовать:

```bash
sudo ./cmp90hxpwner.sh --p2p-enable
sudo ./cmp90hxpwner.sh --p2p-status
nvidia-smi topo -p2p r
nvidia-smi topo -p2p w
```

## Установка

**Debian 13 / issue #7.** Перед Gen2 проверяется доступ к BAR0. При `EINVAL`/`EPERM` программа прекращает повторы, добавляет GRUB drop-in с `iomem=relaxed` и обновляет GRUB, если он установлен. Перезагрузка не запускается автоматически: перезагрузите сервер вручную и повторите Gen2. Решение предложено [@n0kkster](https://github.com/n0kkster). При других ошибках GRUB не меняется.

Проект рассчитан на headless-сервер. Монитор к серверу подключать не рекомендуется вообще: установка, Compute Unlock, PCIe Gen2 и P2P предполагают работу по SSH. Подключённый дисплей может привести к загрузке `nouveau` и занятию CMP 90HX до того, как будет установлен нужный драйвер.

Secure Boot должен быть выключен.

Скачайте и запустите скрипт:

```bash
curl -LO https://raw.githubusercontent.com/iatethelogs/cmp90hx_pwner/main/cmp90hxpwner.sh
chmod +x cmp90hxpwner.sh
sudo ./cmp90hxpwner.sh
```

Далее:

```text
1) COMPUTE UNLOCK - выполнить один раз
3) ENABLE P2P - включить BAR1
2) PCIe GEN2 - включить Gen2 с активным BAR1
4) VERIFY - проверить Compute Unlock, P2P status и PCIe link
```

![PCIEGEN2](images/pcie.jpg)

### NVIDIA PSTATED

Пункт `9) INSTALL NVIDIA PSTATED` (или `--install-pstated`) устанавливает Linux-бинарник из релизов проекта [sasha0552/nvidia-pstated](https://github.com/sasha0552/nvidia-pstated), если его ещё нет. Существующий systemd unit сохраняется. Требуются соответствующие драйверу библиотеки libnvidia-api.so.1 и libnvidia-ml.so.1.

Перед COMPUTE UNLOCK, ENABLE P2P, Gen2 и VERIFY (включая отдельный ручной reload и P2P status) останавливаются `nvidia-pstated` и `nvidia-persistenced`, выключается persistence mode. После завершения всей операции, в том числе при ошибке, если драйвер работает, PM и установленные службы включаются обратно. Вложенные циклы Gen2 не запускают службы раньше времени. UNINSTALL оставляет их остановленными, поскольку драйвер удаляется.

## После перезагрузки

Compute Unlock сохраняется и активируется автоматически.

PCIe Gen2 не сохраняется - после каждой перезагрузки его нужно включать повторно через `PCIe GEN2`.

P2P тоже не сохраняется после перезагрузки сервера или внешней перезагрузки NVIDIA-драйвера; повторите `ENABLE P2P`, затем `PCIe GEN2`.

Если сервер перезагружать не требуется, для простоя карт можно использовать `gpu-idle`, а перед нагрузкой - `gpu-full`.

## VERIFY

Проверяет отдельно существующий compute unlock, текущее состояние P2P runtime и текущее состояние PCIe link. Проверка ничего не применяет, не включает Gen2 и не включает P2P.

## Дополнительные пункты

`INSTALL CUDA TOOLKIT` — устанавливает CUDA Toolkit без замены выбранного драйвера.

`INSTALL 4-BEEP AT START` — ставит четыре коротких сигнала PC speaker при старте - лично для меня очень удобно, чтобы отслеживать когда можно подключаться по SSH.

`INSTALL FAN/GPU HELPERS` — устанавливает команды:

```text
fan-100 - Выкручивает кулеры всех карт на 100
fan-60 - Выкручивает кулеры всех карт на 60
fan-auto - Возвращает картам автоматический режим охлаждения
gpu-full - Сбрасывает lock частоты ядра/памяти и фиксирует память на 9501 МГц для рабочего режима
gpu-idle - Сбрасывает lock частоты ядра и фиксирует память на 405 МГц; карта уходит в P8, ядро около 210 МГц
```

`UNINSTALL` — удаляет runtime проекта, драйверные файлы и дополнительные helper-команды.

## Использованные работы

- [pearlfortune/cmpunlocker](https://github.com/pearlfortune/cmpunlocker) - compute unlock, rejoin15, V67 FEAT/PLM `0x823800/0x823804`.
- [jdowning100/cmpunlocker](https://github.com/jdowning100/cmpunlocker) - rejoin16 / PCIe path, XVE/LTSSM `0x088fe8`.
- [Wh1stle05/cmp90hx](https://github.com/Wh1stle05/cmp90hx) - NVIDIA 610.43.03 Linux installer и packaging патчей.

## Warning

Это низкоуровневый экспериментальный проект для CMP 90HX. Он заменяет NVIDIA kernel modules и меняет состояние PCIe/GPU во время ручного Gen2-прохода и ручного P2P-включения. Используйте на свой риск.


---

# English

A tool for CMP 90HX with independent actions: applying the compute unlock, manually enabling PCIe Gen2, and manually enabling P2P.

## Compatibility

- NVIDIA CMP 90HX (`10de:220d`)
- Ubuntu 20.04 / 22.04 / 24.04
- Debian 11 / 12
- NVIDIA driver 610.43.03
- Secure Boot must be disabled

![developers](images/main.jpg)

## Main menu

```text
1) COMPUTE UNLOCK
2) PCIe GEN2
3) ENABLE P2P
4) VERIFY
5) INSTALL CUDA TOOLKIT
6) INSTALL 4-BEEP AT START
7) INSTALL FAN/GPU HELPERS
8) UNINSTALL
9) INSTALL NVIDIA PSTATED
0) EXIT
```

![mainmenu](images/menu.jpg)

### COMPUTE UNLOCK

Installs NVIDIA 610.43.03, activates the patched driver, and verifies that the compute restrictions have been removed.

On the first run, the script blocks `nouveau`. If `nouveau` was already loaded and could not be unloaded, Compute Unlock may stop with:

`nouveau is still loaded. Reboot once, then run installer again.`

This is expected. Reboot the server, run `cmp90hxpwner.sh` again, and repeat `COMPUTE UNLOCK`. After the reboot, the `nouveau` blacklist will already be active.


### PCIe GEN2

Processes the detected CMP 90HX cards one by one, attempts to enable PCIe Gen2, and verifies the actual PCIe link state when finished.

Do not worry if some attempts end with `FAIL`. The script uses several methods to enable Gen2 on each card, so an intermediate failure does not necessarily mean that the final result will fail.

Do not judge the result from an intermediate pass. Even if, for example, 4 out of 5 cards are already running at Gen2 after the first pass, the process is not finished: the script will perform additional passes for the remaining cards and then verify the entire GPU set again.

Do not interrupt the program after the first successful cards. Wait for all passes to complete and for the final result in the log:

`SUCCESS: GEN2 all/all`

or the final failure message.

On a system with multiple CMP 90HX cards, the full process may take around 20–30 minutes.

If Gen2 is still not enabled on every card after a complete run, reboot the server and run `PCIe GEN2` again. GPU state can vary between boots, so several reboot-and-retry cycles may occasionally be required.

If you see clearly abnormal errors, cards disappear from the system, or repeated runs start behaving incorrectly, shut the server down completely and disconnect power for a few minutes. This allows the GPUs to fully reset. Then power the server back on and try again.

Once Compute Unlock and Gen2 are working reliably, I recommend avoiding unnecessary shutdowns or reboots. Compute Unlock persists, but PCIe Gen2 must be enabled again after every boot.

### ENABLE P2P

**Experimental BAR1 P2P.** Embedded patch 0200 was recovered from the NVIDIA 610.43.03 driver sources that passed the bidirectional CUDA SM read test on 2026-09-28 and allowed NInfer to detect peer memory access between all five CMP 90HX GPUs on 2026-12-27. It contains nine changes across three files and leaves the stock `kernel_bif.c` defaults unchanged. BAR1 is selected by `RMPcieP2PType=1` only during ENABLE P2P.

COMPUTE UNLOCK applies patch 0200 after 0014/0015 and before the Gen2 patches 0016/0017, in one module. The tested September driver did not include Gen2 patches 0016/0017; the combined build still needs hardware validation. ENABLE P2P checks the SHA256 of the current patch and the installed nvidia and nvidia-uvm modules, rebuilding if the build receipt is missing or does not match.

A passing topology check or `cudaMemcpyPeer` **does not prove** that CUDA SM kernels can read peer VRAM. The `3) ENABLE P2P` menu action runs the embedded CUDA test automatically when `nvcc` is available. SIGBUS, incorrect data or peer-access errors are reported as failures; without `nvcc`, direct SM/LLM support remains unverified. Full-size BAR1 (at least 10 GiB for CMP 90HX) is required.

Enables peer-to-peer transfers between CMP 90HX cards for the current driver session. P2P requires Compute Unlock: this action uses the same patched `nvidia.ko`, but reloads it once with P2P parameters and switches the relevant IOMMU groups to `identity`.

P2P is not written to autostart. During manual Gen2, active BAR1 parameters are carried through the patched module reloads. After a reboot or an external NVIDIA driver reload, enable P2P again through `ENABLE P2P`.

Recommended order:

```text
1) COMPUTE UNLOCK - run once
3) ENABLE P2P - enable BAR1
2) PCIe GEN2 - enable Gen2 with BAR1 active
4) VERIFY - check Compute Unlock, P2P status, and the PCIe link
```

Enable P2P first and Gen2 second: reloading the driver for P2P can reset the PCIe link speed. On a tested CMP 90HX pair, `0000:02:00.0 -> 0000:03:00.0` and the reverse direction reached a real peer copy result of about `6.70 GB/s` with `buffer size: 256 MiB, iterations: 32` on PCIe Gen2.

For manual checks:

```bash
sudo ./cmp90hxpwner.sh --p2p-enable
sudo ./cmp90hxpwner.sh --p2p-status
nvidia-smi topo -p2p r
nvidia-smi topo -p2p w
```

## Installation

**Debian 13 / issue #7:** Gen2 checks BAR0 access before PCIe retries. On `EINVAL`/`EPERM`, it adds a GRUB `iomem=relaxed` drop-in and runs `update-grub` if available; reboot manually before retrying. Other errors leave GRUB unchanged. Credit: [@n0kkster](https://github.com/n0kkster).

This project is designed for headless servers. Avoid connecting a monitor to the server at all: installation, Compute Unlock, PCIe Gen2, and P2P are intended to be performed over SSH. A connected display may cause `nouveau` to load and claim the CMP 90HX before the required driver is installed.

Secure Boot must be disabled.

Download and run the script:

```bash
curl -LO https://raw.githubusercontent.com/iatethelogs/cmp90hx_pwner/main/cmp90hxpwner.sh
chmod +x cmp90hxpwner.sh
sudo ./cmp90hxpwner.sh
```

Then:

```text
1) COMPUTE UNLOCK - run once
3) ENABLE P2P - enable BAR1
2) PCIe GEN2 - enable Gen2 with BAR1 active
4) VERIFY - check Compute Unlock, P2P status, and the PCIe link
```

![PCIEGEN2](images/pcie.jpg)

### NVIDIA PSTATED

Menu item `9) INSTALL NVIDIA PSTATED` (or `--install-pstated`) installs the upstream Linux executable from [sasha0552/nvidia-pstated](https://github.com/sasha0552/nvidia-pstated) if absent. Existing systemd units are preserved. Matching libnvidia-api.so.1 and libnvidia-ml.so.1 are required.

Before COMPUTE UNLOCK, ENABLE P2P, Gen2 and VERIFY (including standalone manual reloads and P2P status), stop nvidia-pstated and nvidia-persistenced and disable persistence mode. Once the outer operation completes, including an error if the driver is responsive, re-enable PM and installed services. Nested Gen2 cycles do not restart the services prematurely. UNINSTALL leaves them stopped because the driver is removed.

## After reboot

Compute Unlock persists and is activated automatically.

PCIe Gen2 does not persist - after every reboot, enable it again through `PCIe GEN2`.

After a reboot or an external NVIDIA driver reload, run `ENABLE P2P` and then `PCIe GEN2` again.

If the server does not need to be rebooted, use `gpu-idle` while the cards are idle and `gpu-full` before starting a workload.

## VERIFY

Checks the existing compute unlock, the current P2P runtime status, and the current PCIe link state separately. Verification does not apply any changes and does not enable Gen2 or P2P.

## Additional options

`INSTALL CUDA TOOLKIT` - installs the CUDA Toolkit without replacing the selected driver.

`INSTALL 4-BEEP AT START` - installs four short PC speaker beeps during startup. I personally find this convenient for knowing when the server is ready for an SSH connection.

`INSTALL FAN/GPU HELPERS` - installs the following commands:

```text
fan-100 - Sets the fans on all cards to 100%
fan-60 - Sets the fans on all cards to 60%
fan-auto - Returns all cards to automatic fan control
gpu-full - Resets core/memory clock locks and fixes VRAM at 9501 MHz for the full-performance mode
gpu-idle - Resets the core clock lock and fixes VRAM at 405 MHz; the card drops to P8 with the core around 210 MHz
```

`UNINSTALL` - removes the project runtime, driver files, and additional helper commands.

## Referenced work

- [pearlfortune/cmpunlocker](https://github.com/pearlfortune/cmpunlocker) - compute unlock, rejoin15, V67 FEAT/PLM `0x823800/0x823804`.
- [jdowning100/cmpunlocker](https://github.com/jdowning100/cmpunlocker) - rejoin16 / PCIe path, XVE/LTSSM `0x088fe8`.
- [Wh1stle05/cmp90hx](https://github.com/Wh1stle05/cmp90hx) - NVIDIA 610.43.03 Linux installer and patch packaging.

## Warning

This is a low-level experimental project for the CMP 90HX. It replaces NVIDIA kernel modules and changes PCIe/GPU state during the manual Gen2 procedure and manual P2P enablement. Use it at your own risk.
