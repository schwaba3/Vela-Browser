# Vela Browser 0.2.2

Прелистувач за Windows со интерфејс на македонски, повеќе табови, привремени колачиња и филтри за реклами и следење.

**Експериментално издание.** Инсталаторите немаат дигитален потпис. Прелистувачот и филтрите немаат автоматски ажурирања. Приватната сесија не ја крие твојата IP-адреса.

## Преземање

| Издание | Систем | Инсталатор |
|---|---|---|
| Vela | Windows 10/11, 64 бита | [Преземи Vela](https://github.com/schwaba3/Vela-Browser/releases/download/v0.2.2/Vela-Setup-0.2.2.exe) |
| Vela Legacy 0.2.2 | Windows 7, 32 бита | [Преземи Legacy x86](https://github.com/schwaba3/Vela-Browser/releases/download/legacy-v0.2.2/Vela-Legacy-Win7-32-bit-0.2.2-Setup.exe) |
| Vela Legacy 0.2.2 | Windows 7, 64 бита | [Преземи Legacy x64](https://github.com/schwaba3/Vela-Browser/releases/download/legacy-v0.2.2/Vela-Legacy-Win7-64-bit-0.2.2-Setup.exe) |

**Legacy користи застарен Electron 22.3.27 без безбедносни ажурирања.** Двете верзии се тестирани на Windows 11. Работата на Windows 7 не е потврдена. Користете ги само за тестирање со доверливи страници. Избегнувајте најави, плаќања и лични податоци.

На Windows 7 отворете Control Panel → System and Security → System и проверете го полето System type. Ако GitHub не се отвора, преземете го соодветниот инсталатор од понов компјутер и префрлете го преку USB.

[Контролни суми SHA-256](https://github.com/schwaba3/Vela-Browser/releases/download/legacy-v0.2.2/SHA256SUMS.txt) · [Legacy 0.2.2](https://github.com/schwaba3/Vela-Browser/releases/tag/legacy-v0.2.2) · [Vela 0.2.2](https://github.com/schwaba3/Vela-Browser/releases/tag/v0.2.2)

## Користење

Vela и Vela Legacy 0.2.2 го подобруваат филтрирањето реклами на YouTube. Со F11 влегуваш на цел екран, а со Esc излегуваш.

Ctrl+T отвора таб, Ctrl+W го затвора, Ctrl+Tab преминува на следниот, а Ctrl+L ја избира адресната лента. Затворете го прозорецот за да ја завршите приватната сесија. Преземањата од прелистувачот се блокирани.

## Компоненти

[Vela користи Electron](https://github.com/electron/electron) 45.8.1, а Legacy користи [Electron 22](https://www.electronjs.org/blog/windows-7-to-8-1-deprecation-notice). Филтрирањето користи [Ghostery Adblocker 2.20.3](https://www.npmjs.com/package/@ghostery/adblocker/v/2.20.3) (MPL-2.0) и непроменети листи [EasyList и EasyPrivacy](https://easylist.to/) од 19 декември 2026 за Vela и Legacy ([лиценца](https://easylist.to/pages/licence.html)). Пребарувањето се врши преку DuckDuckGo.

