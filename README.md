<img align="left" width="96" height="96" src="docs/icon.png" alt="JMGO Settings">

# JMGO Settings

Settings screen clone for JMGO laser projectors: unlocks the options the stock firmware hides.
Клон экрана настроек проекторов JMGO — [по-русски ниже](#по-русски).

<br clear="left">

**Download:** [latest release](../../releases/latest) — `JMGO_Settings_V<version>.apk`, installs on the projector.

## What it does
- Installs **alongside** the stock settings (`com.jmgo.setting.clone`), replaces nothing.
- Unlocks options the stock firmware hides on KD11CN (N5S Ultra Max): portrait mode, Lab (image overlay),
  IR receiver, DTS Virtual:X, HDMI 4K@120 and more. On other models the extra rows follow the stock
  vendor gates (model whitelist: KD11CN is the only verified model).
- ADB debugging toggle that survives a reboot (restores the state it had before the reboot).
- Startup input source choice (HDMI 1 / HDMI 2) that persists across reboots.
- «About system»: clone version, «What's new» (changelog from GitHub releases) and «Support» (QR → Boosty).
- Update check against this repo's GitHub releases; download and install on request.
  The app talks to GitHub only, sends nothing about you or the projector.

Tested live on JMGO N5S Ultra Max (KD11CN), firmware 1.1.52.6. Other models are not verified —
see [CHANGELOG.md](CHANGELOG.md) for what was checked where.

## Install
Download the APK from [Releases](../../releases/latest) and install it on the projector
(wireless ADB: `adb install -r JMGO_Settings_V<version>.apk`). Official releases are signed with the
author's key; a build signed with another key won't install over them. The clone and
[JMGO Profiles](https://github.com/jmgotemp/jmgo-profiles) must share the same signing key
(the profile link between them is a signature-level permission).

## Support
The app is free. If you want to say thanks: [boosty.to/jmgotemp](https://boosty.to/jmgotemp/donate)
(accepts cards from outside Russia too).

## Disclaimer
Unofficial project, not affiliated with or endorsed by JMGO. JMGO is a trademark of its owner.
The clone does not modify the firmware: it uses the projector's own services. Provided without warranty
(see [LICENSE](LICENSE)) — use at your own risk.

## License
[GPL-3.0](LICENSE).

---

## По-русски

Клон экрана настроек JMGO: ставится рядом со штатными настройками, ничего не заменяет.
Разблокирует опции, которые штатная прошивка скрывает на KD11CN (N5S Ultra Max): портретный режим,
Лаборатория, ИК-приемник, DTS Virtual:X, HDMI 4K@120 и другое. На других моделях дополнительные
строки подчиняются штатным гейтам прошивки (проверенная модель одна — KD11CN).

- Тумблер ADB-отладки, который переживает перезагрузку (восстанавливает прежнее состояние).
- Выбор стартового входа (HDMI 1 / HDMI 2) — выбор сохраняется.
- «О системе»: версия клона, «Что нового» (список изменений с GitHub) и «Поддержать» (QR → Boosty).
- Проверка обновлений по релизам этого репозитория; скачивание и установка по кнопке.
  Приложение обращается только к GitHub, ничего о вас и проекторе не отправляет.

Проверено живьем на JMGO N5S Ultra Max (KD11CN), прошивка 1.1.52.6. Другие модели не проверялись.
Скачать — в [Releases](../../releases/latest). История изменений — [CHANGELOG.md](CHANGELOG.md).
Поддержать: [boosty.to/jmgotemp](https://boosty.to/jmgotemp/donate).

Неофициальный проект, с JMGO не связан. Прошивку не меняет: использует службы самого проектора.
Без гарантий — используете на свой риск.
