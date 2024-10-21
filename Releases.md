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