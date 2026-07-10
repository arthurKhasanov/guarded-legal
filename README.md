# Guarded Legal — публикация через GitHub Pages

В папке лежит готовый статический сайт с юридическими документами для **Guarded: Christian Focus**.

## Файлы

- `index.html` — главная страница со ссылками;
- `privacy.html` — Privacy Policy;
- `terms.html` — Terms of Use;
- `privacy.md` и `terms.md` — редактируемые исходники;
- `styles.css` — оформление;
- `.nojekyll` — отключает лишнюю обработку Jekyll;
- `APP-STORE-CHECKLIST.md` — что проверить перед отправкой приложения.

## Как опубликовать

1. На GitHub нажми **New repository**.
2. Назови репозиторий, например `guarded-legal`.
3. Выбери **Public**.
4. Создай репозиторий без шаблона или README.
5. Нажми **Add file → Upload files**.
6. Загрузи содержимое этой папки в корень репозитория.
7. Нажми **Commit changes**.
8. Открой **Settings → Pages**.
9. В разделе **Build and deployment** выбери:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/ (root)**
10. Нажми **Save**.

Через несколько минут сайт появится по адресу:

`https://ТВОЙ-ЛОГИН.github.io/guarded-legal/`

Ссылки:

- Privacy Policy: `https://ТВОЙ-ЛОГИН.github.io/guarded-legal/privacy.html`
- Terms of Use: `https://ТВОЙ-ЛОГИН.github.io/guarded-legal/terms.html`

## Куда вставить ссылки

### App Store Connect

- поле **Privacy Policy URL** → ссылка на `privacy.html`;
- в App Description для подписочного приложения добавь:
  - `Terms of Use: https://.../terms.html`
  - `Privacy Policy: https://.../privacy.html`

### Adapty

На paywall должны быть видимые кнопки:

- Restore Purchases
- Terms of Use
- Privacy Policy

### В приложении

Добавь в Settings / Legal ссылки на оба документа.

## Важные допущения в текущем тексте

Документы составлены под такую архитектуру:

- разработчик: **Artur Khasanov**;
- контакт: **khasanovapps@gmail.com**;
- аккаунтов и авторизации нет;
- используется только Apple и Adapty;
- Screen Time selections и токены остаются на устройстве;
- onboarding-ответы хранятся локально и некоторые отправляются в Adapty;
- подписки: неделя, месяц, год;
- free trial может предлагаться для недельного плана;
- минимальный возраст: 13 лет;
- доступность: по всему миру.

## Обязательно проверить перед релизом

1. Определи, какие именно onboarding-ответы отправляются в Adapty.
2. Если отправляются ответы о конфессии, вере, порнографии, сексуальном поведении, здоровье или других чувствительных темах:
   - покажи отдельное понятное уведомление;
   - получи явное согласие до отправки;
   - разреши продолжить без передачи чувствительного ответа либо оставляй его только локально.
3. Не отправляй в Adapty имя, email или свободный текст без обновления Privacy Policy.
4. Убедись, что paywall показывает реальную длительность trial, цену после trial и период продления.
5. Если trial не относится к недельному плану, поправь раздел 6 в `terms.md` и `terms.html`.
6. Если добавишь Firebase, Crashlytics, Sentry, push-уведомления, AI API, собственный backend или другие SDK — обнови Privacy Policy до релиза.
7. После любых правок в `.md` вручную обнови соответствующий `.html` либо попроси ChatGPT пересобрать пакет.

## Рекомендованная настройка Adapty для приватности

Если Guarded не использует рекламную атрибуцию и IP-таргетинг, отключи IDFA и IP collection при активации Flutter SDK:

```dart
await Adapty().activate(
  configuration: AdaptyConfiguration(apiKey: 'YOUR_PUBLIC_SDK_KEY')
    ..withAppleIdfaCollectionDisabled(true)
    ..withIpAddressCollectionDisabled(true),
);
```

Также проверь настройку IP collection в Adapty Dashboard.

После этого нужно заново сверить App Store Connect → App Privacy и формулировки Privacy Policy с реальным поведением сборки.

## Важно

Это практический стартовый комплект, а не индивидуальная юридическая консультация. Для масштабного запуска, инвестиций, работы с несовершеннолетними или передачи чувствительных религиозных данных желательно провести проверку у юриста, знакомого с privacy law и правилами App Store.
