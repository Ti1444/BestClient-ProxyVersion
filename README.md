<div align="center">
  <img src="assets/bestclient-logo.png" alt="Логотип BestClient" width="640">

  <h1>BestClient Proxy Version</h1>
  <p>Неофициальная сборка BestClient v3.2 с вкладкой Proxy для Windows, Linux и macOS.</p>

  <a href="https://github.com/Ti1444/BestClient-ProxyVersion/archive/refs/heads/main.zip"><strong>Скачать Windows из main</strong></a>
  ·
  <a href="https://github.com/Ti1444/BestClient-ProxyVersion/releases/latest"><strong>Релизы Proxy Version</strong></a>
  ·
  <a href="https://github.com/BestProjectTeam/BestClient/releases"><strong>Скачать оригинальный BestClient</strong></a>
</div>

## О проекте

BestClient разработан командой **BestProject Team** и **RoflikBEST** на базе DDNet. Авторство клиента, логотипа и оригинального оформления принадлежит их создателям. Я перенёс в BestClient готовую вкладку **Proxy** и собрал версии для Windows, Linux и macOS. Автообновление отключено, чтобы официальный релиз не заменил сборку с этой вкладкой. [Оригинальный репозиторий](https://github.com/BestProjectTeam/BestClient) · [Релиз, на котором основана сборка](https://github.com/BestProjectTeam/BestClient/releases/tag/v3.2)

## Вкладка Proxy

- Фильтры серверов. Можно использовать прокси для всех серверов, только для списка или для всех, кроме списка. Адреса вводятся вручную или добавляются из браузера серверов.
- Профили прокси с выбором SOCKS5, HTTP или HTTPS.
- Ввод логина и пароля. Иконка глаза показывает и скрывает пароль.
- Проверка выбранного профиля или всех профилей. Для выбранного профиля виден результат авторизации и проверки UDP. Задержка измеряется до тестового STUN-сервера.

## Как запустить

1. Скачай сборку для своей системы на странице [последнего релиза](https://github.com/Ti1444/BestClient-ProxyVersion/releases/latest). Для Windows можно также скачать репозиторий через **Code → Download ZIP**. Распакуй архив и запусти `DDNet.exe` из папки [BestClient-3.2-Proxy-win64](BestClient-3.2-Proxy-win64).
2. Открой **Настройки → Proxy**, создай профиль и введи адрес и порт прокси.
3. Нажми **Проверить прокси**, затем **Использовать профиль** и подключись к серверу. Для передачи игрового UDP нужен SOCKS5 с `UDP ASSOCIATE` или HTTP-прокси с `CONNECT-UDP`.

## Скриншоты BestClient

Главное меню и настройки оригинального клиента. Скриншоты команды BestProject Team. [Оригинальная галерея](https://github.com/BestProjectTeam/BestClient/tree/v3.1.1/docs/screenshots)

<p align="center">
  <img src="https://raw.githubusercontent.com/BestProjectTeam/BestClient/v3.1.1/docs/screenshots/mainmenu.jpg" alt="Главное меню оригинального BestClient" width="640">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/BestProjectTeam/BestClient/v3.1.1/docs/screenshots/visuals_1.jpg" alt="Настройки оригинального BestClient" width="640">
</p>

## Ссылки и лицензии

- [Сайт BestClient](https://bestclient.fun) · [Telegram](https://t.me/bestddnet) · [Discord](https://discord.gg/bestclient)
- В архив входят лицензии BestClient и DDNet. [Лицензия BestClient](https://github.com/BestProjectTeam/BestClient/blob/v3.1.1/LICENSE) · [Лицензии DDNet и компонентов](https://github.com/BestProjectTeam/BestClient/blob/v3.1.1/license.txt)
