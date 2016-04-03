Данная инструкция пока не покрывает файлы, необходимые для a9lh, это будет добавленно позже.

### Подготовка для запуска хака

1. Качаем приложение, для запуска .3dsx и, соответственно, CFW, homebrew, etc.
  * [homebrew launcher](https://smealum.github.io/ninjhax2/boot.3dsx)
  * его [более удобную модификацию](https://github.com/mashers/3ds_hb_menu/raw/master/launcher.zip)
  * [целый набор утилит с ним](https://smealum.github.io/ninjhax2/starter.zip)
2. Качаем программы для работы с эмунандом, сиснандом, a9lh, картами и прочим.
  * [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases)
  * [EmuNAND9](https://github.com/d0k3/EmuNAND9)
3. Качаем CFW на выбор
  * [AuReiNAND](https://github.com/AuroraWright/AuReiNand/releases)
  * [CakesFW](https://github.com/mid-kid/CakesForeveryWan/releases)
  * [ReiNAND](https://github.com/Reisyukaku/ReiNand/releases)
4. Распаковываем файлы в корень нашей карты и делаем копию. (При создании эмунанда карта форматируется и чтобы не качать всё заного, просто закинешь обратно)
5. Запускаем хак по выбору.
  * [browserhax](https://yls8.mtheall.com/3dsbrowserhax.php)
  * [ninjhax](https://github.com/for2ch/Pirate-F.A.Q/wiki/Ninjhax)
6. Запускаем `EmuNAND9` и на выбор
  * Делаем полную установку Эмунанда
  * Делаем уставновку эмунанда/реднанда и копируем туда сиснанд
7. Копируем файлы из копии нашей карты.

Теперь у вас рабочий CFW. Осталовь только заинжектить в эмунанд/сиснанд FBI и можно пиратить.

### Инжектим FBI

1. Качаем [FBI](https://github.com/Steveice10/FBI/releases), он нужен, чтобы ставить наши .CIA игры на консоль.
2. Качаем утилиты, которые понадобятся для замены `health and safety` на `FBI` и распаковываем в удобную нам директорию
  * [Оригинал](https://github.com/d0k3/Universal-Inject-Generator)
  * [Версия с интерфейсом](https://github.com/Shadowtrance/Universal-Inject-Generator-Csharp)
3. Запускаем `Decrypt9WIP`
  * Заходим в меню эмунанда
  * Дампим хелс энд сейфти
  * Копируем дамп в папку `input` утилиты по выбору
  * Туда же копируем интеремующий нас .CIA (FBI)
  * Запускаем утилиту `go.bat`
  * Копируем получившийся фаил на карту
  * Инжектим

Готово. Теперь в эмунанде есть работающий FBI и можно пиратить все игры.