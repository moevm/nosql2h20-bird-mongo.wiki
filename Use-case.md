## Старая версия
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/UseCase1.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/UseCase1.png
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/UseCase3.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/UseCase3.png

## Production версия
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/UseCase-updated.png)

## Сценарий использования
**Сценарий использования** – «Генерация графика подбора одежды по мероприятиям»

**Действующее лицо**: Пользователь

**Основной сценарий** – «Просмотр новостной ленты BirdWatching»:

1. Пользователь заходит на сайт нашего приложения.
2. Пользователь входит в систему под своим логином и паролем.
3. Пользователь попадает на страницу Feed.
4. Пользователь просматривает новостную ленту.

**Дополнительный сценарий** – «Добавление нового поста, редактирование поста и удаление старого поста».

**Действующее лицо** : Пользователь

1. Пользователь заходит на сайт нашего приложения.
2. Пользователь входит в систему под своим логином и паролем.
3. Пользователь попадает на страницу Feed.
4. Пользователь попадает на страничку «Profile», нажав кнопку «Profile».
5. Пользователь может удалить любой из существующих его постов, нажав на кнопку «delete».
6. Пользователь может добавить новой пост, нажав на кнопку «Create» или исправить уже существующий пост, нажав на кнопку "Edit" у выбранного поста.
    1. В случае, когда пользователь нажимает кнопку «Create», он попадает на страничку «Post».
        1. Пользователь может внести название нового поста, добавить описани и картинку методом drag-and-drop, либо выбрав ее в сплывающем окне после нажания на место картики. После нужно сохранить пост, нажав для этого кнопку «Submit».
    2. В случае, когда пользователь нажимает кнопку «Edit», он попадает на страничку «Edit-Delete Modal».
        1. Пользователь может изменить что-либо из предствленного: картинку, название, описание поста. 

**Дополнительный сценарий** – «Просмотр чужого профиля и комментирование поста»:

1. Пользователь заходит на сайт нашего приложения.
2. Пользователь входит в систему под своим логином и паролем.
3. Пользователь попадает на страницу Feed.
4. Просматривая ленту новостей пользователь интересуется постом другого пользователя.
5. Пользователь попадает на страничку другого пользователя, нажав на имя пользователя под постом.
6. Пользователь может прочитать уже имеющиеся комментарии и добавить новый, написав в специальном окне желаемый комментарий.
7. Для отправки комментария требуется нажать "Send" или enter.

**Дополнительный сценарий** – «Импорт-экспорт базы данных».

**Действующее лицо**: Админ

1. Админ заходит на сайт нашего приложения.
2. Админ входит в систему под своим логином и паролем.
3. Админ попадает на страницу Feed.
4. Админ переходит на страницу "Profile".
5. Админ нажимает на кнопку "Import/Export". Видит всплывающее меню.
6. Админ выбирает, что он хочет сделать: инпортировать или экспортировать соответственно.
7. В обоих случаях открывается всплывающее окно, для выбора места экспорта или инпорта.

### Страница авторизации
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Auth.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Auth.png

### Страница регистрации
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Register.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Register.png

### Личный профиль
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Profile.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Profile.png

### Чужой профиль
На который можно попасть, кликнув на никнейм.
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Profile-non_personal.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Profile-non_personal.png

### Создание нового поста
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Post.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Post.png

### Редактирование своего поста 
В любой момент времени
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Edit.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Edit.png

### Удаление своего поста
Модальное окно
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Edit-delete_modal.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Edit-delete_modal.png

### Общая лента
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Feed.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Feed.png

### Список личных достижений
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Achievements.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Achievements.png

### Комментирование поста
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Post_comments.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Post_comments.png

### Профиль админа
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Admin_Profile.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Admin_Profile.png

### Профиль админа. Импорт-Экспорт
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Admin_Profile-Import_Export.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Admin_Profile-Import_Export.png

### Профиль админа. Импорт-Экспорт режим загрузки
![](https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Admin_Profile-Import_Export_modal-windows_explorer.png)
https://github.com/moevm/nosql2h20-bird-mongo/blob/master/UseCase/Admin_Profile-Import_Export_modal-windows_explorer.png