[Ссыкла]() на более подробную версию. Там же полная инструкция по установке a9lh. *УДАЛЕНА, ПОКА НЕ ОБНОВИТСЯ ПЕРЕВОД ДЕЛАЙ ПО [АНГЛИЙСКОМУ ОРИГИНАЛУ](https://github.com/Plailect/Guide/wiki)*

### Подготовка (одинакова для всех версий)

1. Качаем приложение, для запуска .3dsx и, соответственно, CFW, homebrew, etc.
  * [Starter kit](https://smealum.github.io/ninjhax2/starter.zip) ([Пикча для референса](https://raw.githubusercontent.com/for2ch/Pirate-F.A.Q/master/misc/HBL.jpg))
  * Опционально в дополнение к нему качаем
    * [более удобный Homebrew launcher](https://github.com/mashers/3ds_hb_menu/raw/master/launcher.zip) ([Пикча для референса](https://raw.githubusercontent.com/for2ch/Pirate-F.A.Q/master/misc/GL.jpg))
2. Качаем программы для работы с эмунандом, сиснандом, a9lh, картами и прочим.
  * [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
  * [EmuNAND9](https://github.com/d0k3/EmuNAND9/releases)
3. Качаем CFW на выбор
  * [AuReiNAND](https://github.com/AuroraWright/AuReiNand/releases)
  * [CakesFW](https://github.com/mid-kid/CakesForeveryWan/releases)
  * [ReiNAND](https://github.com/Reisyukaku/ReiNand/releases)
4. Распаковываем файлы в корень нашей карты и делаем копию. (При создании эмунанда карта форматируется и чтобы не качать всё заного, просто закинешь обратно)

### Для приставок версии 9.0.0-9.8.0
5. Запускаем [browserhax](https://yls8.mtheall.com/3dsbrowserhax.php)
6. Запускаем `EmuNAND9` и на выбор
  * Делаем полную установку Эмунанда
  * Делаем уставновку эмунанда/реднанда и копируем туда сиснанд
7. Копируем файлы из копии нашей карты.
8. Заходим в настройки тем
9. Запускаем `browserhax`
10. Запускаем `menuhax_manager` и настраиваем его, скажем, на запуск крестовиной вниз, после чего устанавливаем
11. Готово! Для запуска хоумбрю лончера достаточно нажать заданную комбинацию при запуске консоли.

### Для приставок версии 9.9.0-10.5.0
5. Меняем дату и время в настройках на 1 января 2000 года, 00:00
6. Открываем браузер, идём в настройки и стираем все сейвы
7. Выполняем все шаги как для версии 9.0.0-9.8.0

### Для приставок версии ниже 9.0.0
Следуем [этой](https://github.com/for2ch/a9lh_rus/wiki/%D0%A7%D0%B0%D1%81%D1%82%D1%8C-2---Downgrading) инструкции до 18 шага и повторяем все шаги для версии 9.0.0-9.8.0

### Для приставок версии 10.6.0-10.7.0 
Понадобится либо [ninjhax](https://github.com/for2ch/Pirate-F.A.Q/wiki/Ninjhax), либо окаринахакс.
После этого выполняем действия как для версии 9.0.0-9.8.0, заменив `browserhax` на `ninjhax`

Теперь у вас рабочий CFW. Осталовь только заинжектить в эмунанд/сиснанд FBI и можно пиратить.

### Инжектим FBI (одинакова для всех версий)

1. Качаем [FBI](https://github.com/Steveice10/FBI/releases), он нужен, чтобы ставить наши .CIA игры на консоль.
2. Качаем утилиты, которые понадобятся для замены `health and safety` на `FBI` и распаковываем в удобную нам директорию
  * [Оригинал](https://github.com/d0k3/Universal-Inject-Generator)
  * [Версия с интерфейсом](https://github.com/Shadowtrance/Universal-Inject-Generator-Csharp)
3. Запускаем `Decrypt9WIP`
  * Заходим в "EmuNAND Options"
  * Выбираем "Health & Safety Dump"
  * Копируем дамп в папку `input` утилиты по выбору
  * Туда же копируем интересующий нас .CIA (FBI)
  * Запускаем утилиту `go.bat`
  * Копируем `FBI_inject_with_banner.app` на карту
  * Инжектим

Готово. Теперь в эмунанде есть работающий FBI и можно пиратить все игры.