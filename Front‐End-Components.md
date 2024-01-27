Кнопки
```
<CommonButton - копонент
	:link="localePath(RoutePathEnum.HOME)"  
	button-kind="ordinary"                  - вид кнопки описан в /components/ui/Button.vue 14 строка
	icon-name="logout"                      - иконки в /assets/icon 
	:button-text="
		userStore.isAuthorized
		? $t('header.navigation.user')
		: $t('header.navigation.authorize')
		"
/>
```