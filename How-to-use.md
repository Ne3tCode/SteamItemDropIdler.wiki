EN

1. Download and extract the release to some folder from here if you have not already: https://github.com/Ne3tCode/SteamItemDropIdler/releases
2. Make sure Steam is not running. SteamItemDropIdler may not work properly without this step
3. If you have Steam installed, rename your Steam folder to something else. For example, if your Steam installation is in "C:\Program Files (x86)\Steam", rename it to "C:\Program Files (x86)\Steam123". SteamItemDropIdler may not work properly without this step
4. If you don't have Mobile Authenticator enabled on your account - skip this step. If you don't have Steam Desktop Authenticator - skip this step also. If you have password on your SDA - disable it for now (click Setup Encryption - enter your password and press Enter 2 times) (you could re-enable it after). Find the file in your SDA folder, in maFiles subdirectory, named {UserID}.maFile (where userID is your Steam Account User ID, which begins with 7656...). Open it and copy shared_secret parameter from it without brackets (i.e. AvKmZ7l0KtkWsS11EnkLfR3jhE8=). Create a file in your SIDI root folder named username.secret (if you want an example - just look into test.secret file from released version), where username is your username which you use to login to Steam. Put previously extracted string there and save the file.
5. Run SteamItemDropIdler
6. Enter your Steam information, the AppID of the game and the Drop List Definition that you want to idle for. You can find those here: https://github.com/Ne3tCode/SteamItemDropIdler/wiki/Drop-List-Definitions . If you have Mobile Authenticator enabled and you've skipped the 4th step - enter it in the respective field. If you have Family Access PIN-code on your account - enter it in the respective field.
7. Wait for it to say "Item drop idling is now in progress"
8. Keep SteamItemDropIdler open and wait till you get items! To stop, press Ctrl+C and then Enter (or just close the window)

Note: Do not worry if you get "BeginAuthSession callback failed (5)" when idling TF2, everything is working correctly.

RU

1. Скачайте и распакуйте программу в любую папку (если вы ещё этого не сделали) отсюда: https://github.com/Ne3tCode/SteamItemDropIdler/releases
2. Убедитесь, что Steam не запущен. SteamItemDropIdler может работать неправильно или вовсе не работать, если пропустить этот шаг
3. Если у вас установлен Steam, переименуйте папку, в которой он установлен. Например, если Steam у вас установлен в "C:\Program Files (x86)\Steam", переименуйте её в "C:\Program Files (x86)\Steam123". SteamItemDropIdler может работать неправильно или вовсе не работать, если пропустить этот шаг
4. Если Мобильный Аутентификатор на вашем аккаунте отключен - пропустите этот шаг. Если у вас нет Steam Desktop Authenticator или подобной программы - также пропустите этот шаг. Если ваш SDA зашифрован (encrypted) - отключите эту функцию на время (нажмите на Setup Encryption - введите пароль и нажмите Enter два раза) (можете включить шифрование обратно после этой настройки). Найдите файл в вашей папке SDA, внутри подпапки maFiles , который называется {UserID}.maFile (здесь userID - это номер вашего Steam аккаунта, который начинается с 7656...). Откройте его и скопируйте оттуда параметр shared_secret без скобок (например, AvKmZ7l0KtkWsS11EnkLfR3jhE8=). Создайте файл в корне вашей папки SIDI и назовите его username.secret (в качестве примера можете посмотреть на файл test.secret из релиза), в данном случае username - это ваш логин, который вы используете для авторизации в Steam. Вставьте скопированную строку в этот файл и сохраните его.
5. Запустите SteamItemDropIdler
6. Введите ваши данные Steam, AppID игры которую хотите "идлить" и её Drop List Definition. Эти значения можно найти здесь: https://github.com/Ne3tCode/SteamItemDropIdler/wiki/Drop-List-Definitions . Если Мобильный Аутентификатор подключен к вашему аккаунту и вы пропустили 4 шаг - введите его в соответствующее поле. Если для игры требуется ввод Family Access PIN - введите его в соответствующее поле.
7. Дождитесь надписи "Item drop idling is now in progress"
8. Не закрывайте окно SteamItemDropIdler и просто ждите выпадения предметов! Для выхода нажмите Ctrl+C, а затем Enter (или просто закройте окно)

Заметка: Не беспокойтесь о множестве сообщений "BeginAuthSession callback failed (5)" при "идлинге" TF2, всё работает так, как и должно.