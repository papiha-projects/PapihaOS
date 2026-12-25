# 📦 PapihaOS Project

<p align="center">
  <img src="PapihaOS%20Logo.jpg" width="300" alt="PapihaOS Logo"><br>
  <b>Ultra-lightweight, high-performance custom Android firmware line for legacy and low-end devices.</b>
</p>

---

## 🚀 Философия проекта
**PapihaOS** — это авторская линейка облегчённых модификаций, созданная для тотального разгона старого кремния. Главная цель проекта — бескомпромиссная борьба с фоновыми задержками, шпионскими трекерами и тяжёлым заводским софтом ради освобождения каждого мегабайта оперативной памяти (ОЗУ).

### 🛠️ Ключевые особенности и оптимизация:
* **Тотальная дегуглизация (No GMS):** Полное удаление прожорливых Сервисов Google Play (`GmsCore`) и Google Фреймворка. Свободно до 40-50% больше ОЗУ из коробки.
* **Полное импортозамещение интерфейса:** Интеграция ультра-лёгких лаунчеров (Launcher3 AOSP) и встроенного независимого автономного маркета **OddMarket** для установки приложений без ввода аккаунтов.
* **Глубокие твики build.prop (ART VM Speed Mod):** Принудительное аппаратное ускорение графики (SurfaceFlinger) силами GPU, разгон отзывчивости тачскрина и оптимизация скроллинга.

---

## 📱 Текущий арсенал и статус сборок (Device List)

| Device | Status | PapihaOS Nano | Download Link | Version | Firmware basis / Notes |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Fly IQ431** | 🟡 `PLANNED` | ✅ | — | — | — |
| **Alcatel POP C5 5036D** | 🟡 `PLANNED` | ⬜ | — | — | 01008_FT_Light |
| **ZTE Blade AF3/A5** | 🟢 `RELEASED` | ⬜ | [Download](https://github.com/papiha-projects/PapihaOS/releases#release-release-1.0.1-zte-af3) | 1.0.1 | Port from Ark Benefit S451 (AOSP) |
| **ZTE Blade A3** | 🟡 `PLANNED` | ⬜ | — | — | ZTE_CN_QB18D_P172R12V1.0.0B09/AOSP |
| **Micromax D303** | 🟡 `PLANNED` | ✅ | — | — | SW_V11_HW_V1.0_22052015 |
| **Lenovo A1000** | 🟢 `RELEASED` | ⬜ | [Download](https://github.com/papiha-projects/PapihaOS/releases#release-v1.0.2-lenovo-a1000) | 1.0.2 (FIX) | AOSP 5.0 |
| **Micromax Q346** | 🟡 `PLANNED` | ⬜ | — | — | SW_V009_HW_V2.0_20160114 |
| **Alcatel One Touch S'POP 4030D** | 🟡 `PLANNED` | ✅ | — | — | 4030D_140814 |
| **Fly IQ449** | 🟡 `PLANNED` | ✅ | — | — | SW21 |
| **Asus Transformer Pad TF300TG** | 🟡 `PLANNED` | ⬜ | — | — | WW_epad-user-10.6.2.11 |
| **Ctyon CT07** | ➡️ `MOVED TO NANO` | ✅ | — | — | `CT07-V0.6` | **Разработка перенесена в ветку [PapihaOS-Nano](https://github.com/papiha-projects/PapihaOS-Nano)** (специальная сборка с J2ME и управлением под кнопки). |
| **Digma FIRST XS350 2G** | 🟢 `RELEASED` | ✅ | [Download](https://github.com/papiha-projects/PapihaOS/releases/tag/v1.0-xs350) | 1.0 | AOSP |
| **Samsung GT-S7262 (Galaxy Star Plus)** | 🟡 `PLANNED` | ✅ | — | — | — |
| **BQ-5000G Velvet Easy** | 🟡 `PLANNED` | ✅ | — | — | — |
| **Huawei Y3 2017 (CRO-U00)** | 🟡 `PLANNED` | ⬜ | — | — | — |
| **Samsung GT-I9003** | 🟡 `PLANNED` | ⬜ | — | — | — |

---

<details>
<summary><b>🪦 Кладбище отменённых устройств (Cancelled)</b></summary>

<br>

Список аппаратов, для которых разработка PapihaOS планировалась или велась, но была отменена из-за аппаратных поломок, залоченных загрузчиков или отсутствия исходных прошивок.

| Устройство | Статус | Причина отмены |
| :--- | :--- | :--- |
| **MTC SMART START** | Cancelled | Умерли все аккумуляторы и память eMMC на всех аппаратах. |
| **Nokia X** | Cancelled | Умерла память eMMC. |
| **Samsung Galaxy Y Duos GT-S6102** | Cancelled | Сдохла матрица (светится белым) и умерла сама плата. |
| **ZTE Blade A5 PRO** | Cancelled | Умерла память eMMC или процессор. |
| **Samsung Galaxy Mega 5.8 I9152** | Cancelled | Broadcom Capri CPU boot-lock, кривой заводской размер разделов eMMC и капризный загрузчик. |
| **ARK Benefit M1** | Cancelled | Не удалось найти стоковую прошивку для устройства. |
| **Eltex NV-501 (PapihaOS Console Mod)** | Cancelled | Залоченный операторский загрузчик с проверкой подписей блокирует локальные обновления (полностью обойдено по воздуху через ADB-консоль). |
| **Asus Transformer Pad TF300TG** | Cancelled | Умерла память eMMC и АКБ ушёл в глубокий разряд. |

</details>

<details>
<summary><b>⏸️ Устройства на паузе (Paused) — ждут ремонта</b></summary>

<br>

Список аппаратов, на которых разработка прошивки временно приостановлена из-за поломок. Работа продолжится после ремонта и замены неисправных деталей.

| Устройство | Статус | PapihaOS Nano | Причина паузы |
| :--- | :--- | :---: | :--- |
| **Micromax D200** | Paused | ✅ | Разъём заработал, идёт тест памяти, есть подозрения что она умерла. |
| **Fly IQ239** | Paused | ✅ | Умерли тачскрин и аккумулятор. Разработка продолжится после их замены. |
| **Fly IQ430** | Paused | ✅ | Вздулся аккумулятор. Разработка продолжится после замены батареи. |

</details>

## ⚡ Специальная ветка: PapihaOS Nano
Для кнопочных телефонов и ультрабюджетных устройств с малым объёмом ОЗУ развивается отдельное ответвление проекта — **[PapihaOS Nano](https://github.com/papiha-projects/PapihaOS-Nano)**:
* Монолитная оболочка «всё в одном» в строгом чёрно-белом Material-стиле (звонилка, контакты, SMS, аудиоплеер, файловый менеджер и встроенный **OddMarket**).
* Эксклюзивный встроенный **Java (J2ME)** эмулятор для **Ctyon CT07** с управлением с физических кнопок.
* Режим **«2 системы в 1» (`Boot Android`)** для мгновенного перехода в облегчённый **AOSP Launcher3**.

---

## 🛠️ Критический шаг после установки (Для сборок без SetupWizard на Android 5.0 Lollipop и новее)
На устройствах с **Android 5.0 (Lollipop) и выше** при первом запуске без SetupWizard система может временно заблокировать шторку уведомлений и кнопку «Домой» (для Android 2.3–4.4 этот шаг не требуется). Для исправления выполните эти команды на ПК через ADB-консоль:

```bash
adb shell settings put global device_provisioned 1
adb shell settings put secure user_setup_complete 1
```
После перезагрузки интерфейс и кнопка Домой будут полностью активны!

---

## Благодарности и вдохновение (Credits)
* **[TheGammaSqueeze / GammaOS](https://github.com/TheGammaSqueeze/GammaOSNext)** — за вдохновение, философию деблоата и концепцию облегчённых сборок (`Nano`), которые легли в основу архитектуры **PapihaOS**.

---
*Created by papiha (PapihaOS Team). Built for speed.*
