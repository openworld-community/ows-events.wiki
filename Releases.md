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