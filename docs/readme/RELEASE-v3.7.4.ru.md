> **Это неофициальный перевод.** Автор программы и правообладатель: [zheznanohana](https://github.com/zheznanohana) и [участники проекта nekodrop](https://github.com/zheznanohana/nekodrop/graphs/contributors). Этот форк не связан с автором и не одобрен им.
>
> **Скачать:** установщик `nekodrop-3.7.4-setup.exe` берите только из [официального релиза v3.7.4](https://github.com/zheznanohana/nekodrop/releases/tag/v3.7.4). Здесь он не выкладывается. Русский язык в нём уже есть.

## nekodrop 3.7.4 (Stable): что нового

**Обновление с v3.6.5** включает всё из предварительных версий v3.6.6–v3.7.3 и из этого выпуска.

#### Новое в этой версии

- **Логотип-надпись подстраивается под толщину линий темы**: в стандартном оформлении линии тонкие, поэтому надпись в заголовке окна стала тоньше, меньше и мягче по цвету. В темах с толстыми рамками, например пиксельных, она жирная, в остальных — нечто среднее.
- **Скорость передачи на радаре больше не обрезается**: если под устройством не хватает места, показывается только прогресс. В виде списка скорость видна, как и раньше.
- **Более надёжный возврат карты системе** ([#804](https://github.com/zheznanohana/nekodrop/issues/804), [#806](https://github.com/zheznanohana/nekodrop/issues/806), спасибо [YoungSx](https://github.com/YoungSx)): если штатный драйвер на месте, но не запустился, nekodrop перезапускает устройство, а не устанавливает драйвер заново. Если MT7921 или MT7922 только при остановке сообщает, что пропала с шины, это тоже запоминается: nekodrop не трогает карту, просит отключить питание компьютера и продолжает работу, когда карта вернётся.

#### Интерфейс и темы

- Значок и название в заголовке окна объединены в одну анимированную надпись. Две буквы «o» в ней — кошачьи глаза: они показывают запуск, готовность, передачу, успех, ошибку и паузу. По нажатию открывается единое меню вместо двух прежних.
- Темы теперь меняют не только цвета, но и формы, контуры, тени, значки, фон, радар, шрифт и анимацию. В разделе «Настройки → Общие» можно заменить отдельные элементы своими картинками и экспортировать результат. В магазине появились категории и первые темы, а ИИ-ассистенты могут просматривать и применять темы.
- Четыре режима сети получили понятные названия и картинки: «Wi-Fi и AirDrop вместе», «AirDrop только при обмене», «Только AirDrop, без Wi-Fi» и «AirDrop выключен» ([#749](https://github.com/zheznanohana/nekodrop/issues/749)).
- Модули и темы устанавливаются двойным щелчком. Перетаскивание файлов и контекстное меню используют общее окно отправки, история открывается в главном окне, а на сенсорных экранах появляется сенсорная клавиатура. Спасибо [loikuan](https://github.com/loikuan) за подробный отзыв ([#771](https://github.com/zheznanohana/nekodrop/issues/771)).

#### AirDrop и карты Wi-Fi

- nekodrop показывает готовность только после того, как AirDrop действительно запустился. Устройства Apple реже пропадают из списка при смене Bluetooth-адреса, улучшены повторные попытки и синхронизация, а iPhone теперь видит и те ПК, где мало места для Bluetooth-объявлений ([#720](https://github.com/zheznanohana/nekodrop/issues/720), [#725](https://github.com/zheznanohana/nekodrop/issues/725), [#726](https://github.com/zheznanohana/nekodrop/issues/726), [#730](https://github.com/zheznanohana/nekodrop/issues/730), [#760](https://github.com/zheznanohana/nekodrop/issues/760), спасибо [yanritian](https://github.com/yanritian)).
- **Intel:** AC 9560 (8086:A370) может оставаться в сети Wi-Fi во время работы AirDrop, экспериментально ([#799](https://github.com/zheznanohana/nekodrop/issues/799), спасибо [tfytdyit](https://github.com/tfytdyit)). Новая карта: AC 9260 (8086:2526), AirDrop только при обмене ([#777](https://github.com/zheznanohana/nekodrop/issues/777), спасибо [huangkezhe](https://github.com/huangkezhe)). BE200 меньше теряет скорость при отправке больших файлов, а веб-страницы при этом открываются быстрее. BE201 по умолчанию отправляет агрегированные кадры и реже вызывает подтормаживание мыши в простое ([#744](https://github.com/zheznanohana/nekodrop/issues/744), [#751](https://github.com/zheznanohana/nekodrop/issues/751), [#695](https://github.com/zheznanohana/nekodrop/issues/695), [#709](https://github.com/zheznanohana/nekodrop/issues/709), спасибо [Zhanyuanium](https://github.com/Zhanyuanium)).
- **Realtek:** новая USB-карта RTL8851BU, уровень Gold ([#775](https://github.com/zheznanohana/nekodrop/issues/775), [#779](https://github.com/zheznanohana/nekodrop/issues/779), [#798](https://github.com/zheznanohana/nekodrop/issues/798), спасибо [WYCJames000](https://github.com/WYCJames000)). Исправлено: RTL8821CE / RTL8821CU могли не обнаруживаться или не передавать файлы ([#694](https://github.com/zheznanohana/nekodrop/issues/694)).
- **MediaTek:** исправлены остановки приёма и дублирование пакетов на некоторых картах. Если рядом несколько устройств Apple, переход одного из них в энергосбережение больше не мешает передаче с другим ([#721](https://github.com/zheznanohana/nekodrop/issues/721)–[#723](https://github.com/zheznanohana/nekodrop/issues/723), [#783](https://github.com/zheznanohana/nekodrop/issues/783), спасибо [Starship30](https://github.com/Starship30)).
- **Qualcomm:** для WCN7850 добавлена плата 80001EAC; исправлена большая утечка памяти при каждом запуске ([#743](https://github.com/zheznanohana/nekodrop/issues/743), [#766](https://github.com/zheznanohana/nekodrop/issues/766), спасибо [linyusenzz](https://github.com/linyusenzz)).
- Карты Qualcomm и MediaTek выбирают начальный канал AirDrop по вашей стране или региону ([#758](https://github.com/zheznanohana/nekodrop/issues/758), спасибо [chn-mx](https://github.com/chn-mx)).

#### Сеть и возврат карты

- После аварийного выключения nekodrop при запуске системы проверяет состояние карты и пытается её вернуть. Статический IP, DNS и дополнительные параметры сохраняются и восстанавливаются отдельно для каждой карты, а ПК с подключённым кабелем после передачи тоже возвращается в свою сеть Wi-Fi ([#719](https://github.com/zheznanohana/nekodrop/issues/719), [#718](https://github.com/zheznanohana/nekodrop/issues/718), [#727](https://github.com/zheznanohana/nekodrop/issues/727), [#779](https://github.com/zheznanohana/nekodrop/issues/779)).
- В режиме «Wi-Fi и AirDrop вместе» сохраняется тип сети Windows (общедоступная или частная) либо выбранный вами. Помощник для Clash перезапускается сам ([#757](https://github.com/zheznanohana/nekodrop/issues/757), спасибо [gavinzhangth](https://github.com/gavinzhangth)). Radmin VPN больше не считается проводным подключением ([#753](https://github.com/zheznanohana/nekodrop/issues/753), спасибо [Shigz007](https://github.com/Shigz007)).

#### Обмен с Android и файлы

- **Xiaomi Share:** находит по Bluetooth телефон с тем же аккаунтом, если его нет в списке, автоматически предпочитает Wi-Fi и больше не обрывает передачу больших файлов в режиме «Все» ([#800](https://github.com/zheznanohana/nekodrop/issues/800), [#746](https://github.com/zheznanohana/nekodrop/issues/746), [#761](https://github.com/zheznanohana/nekodrop/issues/761), спасибо [elysia703](https://github.com/elysia703), [bighamx](https://github.com/bighamx), [yanritian](https://github.com/yanritian)).
- **MTA v1:** при отправке с ПК создаётся настоящая группа Wi-Fi Direct, а если телефон не подключился, данные для подключения предлагаются снова. Исправлено искажённое имя ПК на телефонах Honor ([#735](https://github.com/zheznanohana/nekodrop/issues/735), [#739](https://github.com/zheznanohana/nekodrop/issues/739), [#750](https://github.com/zheznanohana/nekodrop/issues/750), спасибо [TongWei-TV](https://github.com/TongWei-TV)).
- При преобразовании HEIC в JPG сохраняются время съёмки, данные камеры, место и широкий цветовой охват; новый режим переводит фото в JPEG, а видео оставляет в исходном формате ([#790](https://github.com/zheznanohana/nekodrop/issues/790), [#793](https://github.com/zheznanohana/nekodrop/issues/793), [#724](https://github.com/zheznanohana/nekodrop/issues/724), спасибо [Everyone-Woohoo](https://github.com/Everyone-Woohoo)). Место съёмки записывается в JPG, поэтому проверяйте файл, прежде чем пересылать его.
- Если Windows отклоняет сертификат драйвера, установщик пробует другой способ, а при неудачной загрузке прошивки в журнал записываются адрес и причина ([#787](https://github.com/zheznanohana/nekodrop/issues/787), [#762](https://github.com/zheznanohana/nekodrop/issues/762)).

---

- Оригинал: [описание релиза на английском и китайском](https://github.com/zheznanohana/nekodrop/releases/tag/v3.7.4) · [все изменения с v3.6.5](https://github.com/zheznanohana/nekodrop/compare/v3.6.5...v3.7.4) · [политика подписи кода](https://github.com/zheznanohana/nekodrop/blob/main/docs/CODE-SIGNING.md)
- Лицензия: [GPL-2.0](https://github.com/zheznanohana/nekodrop/blob/v3.7.4/LICENSE), как и у оригинала. Перевод распространяется на тех же условиях, без каких-либо гарантий.
- Ошибки в самой программе сообщайте [автору](https://github.com/zheznanohana/nekodrop/issues), а правки перевода интерфейса предлагайте на [Crowdin](https://crowdin.com/project/nekodrop).
