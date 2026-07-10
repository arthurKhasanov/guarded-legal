# App Store и privacy checklist для Guarded

## Перед отправкой сборки

- [ ] Privacy Policy открывается по HTTPS без входа и пароля.
- [ ] Privacy Policy доступна внутри приложения.
- [ ] Terms of Use доступны на paywall и в настройках.
- [ ] На paywall есть Restore Purchases.
- [ ] Видны название подписки, период, цена, trial и цена после trial.
- [ ] Тексты weekly / monthly / annual совпадают с App Store Connect.
- [ ] Удаление приложения не описывается как способ отмены подписки.
- [ ] Screen Time permission purpose объяснён до системного запроса.
- [ ] Reviewer notes объясняют настройку Family Controls и дают полный сценарий проверки.

## App Store Connect → App Privacy

При стандартной интеграции Adapty проверь как минимум:

- [ ] **Purchases / Purchase History**
  - App Functionality
  - Analytics
  - Product Personalization, если используешь сегментацию или targeting

- [ ] **Identifiers / Device ID**
  - App Functionality
  - уточнить в зависимости от того, отключены ли IDFA и другие identifiers

- [ ] **User ID**
  - не отмечать только потому, что Adapty создаёт внутренний профиль;
  - отметить, если явно передаёшь `customerUserId`

- [ ] **Sensitive Info**
  - оценить отдельно, если onboarding-ответы о религии или других чувствительных темах уходят с устройства

- [ ] **Usage Data**
  - оценить по реальным onboarding и paywall events, которые отправляются в Adapty

## Минимизация данных

- [ ] Отключить IDFA, если рекламная атрибуция не нужна.
- [ ] Отключить IP collection, если гео-таргетинг не нужен.
- [ ] Не передавать имена, email и свободный текст.
- [ ] Не передавать Family Controls tokens и список выбранных приложений.
- [ ] Для чувствительных ответов — local-only либо explicit consent.

## После публикации GitHub Pages

- [ ] Открыть обе страницы в приватном окне браузера.
- [ ] Проверить мобильную версию.
- [ ] Вставить точные URL в Adapty.
- [ ] Вставить Privacy Policy URL в App Store Connect.
- [ ] Добавить ссылки в App Description.
- [ ] Сохранить снимок текущей версии документов перед крупными изменениями.
