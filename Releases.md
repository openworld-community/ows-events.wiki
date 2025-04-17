# List of releases
## June 26, 2024
### Status: Prod, July 3, 2024
### Release notes
##### Improve google analytics
  - split create event and edit event into different analytics events
  - add analytics after successfull login
##### Improve seo
##### Update workflows and issue templates
  - add new issue templates
  - update node version to 18 in linter workflow  
##### Add micro-markup for support page
##### Refactor event page
##### Fix bugs
  - fix fonts on cooperation page
##### Minor change favicon (increase size)
***
## July 11, 2024
### Status: Prod
### Release notes
#### New "About" page
#### Fix seo
  -  Fix indexing google analytics
***
## August 19, 2024
### Status: Prod
### Release notes
#### Исправления текста на странице about
#### Изменения домена для гугл аналитики
#### Добавление кнопок удалить/редактировать в личный кабинет
#### Исправление редиректа после авторизации
#### Исправление иконок
#### Добавление локализации стран и городов
#### Исправление авторизации через имейл
#### Исправление редиректа после создания ивента
#### Актуализация стилей согласно дизайну
#### Добавление заголовков на главной
#### Исправление бага с ценой (валютой) на странице создания ивента
***
## September 23, 2024
### Status: Prod, September 24, 2024
### Release notes
#### FIX: 1356 profile icons color
#### FEATURE: 1174 added markap json-ld on main
#### FIX: 1374 canonical link added
#### FIX: 1370 fixed button paddings and the position
#### FIX: 1358 headings
* Cherry-pick d30590e7109beb2730d1dd660c01ba4dc77f05b7: removed capital letters
#### FIX: 1365 image fix
#### FEATURE: 1319 refactor event card user page
* minor size change
* image code optimization
* media query optimized with min-width only
* moved to deprecated path
* button fixed. the last event card was blocked by it
* fix alt and paddings also added min height for description
* added localization
* fixed positions of buttons on top
* fixing styles
* minor style changes
* Rename userButtons.vue to UserButtons.vue
* refactoring my events page and and event card
* fix from background to img
#### FEATURE: 1360 main card
* time fixed and all data via format as string;
* styles in detailes info
#### FIX: 1357 tags sized fixed
* removed nonfunctional Lazy prefix;
* line-height in rem;
* tags sizes fixed;
#### FIX: 1353 Revert unsuccessfult attempt to use mongodb $$NOW in used tags functions
#### FEATURE: 1296 global styles, page support
* поправил font-family для question;
* Cherry-pick cca10c0512aae31d523f0ec0cc02a4b8f8f79efc: согласно глобал плюс корекция стилей
#### FEATURE: 1296 global styles, page cooperation
* Cherry-pick 0d60deb8a005e2ce26e990d561926e37b39b0f9b: Merge branch 'main' into feature/1296-global_styles_cooperation;
* Cherry-pick 44a09a6efa78bea70775cb21475190dbee12ef14: стили согласно глобальных
#### FEATURE: 1296 global styles, page about;
* Cherry-pick from 397a31b1c5aceb3ede3662af4d5414e0dbe3e9cf: корекция глобальных стилей согласно фигме;
* добавил глобальные стили 
***
## October 2, 2024
### Status: Prod
### Release notes
#### [FIX 1387: Time change when edit event](https://github.com/openworld-community/ows-events/pull/1400/commits/d1e1fa860dd32d32aba0bbe74befb69d28fd3b4a)
* Remove console.log
* Fix types
* Fix timezones bug when edit event
* date for initial value while edit fixed
#### [FEATURE: main page refactoring](https://github.com/openworld-community/ows-events/pull/1400/commits/64bb154ab4e0e73fe96b5eeb83e75b75ce6cecc6)
* removed console.log
* fixed second date - temoved utc in datepicker
* types removed to common/location
* removed store from main page
#### [FIX: Logo click](https://github.com/openworld-community/ows-events/pull/1400/commits/6c5e66ac6929802e8af473146d5a1ccbf884caf9)
* fixed logo click
* fixed go to home log0-click
***
## November 8, 2024
### Status: Prod, Dec 17, 2024
### Release notes
#### [FEATURE 1416:](https://github.com/openworld-community/ows-events/pull/1460/commits/dc2e2ef09473c3a9366de2f17472a92e0ef54a0e)
* changed title and descrition length
#### [FEATURE 1142: frontend build optimization](https://github.com/openworld-community/ows-events/pull/1460/commits/e8640af687daf0e60f85f1d642f96e1357a29eab)
* Add workflows and new docker-compose files for prod and demo environments
* Update build-and-push-test.yml
* Update deploy-test.yml
* Add login back
* Remove login (try to access public image)
* Remove unused imports
* Change win config
* Remove tokens;
* Change dev config to work with new env variables;
* Remove console.log
* Add new test workflow;
* Remove autotrigger of old workflow;
* Change backend env variables name
#### [FEATURE 1401: create event poster](https://github.com/openworld-community/ows-events/pull/1460/commits/c0e4d769f5a48c5113369b10d976440ca1fbcd32)
* poster chenged
* fixed shrinking of poster when descr big and organizer on desktop
* cherry-pick: poster fixed and positioned in ebent page
* добавил картинку поправил стили
* Правки по стилям и названиям
* Правки связанные с переводом
* правки названия container
* Добавил в переводы поле poster . Вернул глобал стиль для btn
* Убрал класс font-size и сделал кнопки через position
* Поправил перевод
* Заменил бэкграунд, кнопки нарисованы
* Сделал постер отдельным компонентом
* Изменил стили для текста согласно фигма
* Поправил имя класса
* Удалил из Icon.vue
* Убрал itemprop
* Правки от теста гит
* Правки языка
* Правки
* Поправил стили
* Стили и адаптив
* Карточка событий плюс через компонент
* cherry-pick: Карточка событий1
#### [FIX 1436: Profile button text](https://github.com/openworld-community/ows-events/pull/1460/commits/9a2387bc95985dd48f444466cb49f34c1aa789f9)
* Текст Личный кабинет
* Поменял имя кнопки
#### [FIX 1438: registration link text](https://github.com/openworld-community/ows-events/pull/1460/commits/6d016bca403aa7aca2ddc157c09770305105f3bd)
* Изменил текст
* Изменил "Регистрация аккаунта"
***
## November 27, 2024
### Status: Prod, Dec 17, 2024
### Release notes
#### [FEATURE 1402: integration s3 for storing images](https://github.com/openworld-community/ows-events/pull/1495/commits/fc56294d8f12f7e73f21bb9fb369db85b2ea71fe) 
* Cherry-pick https://github.com/openworld-community/ows-events/commit/59de3e7efc3364fd952f1c1e6c98c04522b4ea00:
  * Add s3 integration with a hetzner object storage
* Cherry-pick https://github.com/openworld-community/ows-events/commit/7788b2bd63b813a2d080b464ffe234749de4d300;
  * Fix image deletion;
  * Fix required s3 creds;
* cherry-pick https://github.com/openworld-community/ows-events/commit/9ea053c2cfefb1fff136a65fe383bc9046feac66:
  * Fix wrong env naming
  * Add log for cases when s3 cred dont entered fully
  * Fix displaying img problem
* Add forgotten env variable S3_ENDPOINT
#### [FIX 1423: event page go back button](https://github.com/openworld-community/ows-events/pull/1495/commits/85310d0becaeae707a26bb0acbea47140357bce8) 
* console removed
* removed back buttons on mobile, returned title on mobile, refactor header
#### [FIX 1473: fixing delete event on desktop](https://github.com/openworld-community/ows-events/pull/1495/commits/16e3691c3ae969d95395a4cf38f121ff23403712)
#### [FEATURE 1440: spacing and picture size](https://github.com/openworld-community/ows-events/pull/1495/commits/b116a4b9409aed6218cad18590cf33db596848d2) 
* minor fix
* aspect ratio 16/9 image changed
* wrapping and adding divider
* row gap between events
* added some loader and not found properties
* Cherry-pick https://github.com/openworld-community/ows-events/commit/c7aed36e33c89d6b9a784923b4fd2a8a6edda9d4:
  * deleted duplicated properties
* 16/9 on the main page
* 16/9 image on preview
* edited on 5px for mobile
* deleted unusable property
#### [FEATURE 1496: disable staging indexation](https://github.com/openworld-community/ows-events/pull/1495/commits/e50d9ad578931c69a1ac072dc892e792cff2b258) 
* Remove indexation on dev, test and demo environments;
* Update nuxtjs/robots config;
* Update nuxtjs/robots;
#### Remove triggers of old demo and prod workflows
### Hotfixes:
#### [FIX 1502: word breaking fix](https://github.com/openworld-community/ows-events/pull/1507/commits/20001cfe5cc7e77096bf11f08a3cb696726b1224) 
* Change word breaking to break-word;
#### [FEATURE 1503: mobile pages favourites and my events](https://github.com/openworld-community/ows-events/pull/1507/commits/46fc8fcbaa6c5f09df8ea1645027d2d47e626f73) 
* Fix forgotten styles
* Fix spacing and unify headers logic
* Fix titles on mobile;
***
***
## December 23, 2024
### Status: Demo, Dec 24, 2024
### Release notes
#### [FIX 1457: price icon](https://github.com/openworld-community/ows-events/pull/1501);
#### [FIX 1503: mobile page titles](https://github.com/openworld-community/ows-events/pull/1505);
#### [FEATURE 1428: pagination;](https://github.com/openworld-community/ows-events/pull/1542/commits/dbee1054376c30df0043531111dec65596540fe2)
* Fix spacing between filters and events
* небольшие изменения стилей
* style changes
* Добавлены иконки исправлены стили
* Fix bug with controls shown on mobile|tablet pages when no events were exist
* добавлена и обновлена документация
* Cherry-pick https://github.com/openworld-community/ows-events/commit/756aa1c5c1cb032fc1dd751ce5420222ddcf37b5: лишние надписи снизу перенесены в пагинацию
* фикс на предупреждения ?? ts
* Стилизация, и расположение элементов под дизайн
* Добавление, фиксы иконок и картинок
* Фиксы стилей и количества ивентов на странице в зависимости от разрешения
* Fix typo
* Cherry-pick https://github.com/openworld-community/ows-events/commit/ff701da2f8b616177938a9c99e0f71ce26f4a233: Add city and country * pagination
* Refactor api request (tmp)
* добавлены inject
* Предварительная версия пагинации
* Fix types
* Fix types
* Add pagination backend
#### [FIX 1472: Заголовки поставлены в центр на мобильном и планшетном разрешнии](https://github.com/openworld-community/ows-events/pull/1542/commits/f2b6cb39661c2817b4533d2acf865f625d643cc6)
#### [FIX 1450: icons color profile page](https://github.com/openworld-community/ows-events/pull/1542/commits/09de6937393dd2d8857572f2bf90905ba56de3f9)
* Cherry-pick https://github.com/openworld-community/ows-events/commit/d3a5234804e1b80172ff01448327236a6a310bbd: incident/1450-changing-the-colour-of-icons-in-the-personal-account
#### [FEATURE 1490: rendering optimization](https://github.com/openworld-community/ows-events/pull/1542/commits/53fed674e54e993f06e39176d761f64a9fcdbb8b)
* config changed
* img updated on NuxtImg
* nuxt.config update
#### [FEATURE 1480: SEO optimization](https://github.com/openworld-community/ows-events/pull/1542/commits/903f2d610a868fdcaaf7359c50060f060cd67107)
* Remove canonical
* Fix year in keywords
* Fix types
* Refactor pagination a bit to optimize requests;
* Optimize SEO;
#### [FIX 1464: double event in ld+json](https://github.com/openworld-community/ows-events/pull/1542/commits/f2c80cbe08dcd79da97c01ec4ea4c0735c187945)
* Remove calculating ld+json date on server side
#### [FIX 1524: pagination highlight](https://github.com/openworld-community/ows-events/pull/1542/commits/6595cfb1ae2711ecd2d89550e143010b3af0a965)
* Фикс с обновлением стилей пагинации, обновлена документация
#### [FIX 1452: support icon color](https://github.com/openworld-community/ows-events/pull/1542/commits/0a8cc7cbb396d078330592810a77d896fc9719ed)
* Изменен цвет иконки в соответствии с макетом
#### [FIX 1517: cooperation page, text centred](https://github.com/openworld-community/ows-events/pull/1542/commits/c06b3740acacdd190375afcf1db916763a496984)
* Заголовк поставлен на центр на планшете, переделано на min-width
#### [FIX 1433: delete paypal](https://github.com/openworld-community/ows-events/pull/1542/commits/d3831d49e13c759c8c495b18b2751dcd44aa6344)
* deleted paypal and style fixes
#### [FIX 1486: change name to an event](https://github.com/openworld-community/ows-events/pull/1542/commits/a8320968a8c1120c93688373ceb2cabb7e4dc985)
* updated on Create an event
* changed all iterations of create event on Create new event
#### [FIX 1538: fix static rendering problem](https://github.com/openworld-community/ows-events/pull/1542/commits/8cf0e4f042c28e25359ca2fce463152cacf0042f)
* updated static on client side
***
## January 23, 2025
### Status: Prod, Jan 24, 2025
### Release notes
#### [FIX 1549: Change colour of logout icon](https://github.com/openworld-community/ows-events/pull/1557/commits/c6ba19ba4062f1de900d3e2c32b90745b78fd804)
#### [FEATURE 1243: Добавлена и настроена библиотека генерации sitemap](https://github.com/openworld-community/ows-events/pull/1556)
* Sitemap library added and configured
* Fix types
* Add controller for seo purposes
* Add api for seo purposes
* Add types for seo purposes
* Reforge frontend sitemap.xml generation
* Fix types
* [Exclude pages](https://github.com/openworld-community/ows-events/pull/1563/commits/89c5d6e5e86563cef6dbfc8315d0796df4459a02)
#### [IMPROVE: Add prometheus metrics and traefik dashboard](https://github.com/openworld-community/ows-events/pull/1563/commits/51faf441fd5c04ff0e06ed02d6dd6a8bf0c0ca2a)
* Fix escaping
* Update traefik version (hotfix)
***
## February 01, 2025
### Status: Prod, Feb 3, 2025
### Release notes
#### [Feature 1420: 1420 - Добавление и удлаение из избранного с главной страницы](https://github.com/openworld-community/ows-events/issues/1420)
* [Add special variable '$event' to custom Button and LikeButton components providing possibility to use event modifiers](https://github.com/openworld-community/ows-events/pull/1567/commits/ae5a6a968a0fa2cb86ec1a4f982271a7c8c98961)
* [Add LikeButton component near title in event preview card.](https://github.com/openworld-community/ows-events/pull/1567/commits/e7fdef3676f992b391ee26aacaf00f4dbe90288c)
* Update styles
#### [IMPROVE: Fix/fix wrong redirect code for main page](https://github.com/openworld-community/ows-events/pull/1569)
* Add correct status code for main page redirect
* Change wrong prefixes
***
## February 21, 2025
### Status: Prod, Feb 28, 2025
### Release notes
#### [FIX 1381: стили на странице страны](https://github.com/openworld-community/ows-events/pull/1582/commits/00c7d66e6b708f054572ed9f7d631d6bf662af6d)
* cherrypick c6db36dbd64429ff45b46a0ac47e76d6f03994d7: incident/1381-fix-styles-on-the-country-page
#### [FIX 1471: Исправление расположения иконок в футере на планшете https://github.com/openworld-community/ows-events/pull/1575](https://github.com/openworld-community/ows-events/pull/1582/commits/1367d0a2c385db15bfb8f700939d05eaad993f1f)
* Fix icons placement on tablet;
* Component need refactoring;
#### [FIX 1554: Исправление модального окна на планшете](https://github.com/openworld-community/ows-events/pull/1576)
* Fix modal background
* Add picture for tablet modal info
* Fix picture for tablet modal info
#### [FIX 1574: Начертание шрифта](https://github.com/openworld-community/ows-events/pull/1582/commits/799952c01c7b8cfdab227fc52d229e5efb7037a7)
* incident/1574-make-the-font-bold-the-same-in-different-browsers
#### [FIX 1577: обрезка ссылок после якоря](https://github.com/openworld-community/ows-events/pull/1582/commits/277d11bd59894e3d5617e5519689f25f27a5b36c)
* trimming link after #(anchor) symbol (#1577)
***
## March 05, 2025
### Status: Review, March 05, 2025
### Release notes
#### [FEATURE 1579: Add wsrv to images at the event page](https://github.com/openworld-community/ows-events/pull/1591/commits/e4e9bf50f2f7946955721b2018e367d668a24d2a)
#### [FIX 1463: incident google icon blinking](https://github.com/openworld-community/ows-events/pull/1591/commits/b51119ffbff0a6b3b936eda3386ddc61b6ec12e4)
#### [FIX 1588: Add correct transformation cities and countries to url in sitemap](https://github.com/openworld-community/ows-events/pull/1591/commits/fb9871c383adb8a1faa7a00f2f5de9cf57b443e1)
#### [HOTFIX: fix ld-json problem](https://github.com/openworld-community/ows-events/pull/1591/commits/0b25e4dc38150712cb4036e177a25dd13761d6e4)
#### ~~[FEATURE 1585: Add validation on backend](https://github.com/openworld-community/ows-events/pull/1591/commits/7a9c8b8f4ddc543079622c20dbe49982c22c22ab)~~
***
