Проект-демонстратор использования облачного сервиса YandexGPT для генерации данных в базу 
данных интегрированной логистической поддержки (ИЛП) на платформе AYATSK, разработанную АО
НИЦ "Прикладная логистика" (https://cals.ru/). 
Разработано с использование jquery mobile (https://jquerymobile.com/)

Для того, чтобы использовать генерацию контента, требуется регистрация в Yandex cloud с получением соответствующего ключа API к YandexGPT. 
Туториал, как это сделать, можно посмотреть тут https://www.youtube.com/watch?v=CXJfJpevhFU
Так как YandexCloud не поддерживает CORS для использования API напрямую из Web-браузера, для старта приложения можно использовать start_app.bat (или вручную запустить браузер с отключенными настройками безопасности (для chrome можно использовать следующую: chrome --user-data-dir=%TMP%\temporary-chrome-profile-dir --disable-web-security --disable-site-isolation-trials).

Для соединения с БД на платформе AYATSK убедитесь, что сервер приложений запущен и доступен по указанному порту:

![соединение с БД](https://github.com/dborozdin/ayatskGPT/blob/main/connect_db.png)

Затем нужно выбрать "финальное" изделие из имеющихся в БД, для которого будут генерироваться функции

![выбор изделия](https://github.com/dborozdin/ayatskGPT/blob/main/select_final_item.png)

На следующем шаге выбирается система изделия:

![выбор системы](https://github.com/dborozdin/ayatskGPT/blob/main/select_system.png)

В следующем окне нужно ввести ключ API к YandexGPT и имя папки. Эти данные сохраняются в cookie

![ввод ключа API](https://github.com/dborozdin/ayatskGPT/blob/main/enter_yandex_cloud_credentials.png)

Затем нажимаем "Генерировать функции" и дожидаемся обновления перечня функций в окне:

![перечень сгенерированных функций](https://github.com/dborozdin/ayatskGPT/blob/main/results.png)
