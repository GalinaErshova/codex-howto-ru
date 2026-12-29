---
layout: "default"
title: "Проверка актуальности и отличия от исходника"
nav_order: 6
parent: "Приложения"
---

## Проверка актуальности и отличия от исходника

Сверка выполнена **24 октября 2026 года** по официальным страницам OpenAI. Ссылки ведут на текущую документацию, которая может измениться после выпуска руководства. Для воспроизводимости в комплект включён [`sources-manifest.json`](../sources-manifest.json): URL загрузки, имя сохранённого снимка, размер и SHA-256. Полные тексты сторонних официальных страниц в комплект не включены.

### Дополнение. Сверка 29 декабря 2026 года

Прочитаны [Using Codex Cloud](https://help.openai.com/en/articles/20001545-using-codex-cloud), [обзор Cloud](https://learn.chatgpt.com/docs/cloud) и [объявление на форуме от 28 декабря](https://community.openai.com/t/build-and-preview-iphone-apps-from-your-iphone/1450446). Подтверждены планы/доступ, iPhone/iPad-превью и граница нативной установки. X-пост из радара недоступен для прямого чтения и не подменён пересказом; сведения подтверждены справкой. Changelog CLI и release notes 0.180.0 без новых продуктовых записей; изменения общей навигации changelog не названы релизом. Windows/CLI/Browser/Models/Voice без изменений. Снимки реально загружены и добавлены в реестр.

### Дополнение. Сверка 26 декабря 2026 года

Прочитана [официальная справка о сбросах](https://help.openai.com/en/articles/20001498-how-resets-work-in-codex): banked/global/плановый сброс, доступ аккаунту, Available/History и изменение расписания разделены. Повод — праздничные пересказы в радаре; их точные часы и всеобщая доступность не опубликованы как факт. Changelog, stable CLI 0.180.0 notes, Windows app/CLI/Browser/Models/Voice без содержательных изменений относительно 25 декабря. Снимок справки реально сохранён, размер и SHA-256 добавлены в реестр.

### Дополнение. Сверка 25 декабря 2026 года

Прочитаны release notes ChatGPT с записью Sound от 23 декабря, справка Generating sound in ChatGPT and Codex и Sound System Card. Разделены генерация по тексту, готовый сценарий речи и живой Voice; ограничения аудиовхода/шума/клонирования проверены по FAQ. Указаны web/desktop, платные планы, reasoning/Instant, лимиты и отсутствие API. Совет из радара об аудиореференсе не выдан за подтверждённую функцию. CLI 0.180.0 notes и Windows/CLI/Browser/Models/Voice без изменений относительно 23 декабря. Публикации других авторов не приняты за личный опыт или общую доступность.

### Дополнение. Сверка 23 декабря 2026 года

Прочитаны release notes CLI 0.180.0 от 23 декабря, официальный changelog и PR 68884/68976/68767/68642/68370. Для автоматического рецензента дополнительно проверен config/mod.rs в теге rust-v0.180.0: условия провайдера, endpoint, Guardian, политики и фактических разрешений, а также сохранение явного выбора. Дополнены экспорт истории и восстановление очереди, обозначено исправление внешнего редактора Windows. Windows/CLI/Browser/Models/Voice без изменений относительно 22 декабря. Из радара выбран официальный релиз; сторонние плагины, оценки авторов и рекламные обещания не приняты за штатные функции или результаты пользователя.

### Дополнение. Сверка 21 декабря 2026 года

Через AI-радар найден и прочитан анонс GPT-Live-1.2 от 18 декабря; отдельно прочитана текущая справка Voice. Голосовая модель, выбранная модель задачи, диктовка и доступ к экрану разделены. Указаны планы из анонса, постепенное развёртывание голоса в существующих задачах, macOS Screen context и мобильный ChatGPT для live video/экрана. Windows/CLI/Browser/Models и release notes CLI 0.179.0 без новых изменений относительно 20 декабря. Новые истории клиентов и сторонние коллекции skills не выданы за собственные результаты или новые встроенные функции.

### Дополнение. Сверка 16 декабря 2026 года

Прочитаны release notes CLI0.178.0 от15декабря, changelog, PR67295/67361/67519. Уточнены черновики, неопределённая доставка, сохранение разрешений и экспериментальный Windows Cloud. Изменённая Windows-документация подтверждает песочницу в Ask for approval и Approve for me. Models изменил подписи карточек; CLI/Browser без изменений. Новые сторонние сравнения из радара не опубликованы.

### Дополнение. Сверка 14 декабря 2026 года

Прочитаны анонс Chat and Work are now in one place, changelog и изменённые Models/Browser. Уточнены отдельный Codex, условное развёртывание, интерфейс выбора рассуждения и общий лимит Plus/Pro/Business. Стабильный CLI0.177.4 и его notes без изменений; Windows/CLI без изменений. Новый кейс Perplexity из радара не использован как доказательство результатов пользователя.

### Дополнение. Сверка 12 декабря 2026 года

Прочитаны официальный релиз CLI 0.177.3, changelog и PR 67276. Уточнены default встроенного каталога и ограничения Bedrock/Vertex AI по входам, Persistent и Fast. Дата релиза11декабря23:26UTC отделена от даты сверки12декабря. Windows/CLI/Browser/Models без изменений относительно снимков. Неподтверждённые сторонние сравнения из радара не опубликованы.

### Дополнение. Сверка 11 декабря 2026 года

Прочитаны Models, Browser, анонс GPT-6.3 Astra и Long-running work. Разделены развёртывание, условный доступ, Persistent приложения и beta persistent reasoning API. Журнал подтверждает app26.1209 от10декабря и CLI0.177.0/0.177.1 от11декабря; для патча1771 не приписаны отдельные функции. Windows/CLI без изменений. Радар325 использован как источник тем; неподтверждённые сторонние сравнения не опубликованы.

### Дополнение. Сверка 10 декабря 2026 года

Стабильный [CLI 0.176.0](https://github.com/openai/codex/releases/tag/rust-v0.176.0) подтверждён Releases API. Прочитаны PR 66480, 65659, 66184 и 66360. Более поздний PR 66360 разделяет чтение архивной истории и восстановление клавишей R, уточняя прежний сценарий открытия. Запись версии в общем changelog на момент сверки не найдена. Windows, CLI, Browser и Models совпадают со вчерашними снимками. Новые сторонние сценарии монтажа и подборки MCP из радара не перенесены без сверки первоисточников.

### Дополнение. Сверка 9 декабря 2026 года

Прочитаны [релиз CLI 0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0), журнал и PR 65586, 65094, 65211. Проверены условия Cloud exec, ошибки и сохранение последнего сообщения, состав diff и предупреждения. В CLI-документации удалены ссылки на прежнюю команду codex cloud; Windows, Browser и Models совпадают со снимками. Радар использован для отбора тем; неподтверждённые сторонние сравнения и обещания не перенесены.

### Дополнение. Сверка 4 декабря 2026 года

Стабильный [CLI 0.174.0](https://github.com/openai/codex/releases/tag/rust-v0.174.0) подтверждён Releases API и официальным журналом. Прочитаны PR 65063 (Cloud из терминала), 64770 (восстановление истории), 64396 (подтверждённые права) и 63515 (exec approvals) с описаниями проверок. Windows, CLI, Browser и Models не изменились относительно снимков. Тема стороннего 3D-редактора из радара не включена как измеренное ускорение или штатная функция Codex.

### Дополнение. Сверка 3 декабря 2026 года

Прочитаны запись журнала от 2 декабря о выводе GPT-5.6 Sol/Terra из выбора, раздел retirement в [Models](https://learn.chatgpt.com/docs/models#gpt-56-sol-and-terra-retirement) и исключения в [Model Release Notes](https://help.openai.com/en/articles/9624314-model-release-notes). Разделены уже выполненное удаление из меню и объявленная замена в старом разговоре с 23 декабря. Releases остаётся на CLI 0.173.0; Windows, CLI и Browser совпадают со вчерашними снимками. Новая тема графического редактора из радара не включена как подтверждённая штатная функция Codex.

### Дополнение. Сверка 2 декабря 2026 года

Стабильный CLI 0.173.0 подтверждён [официальным релизом](https://github.com/openai/codex/releases/tag/rust-v0.173.0) и [журналом OpenAI](https://learn.chatgpt.com/docs/changelog). Для поведения предпросмотра, вложений и обзора Cloud-чатов прочитаны PR 62583, 62687 и 62858 с описаниями проверок. Документация Windows, CLI и Browser не изменилась относительно снимков от 1 декабря. Новая тема сторонней утилиты из радара не перенесена как доказанное улучшение интерфейса.

### Дополнение. Сверка 1 декабря 2026 года

Прочитаны официальные [Browser](https://learn.chatgpt.com/docs/browser#use-the-cloud-browser-or-computer), [Codex Cloud](https://learn.chatgpt.com/docs/cloud) и [Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments). Уточнены условия Browser Use/Computer Use, Desktop, приватного предпросмотра и переноса материалов. Тема найдена через AI-радар; пересказ публикации не использован как доказательство. Журнал и Releases остаются на CLI 0.172.0; Windows и CLI совпадают со снимками.

### Дополнение. Сверка 30 ноября 2026 года

Прочитан официальный [разбор мониторинга и расследования](https://developers.openai.com/blog/production-monitoring-with-codex), найденный через AI-радар. Учебная адаптация добавлена к существующему сценарию повторяемой процедуры. Дата сверки не объявляется датой выпуска функции. Журнал и Releases показывают стабильный CLI 0.172.0; Windows и CLI без изменений относительно снимков.

### Дополнение. Вечерняя сверка 24 ноября 2026 года

По [официальному журналу](https://learn.chatgpt.com/docs/changelog) прочитана запись от 23 ноября для Codex app 26.1120: CSV как таблица, View source, сохранение режима Markdown и исправление ревью длинных путей Windows. Пример CSV учебный; версия приложения на компьютере не проверялась.

### Дополнение. Сверка 24 ноября 2026 года

Стабильный CLI 0.172.0 подтверждён Releases API как релиз от 24 ноября. Прочитаны release notes и журнал OpenAI; ссылки на разговоры сверены с PR 62332, восстановление разрешений — с PR 62194. Найденная в радаре статья [Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/) опубликована 18 ноября, а не является сегодняшним анонсом. Страницы Windows и CLI сверены без изменений относительно снимков. [Релиз](https://github.com/openai/codex/releases/tag/rust-v0.172.0) · [Журнал](https://learn.chatgpt.com/docs/changelog).

### Дополнение. Сверка 22 ноября 2026 года

Разбор Space основан на официальных страницах OpenAI: [обзор](https://learn.chatgpt.com/docs/space), [начало работы](https://learn.chatgpt.com/docs/space/getting-started), [страницы](https://learn.chatgpt.com/docs/space/pages), [агенты](https://learn.chatgpt.com/docs/space/agents) и [совместная работа](https://learn.chatgpt.com/docs/space/collaboration). Учебные структуры предложены автором; доступ конкретного аккаунта не проверен.

### Дополнение. Сверка 21 ноября 2026 года

Для варианта разбора CI прочитаны [инструкция Currents для Codex](https://docs.currents.dev/ai/connect/codex), [подключение агента](https://docs.currents.dev/ai/connect) и [журнал поставщика](https://currents.dev/changelog): подключение из каталога объявлено 3 ноября. Штатная поддержка MCP сверена по [документации OpenAI](https://learn.chatgpt.com/docs/extend/mcp). Официальный журнал OpenAI и Releases по-прежнему показывают стабильный CLI 0.171.0; страницы Windows и CLI без изменений относительно сохранённых снимков.

### Дополнение. Сверка 20 ноября 2026 года

CLI 0.171.0 подтверждён Releases API как стабильный релиз от 20 ноября. Рабочая область по умолчанию, предпросмотр и исправления черновиков сверены с официальными release notes. [Релиз](https://github.com/openai/codex/releases/tag/rust-v0.171.0) · [Журнал](https://learn.chatgpt.com/docs/changelog).

### Дополнение. Сверка 19 ноября 2026 года

Сохранение боковых чатов на совместимых подключённых компьютерах и новый выбор проекта подтверждены записью iOS 1.2026.314 от 18 ноября. Условия подключения Windows-хоста сверены с Remote connections. [Журнал](https://learn.chatgpt.com/docs/changelog) · [Подключения](https://learn.chatgpt.com/docs/remote-connections).

### Дополнение. Сверка 18 ноября 2026 года

Стабильность CLI 0.170.0 подтверждена Releases API. Исправления Windows, сохранения ограничений и поиска сверены с release notes и журналом OpenAI. [Релиз](https://github.com/openai/codex/releases/tag/rust-v0.170.0) · [Журнал](https://learn.chatgpt.com/docs/changelog).

### Дополнение. Модели GPT-6.2, 17 ноября 2026 года

Назначение моделей и команды выбора в CLI сверены по Models и Model selection. Условия тарифов и развёртывания сверены по анонсу и справке. [Models](https://learn.chatgpt.com/docs/models) · [Model selection](https://learn.chatgpt.com/docs/model-selection) · [Справка](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex).

### Дополнение. Сверка 17 ноября 2026 года

Справочник CLI уточняет условия сохранения диагностического ZIP и поведение `/side` при включённой рабочей области. Стабильный релиз остаётся 0.169.0. [Справочник команд](https://learn.chatgpt.com/docs/developer-commands) · [Релиз CLI](https://github.com/openai/codex/releases/tag/rust-v0.169.0).

### Дополнение. Сверка 16 ноября 2026 года

Кейс Holiday Extras от 12 ноября описывает создание заявок из клиентских переписок о трансферах. Три вымышленных сообщения, правила черновика и приёмка подготовлены для руководства. Журнал OpenAI и Releases API сверены, стабильный CLI остаётся 0.169.0. [Кейс OpenAI](https://openai.com/business/customer-stories/holidays-extras-codex/) · [Журнал OpenAI](https://learn.chatgpt.com/docs/changelog).

### Дополнение. Сверка 13 ноября 2026 года

Обе версии CLI опубликованы 13 ноября, стабильность подтверждена Releases API. Флаг рабочей области и условия сохранения локальных боковых чатов сверены по примечаниям к релизам. [Релиз 0.168.0](https://github.com/openai/codex/releases/tag/rust-v0.168.0) · [Релиз 0.169.0](https://github.com/openai/codex/releases/tag/rust-v0.169.0) · [Журнал OpenAI](https://learn.chatgpt.com/docs/changelog).

### Дополнение. Сверка 12 ноября 2026 года

Релиз CLI 0.167.2 опубликован 11 ноября в 22:44 UTC, `prerelease: false`. Примечания к релизу подтверждают включённый по умолчанию режим для Vertex AI и флаг отключения. Журнал от 10 ноября подтверждает выбор диска Windows с клиента iOS 1.2026.307. Условия удалённого подключения сверены с официальной инструкцией. [Релиз CLI](https://github.com/openai/codex/releases/tag/rust-v0.167.2) · [Журнал обновлений](https://learn.chatgpt.com/docs/changelog) · [Удалённые подключения](https://learn.chatgpt.com/docs/remote-connections).

### Дополнение. Сверка 11 ноября 2026 года

CLI 0.167.1 опубликован 10 ноября в 21:32 UTC со статусом стабильного релиза. Ограничения режима для Amazon Bedrock проверены по итоговому diff сравнения тегов. В реестре сохранены хеши фактически загруженных снимков Releases API и Compare API. [Релиз](https://github.com/openai/codex/releases/tag/rust-v0.167.1) · [Официальный changelog](https://learn.chatgpt.com/docs/changelog).

Документация Windows, CLI и ещё восемь основных страниц совпали со снимками 8 ноября. Изменение оформления галереи Image generation уже учтено в предыдущей сверке. В радаре 227 находок. Тема патч-релиза подтверждена у OpenAI. Доклад и сторонние инструменты послужили поводом для просмотра источников, существующие практические сценарии покрывают выбранные задачи.

### Дополнение. Сверка 9 ноября 2026 года

Из AI-радара выбран опубликованный 5 ноября кейс Cult.fit. OpenAI описывает восстановление функциональности внутренней панели с помощью Codex. Сверка двух отчётов на Windows представляет собой учебную адаптацию. Показатели экономии и сроки из кейса не использованы как ожидания для читателя. Возможность оформить повторяемую проверку как skill сверена с документацией OpenAI. [Кейс Cult.fit](https://openai.com/index/cultfit-builds-with-codex/) · [Build skills](https://learn.chatgpt.com/docs/build-skills).

Видимый текст changelog и десять основных страниц совпали со сверкой 8 ноября. Изменение в Image generation касается оформления ссылки на галерею. Стабильный CLI остаётся 0.167.0. Радар вернул 221 находку, десять из них новые по сравнению с предыдущим снимком.

### Дополнение. Сверка 8 ноября 2026 года

Анонс OpenAI от 4 ноября подтверждает выпуск Images 2.6 для Codex. Справочник Codex на момент сверки указывает `gpt-image-2` для встроенной генерации. Границы GIF в ChatGPT и параметры API указаны отдельно. Снимок справочника загружен и зарегистрирован с SHA-256. Анонс и справка ChatGPT прочитаны через веб-поиск. [Анонс](https://openai.com/index/introducing-images-2-6/) · [Справочник Codex](https://learn.chatgpt.com/docs/image-generation) · [Справка ChatGPT](https://help.openai.com/en/articles/11084440-images-in-chatgpt).

Десять основных страниц совпали со снимками 6 ноября. Видимый текст changelog совпал при сравнении HTML. Стабильный CLI остаётся 0.167.0. Радар вернул 211 находок, четыре новых. Тема Images 2.6 проверена у OpenAI и добавлена к существующему визуальному сценарию. Январская лекция MIT и материалы о сторонних инструментах не добавлены как новые возможности Codex.

### Дополнение: сверка 6 ноября 2026 года

[Релиз CLI 0.167.0](https://github.com/openai/codex/releases/tag/rust-v0.167.0) сверён с [официальным changelog](https://learn.chatgpt.com/docs/changelog) и Releases API: опубликован 6 ноября, `prerelease: false`. В RECENT добавлены центр управления и непрочитанные результаты, сохранение чатов после смены провайдера, ограниченный терминалом предпросмотр изображений и экспериментальный системный прокси Windows/macOS. Это возможности CLI, не утверждение о новой версии desktop. Снимки реально сохранены, SHA-256 добавлены в реестр.

Восемь основных страниц совпали со снимками 5 ноября. Projects и Remote connections теперь направляют к общей инструкции продолжения Work на разных устройствах; из редакции этих страниц не делается вывод об исчезновении или появлении функции Codex. Радар вернул 207 находок, четыре новых. Официальный релиз учтён выше; форк приложения, каталог дизайнов и сторонний skill не добавлены отдельными повторами существующих сценариев визуальной работы и упаковки процедуры.

### Дополнение: сверка 5 ноября 2026 года

В официальном [changelog](https://learn.chatgpt.com/docs/changelog) прочитан релиз ChatGPT для iOS 1.2026.300 от 2 ноября: уточняющее сообщение по умолчанию направляет выполняемую задачу с учётом сохранённых настроек. Это мобильный клиент, а не обновление Windows или CLI. Условия удалённого доступа сверены с [Remote connections](https://learn.chatgpt.com/docs/remote-connections). Снимки реально загружены; хеши добавлены в реестр.

Девять основных страниц совпали со снимками 4 ноября. Новая запись What's new за 2–6 ноября относится к dots, включая улучшения Windows для dot; она не перенесена как штатная новая функция Codex. Последний стабильный CLI — 0.166.0. В радаре 203 находки, три новых: оболочки, автозапуск и Linux-песочницы не образуют нового подтверждённого результата для восьми существующих практических кейсов; обещания полной автономности не приняты как факт.

### Дополнение: сверка 2 ноября 2026 года

Изменившаяся [Developer commands](https://learn.chatgpt.com/docs/developer-commands) уточняет очередь и условия возобновления; описание в руководстве приведено в соответствие. Снимок реально загружен, SHA-256 добавлен в реестр. Дата сверки не выдаётся за дату нового релиза.

Models, Composer Predictions, Projects, Model selection, What's new и Remote connections совпали с последними снимками; правка Worktrees только отмечает язык текстового блока. Официальные release notes по-прежнему указывают стабильный CLI 0.166.0. Радар доступен: 196 находок, три новых относительно вечерней сверки 31 октября. Новые оболочки и исследовательский harness не использованы как подтверждение штатных функций, рейтинги не перенесены; восемь практических кейсов не дублируются.

### Дополнение: сверка 31 октября 2026 года

Для [нового сценария](../practice/index.md#remote-work) прочитаны [OpenAI Remote connections](https://learn.chatgpt.com/docs/remote-connections) и [первичный русский README Paddock](https://github.com/vakovalskii/paddock/blob/main/README.ru.md). Условия штатного подключения отделены от заявлений стороннего проекта; безопасность, автономность и установка на Windows не подтверждались запуском. В реестр добавлены два реально загруженных снимка с SHA-256.

Повторно сверены changelog и release API: стабильный CLI остаётся 0.166.0. Шесть основных страниц совпали со снимками 29 октября; What's new уточняет формулировку MCP events, что не требует изменения текущих примеров руководства. Радар вернул 178 находок, семь новых: повтор релиза уже учтён; неподтверждённые обещания, подборки и личные заметки не опубликованы. Новая задача — доступ к серверному исполнителю — дополнена самостоятельным разбором без повторения семи прежних результатов.

### Дополнение: сверка 29 октября 2026 года

Релиз [openai/codex 0.166.0](https://github.com/openai/codex/releases/tag/rust-v0.166.0) сверён с [официальным changelog](https://learn.chatgpt.com/docs/changelog) и GitHub Releases API: опубликован 29 октября, `prerelease: false`. Alpha-релизы отделены от стабильного. Новые команды и исправления отнесены к CLI; дата и версия desktop не выводятся из номера CLI. В реестр добавлен снимок фактически прочитанных release notes с SHA-256.

Семь страниц Models, Model selection, CLI-команд, Composer Predictions, Projects, Worktrees и What's new совпали со снимками 28 октября. Радар доступен: 171 находка, одна новая — общий обзор LLM со случайным упоминанием Codex; нового практического сценария он не добавляет. Исходный экспорт не публикуется.

### Дополнение: сверка 28 октября 2026 года

Прочитаны [официальные release notes CLI 0.165.0](https://github.com/openai/codex/releases/tag/rust-v0.165.0) и [Models](https://learn.chatgpt.com/docs/models): дата релиза 27 октября отделена от даты сверки. Стабильность проверена через GitHub Releases (`prerelease: false`). Эксперимент app-server API не приписывается настольному интерфейсу. Дополнительно сверены changelog, What's new, команды CLI, Composer Predictions, проекты, worktrees и Model selection. Анонс texting для dot относится к beta Pro в США и не перенесён в руководство по Windows как общедоступная возможность Codex.

Из трёх новых находок радара одна ведёт к этому официальному релизу; подборка дизайн-skills повторяет существующий визуальный сценарий, реклама Spec Kit не подтверждает обещания отсутствия ошибок и не добавлена как проверенная рекомендация. Исходный экспорт и личные заметки не опубликованы. Реестр содержит два новых фактически загруженных снимка с SHA-256.

### Что изменено при адаптации

| Тема | Как изложено в этой редакции | Основание |
|---|---|---|
| Windows и WSL | Нативная Windows с PowerShell — самостоятельный поддерживаемый путь; WSL2 — выбор под проект, а не обязательное условие | [Windows app](https://learn.chatgpt.com/docs/app/windows) |
| Реализация песочницы | MXC рекомендована на совместимых устройствах; legacy elevated/unelevated не описаны как единственный вариант | [Windows sandbox](https://learn.chatgpt.com/docs/windows/windows-sandbox) |
| Режим разрешений | Не рекомендуется устаревшее `approval_policy = "untrusted"`, даже если оно осталось в help установленной версии | [Approvals](https://learn.chatgpt.com/docs/agent-approvals-security#migrate-from-the-retired-untrusted-approval-policy) |
| Профили | `--profile name` использует отдельный `name.config.toml` в действующем Codex home (по умолчанию `~/.codex`, может быть изменён `CODEX_HOME`); старые `[profiles.name]` не предлагаются | [Profiles](https://learn.chatgpt.com/docs/config-file/config-advanced#profiles) |
| Пакетный режим | Используется `codex exec`; флаг `--full-auto` исключён из рекомендуемых команд | [Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode) |
| Skills | Проектное расположение `.agents/skills`; skills не объявлены обязательными для каждой задачи | [Build skills](https://learn.chatgpt.com/docs/build-skills) |
| Повторяемые prompts | Для новых повторяемых процессов рекомендованы skills; старые custom prompts помечены как deprecated | [Custom prompts](https://learn.chatgpt.com/docs/custom-prompts) |
| Настройка субагентов | TOML-файлы в `.codex/agents`; субагенты наследуют sandbox/approvals. Фраза «только чтение» сама по себе не создаёт техническую изоляцию | [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| Hooks | Реальная поддерживаемая функция; обработчики из нескольких слоёв складываются, для неменеджерских hooks требуется доверие к текущему определению | [Hooks](https://learn.chatgpt.com/docs/hooks) |
| Плагины | Возможности разделены по клиентам; IDE не приписывается поддержка плагинов. Для нового переносимого пакета используется актуальная спецификация, не только legacy `.codex-plugin/plugin.json` | [Plugins](https://learn.chatgpt.com/docs/plugins), [упаковка](https://developers.openai.com/plugins/build/plugins) |
| Локальная и облачная работа | Не обещается перенос Windows-путей, runtime и настроек в облако без отдельной проверки | [Cloud](https://learn.chatgpt.com/docs/cloud), [Advanced configuration](https://learn.chatgpt.com/docs/config-file/config-advanced) |
| Эффективность | Учебные измерения upstream не выдаются за универсальную экономию токенов или времени | [Upstream protocol](https://github.com/Phelan164/codex-howto/blob/65e9712af333bea85f20030ed2b33b51308a228e/resources/engineering-loop-measurement.md) |

Список объединяет исправления отдельных устаревших upstream-примеров и дополнительные уточнения текущей документации. Он не означает, что каждая старая рекомендация встречалась во всех файлах upstream.

### Карта официальных источников

| Модули | Проверенные страницы |
|---|---|
| 00–02 | [CLI](https://learn.chatgpt.com/docs/codex/cli), [команды](https://learn.chatgpt.com/docs/developer-commands?surface=cli), [Windows](https://learn.chatgpt.com/docs/app/windows), [Windows sandbox](https://learn.chatgpt.com/docs/windows/windows-sandbox), [permissions](https://learn.chatgpt.com/docs/agent-approvals-security) |
| 03–04 | [Prompting](https://learn.chatgpt.com/docs/prompting), [Best practices](https://learn.chatgpt.com/guides/best-practices), [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [базовая конфигурация](https://learn.chatgpt.com/docs/config-file/config-basic), [справочник](https://learn.chatgpt.com/docs/config-file/config-reference) |
| 05–06 | [Skills](https://learn.chatgpt.com/docs/build-skills), [MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) |
| 07 | [Code review](https://learn.chatgpt.com/docs/code-review), [CLI commands](https://learn.chatgpt.com/docs/developer-commands?surface=cli) |
| 08–10 | [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents), [расширенная конфигурация](https://learn.chatgpt.com/docs/config-file/config-advanced) |
| 11 | [Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode), [Hooks](https://learn.chatgpt.com/docs/hooks), [Plugins](https://learn.chatgpt.com/docs/plugins), [Scheduled tasks](https://learn.chatgpt.com/docs/automations), [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk) |
| 12–13 | [Windows sandbox](https://learn.chatgpt.com/docs/windows/windows-sandbox), [конфигурация](https://learn.chatgpt.com/docs/config-file/config-reference), [контекст между чатами](https://learn.chatgpt.com/docs/customization/memories) |

### Границы проверки

Дополнение от 27 октября: повторно прочитаны [Composer Predictions](https://learn.chatgpt.com/docs/features/composer-predictions) и [Worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees). Подтверждены Terra в списке моделей подсказок и отсутствие создания permanent worktree из меню при сохранении прежних копий. Новых стабильных CLI-релизов после 0.164.0 не найдено; alpha-сборки отделены от стабильных. По находке AI-радара прочитан [README SkillSpector](https://github.com/NVIDIA/SkillSpector): сторонний анализатор, не штатная возможность Codex; условия Windows и передачи данных отражены без заявления об успешном запуске. Новые снимки зарегистрированы с SHA-256 в общем реестре.

Проверены установленные на ноутбуке **Codex CLI 0.144.5**, **PowerShell 7.6.5**, **Python 3.11.9** и **Git 2.52.0.windows.1**. Запускались только справочные команды Codex; они не обращались к модели. Справка — дополнительная проверка синтаксиса, но при расхождении с текущей документацией устаревшие рекомендации в учебник не переносятся.

В исходном учебном backend на зафиксированном коммите выполнен `unittest`: **2 теста прошли**. Отдельно воспроизведено поведение `reserve(5, -1) = 6`. Это подтверждает пригодность исходника для упражнения, а не исправность исходного модуля. Исправление оставлено читателю.

Финальные результаты технических проверок PowerShell-блоков, ссылок и HTML находятся в соседнем файле [`VERIFICATION.md`](VERIFICATION.md).

Не выполнялись установка или обновление Codex, изменение пользовательского config.toml, авторизация, подключение MCP, вызовы модели из примеров, запуск hooks, расписаний, облачных заданий или публикация. Для таких примеров проверены документация и, где возможно, локальный синтаксис. Совместимость с политиками конкретной организации и доступность функций конкретному аккаунту требуют отдельной проверки.

## Авторство и лицензия

Учебная структура и адаптированные материалы основаны на [Phelan164/codex-howto](https://github.com/Phelan164/codex-howto), коммит `65e9712af333bea85f20030ed2b33b51308a228e`. Оригинальная лицензия MIT сохранена в [LICENSE](../LICENSE) без изменения copyright notice.

Эта редакция добавляет русские объяснения, примеры PowerShell, Windows-практикум и сверку текущей документации. Материалы официальной документации пересказаны со ссылками; лицензия upstream не распространяется автоматически на страницы OpenAI. Руководство не является официальным изданием OpenAI и не обещает универсальной совместимости с будущими версиями.


## Дополнение от 26 октября 2026 года

В сравнение добавлена GPT-6 Luna по текущим [Models](https://learn.chatgpt.com/docs/models) и [Model selection](https://learn.chatgpt.com/docs/model-selection): ограниченные повторяемые задачи, идентификатор `gpt-6-luna`, усилие до Max без Ultra. Models предлагает начать с High, а Model selection приводит Luna Low для простого извлечения и точечных правок; эти ориентиры не сведены к одному обязательному уровню. Переходы между моделями и четвёртый разбор — учебные рекомендации с проверяемыми условиями, не сравнительный эксперимент.

Для [сравнения Terra, Sol и Astra](../updates/MODELS.md) дополнительно прочитан [официальный Model selection](https://learn.chatgpt.com/docs/model-selection). Назначение, имена и настройка моделей проверены по [Models](https://learn.chatgpt.com/docs/models), доступ Terra — по обзору недели. Примеры с данными, ответами и проверками — учебная адаптация, а не результат сравнительного запуска. Относительная рекомендация по затратам Sol/Astra не переносится на точные тарифы или преимущество Terra по цене.

Появление GPT-6.1 Terra, планы доступа и ограничения подтверждены [официальным обновлением недели](https://learn.chatgpt.com/docs/whats-new/october-26-30-2026). Минимальная версия CLI 0.159.0, идентификатор `gpt-6.1-terra` и выбор модели через Advanced сверены со [справочником моделей](https://learn.chatgpt.com/docs/models). Отсутствие доступа к инструменту не компенсируется выбором модели. Снимки двух страниц загружены 26 октября и зарегистрированы в `daily_update_sources` [реестра](../sources-manifest.json).

Вечерняя проверка AI-радара не нашла новых находок по сравнению с дневной: 160 результатов. Личные мнения о моделях и подписках, неподтверждённые заявления о блокировках и случайные упоминания не использованы как основания для публикации.

<a id="radar-practice"></a>
## Практическое использование по материалам AI-радара

На 24 октября 2026 года поиск `codex` в AI-радаре вернул 155 находок. Это размер поисковой выдачи, а не число уникальных статей о Codex: в ней есть дубли и случайные упоминания. Просмотрены заголовки и доступные описания, затем прочитаны первоисточники выбранных сценариев. Личные заметки и весь исходный экспорт не включены в публичный репозиторий.

| Сценарий | Источник идеи | Проверка и границы |
|---|---|---|
| Визуальный цикл | [Статья Пименова](https://pimenov.ai/articles/codex-desktop-visual-design-loop/) | [OpenAI Browser](https://learn.chatgpt.com/docs/browser), [Image inputs](https://learn.chatgpt.com/docs/image-inputs); встроенный браузер не приписывается CLI, оценки качества автора не воспроизводились |
| Figma → код | [Пост Александра Полякова](https://t.me/countwithsasha/835) | [Официальная документация Figma MCP](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server); чтение и запись имеют разные условия доступа |
| Цветовые токены | [Colormason README](https://github.com/vladzima/colormason) | Сторонний проект; проверяет заданные пары контраста, не весь интерфейс |
| Презентация | [Codex Slides README](https://github.com/nexu-io/codex-slides) | Раздел Troubleshooting подтверждает экспорт PPTX как полноформатных изображений; редактируемые объекты пока в roadmap |
| Конкуренты | [Методика Пименова](https://pimenov.ai/knowledge/kak-sobrat-dannye-saytov-konkurentov-dlya-codex/) | Проверена страница автора; пример в руководстве уменьшен до пилота и не обещает готового конвейера сбора |
| Схема по коду | [Archify README](https://github.com/tt-a1i/archify) | Сторонний skill; ссылки на код помогают проверке, но не гарантируют истинность всех выводов |
| Деловая процедура | [Пост о рекламном skill](https://t.me/countwithsasha/837), [SKILL.md автора](https://github.com/artwist-polyakov/polyakov-claude-skills/blob/main/plugins/blogger-ads-skill/skills/blogger-ads-skill/SKILL.md) | [OpenAI Build skills](https://learn.chatgpt.com/docs/build-skills) подтверждает механизм; пример адаптирован к подготовке предложения, предметные юридические нормы не пересказываются |

Сверка README не является тестом совместимости с Windows или результатом установки. Новые снимки с хешами отмечены в [общем реестре](../sources-manifest.json); полные тексты источников не распространяются. Дата старой находки в радаре не считается датой нового релиза.

[← Оглавление](../README.md)
