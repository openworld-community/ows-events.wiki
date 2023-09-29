### Фронтенд

**Доступный функционал**<br>
Основной вид (общий):<br>
* общий список будущих и прошедших мероприятий<br>
* просмотр мероприятий с фильтрацией по странам и городам.<br>
* более подробное описание каждого мероприятия<br>
* регистрация на сайте (в данный момент только через Телеграм)<br>

Вид зарегистрированного пользователя:<br>
* Личный Кабинет (юзерпэйдж)<br>
* создание и редактирование мероприятий<br>
* список "Мои мероприятия"<br>
* помечать мероприятия как Избранное

### Модерация
Каждый ивент после создания проходит модерацию в следующем порядке:<br>
1. [Автомодерация](https://discord.com/channels/1117875108787273838/1154859520959455295) - занимает неск. секунд.<br>
Если ивент не прошёл автомодерацию, он уходит на ручную модерацию.<br>
2. Ручная модерация: ивент принимается, либо отклоняется:<br>
* Прод
* Демо
* Тестовый

### Бэкенд
[Тык](https://github.com/openworld-community/ows-events/wiki/%D0%A7%D1%82%D0%BE-%D1%82%D0%BE-%D0%BE-%D0%B1%D1%8B%D1%82%D0%B8%D0%B8-%D0%B1%D1%8D%D0%BA%D0%B5%D0%BD%D0%B4%D0%B5%D1%80%D0%B0) - вводная статья для бэкендеров

### Тестирование
Сайты:<br>
Прод: [Главный сервер - afisha.peredelano.com](https://afisha.peredelano.com)<br>
Демо: [Демо-сервер - poster-demo-peredelano.orby-tech.space/](https://poster-demo-peredelano.orby-tech.space/)<br>
Тест: [Тестовый сервер - poster-test-peredelano.orby-tech.space](https://poster-test-peredelano.orby-tech.space)

Обсуждение в Дискорде: [Канал Тесты](https://discord.com/channels/1117875108787273838/1153251226998288414)<br>
[Создание тасков (задач)](https://github.com/orgs/openworld-community/projects/6/views/12)<br>
![изображение](https://github.com/openworld-community/ows-events/assets/33966405/bc321002-a19f-47e9-814c-c775cbde7f0d)<br>
Это новая наша доска Web Afisha Scrum.

[Старая Доска Афиши](https://github.com/orgs/openworld-community/projects/6)

Тестирование происходит на [Тестовом сервере](https://poster-test-peredelano.orby-tech.space).<br>
Браузеры для тестов: Safary, Chrome, Firefox.<br>
После этого код заливается на [Демо-сервер](https://poster-demo-peredelano.orby-tech.space/) и проверяется работоспособность всего сайта.<br>
После этого код заливается на Прод ([Главный сервер](https://afisha.peredelano.com)).