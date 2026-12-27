# matveyzhuikov-rgb.github.io
Политика конфиденциальности
# Политика конфиденциальности приложения Budget Easy

**Дата вступления в силу:** 27 декабря 2026 г.
**Приложение:** Budget Easy (пакет `com.budgeteasy.app`)
**Контакт по вопросам конфиденциальности:** zxborner@mail.ru

## 1. Кратко

Budget Easy — локальный учёт личных финансов. Приложение не требует регистрации и аккаунта, не содержит рекламы и аналитики и **не передаёт ваши финансовые данные, историю операций или содержимое уведомлений третьим лицам**. Все операции, категории, цели и настройки хранятся только на вашем устройстве.

## 2. Какие данные обрабатываются на устройстве

- **Финансовые записи:** суммы, даты, категории, комментарии, цели накоплений, лимиты бюджета — хранятся в локальной базе данных на устройстве.
- **Настройки приложения:** тема, лимиты, параметры импорта уведомлений — хранятся локально.
- **Импортированные файлы:** CSV-выписки, которые вы выбираете через системный файловый диалог, читаются на устройстве и не загружаются в сеть.
- **Уведомления банков (при включённой функции «Автоимпорт операций»):** см. раздел 3.

## 3. Доступ к уведомлениям

Функция автоматического импорта операций работает только после вашего явного согласия и включения доступа к уведомлениям в системных настройках Android. Приложение:

- читает уведомления **только от приложений поддерживаемых банков** (Т-Банк, Сбер, Альфа-Банк, ВТБ, Ozon Банк, WB Банк, Яндекс Пэй);
- использует заголовок и текст уведомления исключительно для распознавания суммы, типа операции и категории;
- **не сохраняет** содержимое уведомлений целиком, одноразовые коды (OTP), рекламные и прочие сообщения;
- сохраняет в локальной базе только сформированную финансовую операцию (сумма, тип, категория, дата, банк);
- **не передаёт** содержимое уведомлений и финансовые данные за пределы устройства.

Функцию можно в любой момент отключить в настройках приложения или отозвать доступ к уведомлениям в системных настройках Android.

## 4. Разрешения

- **Доступ к уведомлениям (Notification Listener):** используется только для автоимпорта операций из уведомлений банков.
- **Уведомления (POST_NOTIFICATIONS):** используются для показа собственного уведомления о новых распознанных операциях.
- **Доступ к файлам:** используется только для импорта CSV-выписок и экспорта данных по вашему запросу через системный файловый диалог.

## 5. Передача данных и сторонние сервисы

- Приложение не продаёт, не передаёт и не раскрывает ваши данные третьим лицам.
- В приложении нет рекламы, трекеров и аналитических SDK.
- **Проверка обновлений:** приложение обращается к сервису обновлений Expo (`u.expo.dev`) для загрузки обновлений JavaScript-кода и ресурсов. При этом передаются технические данные запроса (идентификатор проекта, версия приложения и среды выполнения, платформа, IP-адрес). Эти данные не содержат ваших финансовых записей и содержимого уведомлений. Обработка данных сервисом Expo регулируется политикой конфиденциальности Expo.
- Экспорт CSV выполняется только по вашему действию через системное меню «Поделиться»; получатель файла выбирается вами.

## 6. Хранение, удаление и безопасность

- Данные хранятся на устройстве в защищённой области приложения.
- Удалить все операции можно в настройках приложения; удаление приложения удаляет все его данные с устройства.
- Рекомендуем настроить блокировку экрана устройства. Ответственность за сохранность устройства и резервных копий лежит на пользователе.

## 7. Дети

Приложение не предназначено для детей младше 13 лет (16 лет — для пользователей из ЕС) и не собирает намеренно данные детей.

## 8. Изменения политики

Актуальная редакция политики публикуется по этому же адресу. При существенных изменениях мы обновим дату вступления в силу.

## 9. Контакты

Вопросы: zxborner@mail.ru

---

# Privacy Policy — Budget Easy

**Effective date:** December 27, 2026
**App:** Budget Easy (`com.budgeteasy.app`)
**Contact:** zxborner@mail.ru

## 1. Summary

Budget Easy is a local-first personal finance tracker. It requires no account, contains no ads or analytics, and **does not transmit your financial data, transactions, or notification content to third parties**. All transactions, categories, goals, and settings are stored only on your device.

## 2. Data processed on your device

- **Financial records** (amounts, dates, categories, notes, savings goals, budget limits) are stored in a local database on your device.
- **App settings** (theme, limits, notification import options) are stored locally.
- **Imported files**: CSV statements selected via the system file picker are processed on-device and never uploaded.
- **Bank notifications** (when "Auto-import transactions" is enabled): see Section 3.

## 3. Notification access

Auto-import works only after you explicitly enable notification access in Android system settings. The app:

- reads notifications **only from supported banking apps** (T-Bank, Sber, Alfa-Bank, VTB, Ozon Bank, WB Bank, Yandex Pay);
- uses the notification title and text solely to recognize the amount, transaction type, and category;
- **does not store** full notification content, one-time passcodes (OTP), promotional, or other messages;
- stores only the resulting transaction locally (amount, type, category, date, bank);
- **never transmits** notification content or financial data off your device.

You can disable the feature in the app settings or revoke notification access in Android system settings at any time.

## 4. Permissions

- **Notification Listener access**: used only to auto-import bank transaction notifications.
- **Notifications (POST_NOTIFICATIONS)**: used to show our own notification about newly recognized transactions.
- **File access**: used only to import CSV statements and export data at your request via the system file dialog.

## 5. Data sharing and third-party services

- We do not sell, share, or disclose your data to third parties.
- The app contains no advertising, trackers, or analytics SDKs.
- **Update checks**: the app contacts Expo's update service (`u.expo.dev`) to download JavaScript and asset updates. Technical request data (project ID, app and runtime version, platform, IP address) is sent. This data does not include your financial records or notification content. Expo's processing is governed by Expo's privacy policy.
- CSV export happens only when you trigger it via the system share sheet; you choose the recipient.

## 6. Storage, deletion, and security

- Data is stored in the app's private storage on your device.
- You can erase all transactions in the app settings; uninstalling the app removes all its data from the device.
- We recommend enabling device screen lock. Securing the device and backups is the user's responsibility.

## 7. Children

The app is not intended for children under 13 (or 16 in the EEA) and does not knowingly collect children's data.

## 8. Policy changes

The current version is always available at this address. For material changes, we will update the effective date.

## 9. Contact

Questions: zxborner@mail.ru
