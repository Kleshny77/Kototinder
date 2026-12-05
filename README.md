# Кототиндер Про

**Русский** · [English](README.en.md)

Flutter-приложение для просмотра котиков. Листайте карточки свайпами, ставьте лайки и открывайте справочник пород. Учебный проект по онбордингу, локальной авторизации и Clean Architecture.

## Описание

Приложение в стиле Tinder для просмотра котиков. Онбординг при первом запуске, регистрация и вход с сохранением в keychain, свайп котиков, список пород и детальная информация о породах.

## Реализованные функции

### Онбординг (первый запуск)

- Горизонтальный pager с несколькими шагами
- Шаги: свайп лайк/дизлайк, детали породы, список пород
- Анимация с котиком при смене шагов
- После завершения не показывается повторно

### Регистрация и вход

- Экран входа: email, пароль, валидация
- Экран регистрации: email, пароль, подтверждение пароля
- Пароль хранится в keychain (Flutter Secure Storage)
- Состояние авторизации сохраняется между перезапусками
- Переход на главный экран после успешного входа/регистрации

### Главный экран (Свайп котиков)

- Случайное изображение котика с названием породы
- Свайп влево/вправо или кнопки лайк/дизлайк
- Счетчик лайкнутых котиков
- Тап на изображение открывает детальную информацию
- Плавная анимация смены карточек
- Предзагрузка очереди из 5 котиков

### Экран детального описания породы

- Изображение котика (полноразмерное)
- Информация о породе: название, происхождение, продолжительность жизни
- Описание породы, темперамент в виде чипов
- Характеристики с прогресс-барами

### Экран «Список пород»

- Таб-бар с переключением между экранами
- Список всех пород с краткой информацией
- Тап на породу открывает детальную информацию
- Pull-to-refresh для обновления

## Технические требования

- **Clean Architecture:** Data / Domain / Presentation, бизнес-логика вне UI, централизованный DI (`AppContainer`)
- **API ключ:** передаётся через `--dart-define=CAT_API_KEY=...`, не захардкожен
- **Код:** без bang-операторов, исключения обрабатываются в UI
- **Тесты:** unit-тесты на auth (валидация, signUp/signIn, getCurrentUser), widget-тесты на экраны входа и регистрации
- **CI:** GitHub Actions (flutter analyze, flutter test)
- **Аналитика (Firebase):** события входа и регистрации (успех/ошибка)

## Установка и запуск

```bash
git clone https://github.com/Kleshny77/Kototinder.git
cd Kototinder
cp lib/firebase_options.example.dart lib/firebase_options.dart   # один раз после клона
flutter pub get
flutter run
```

**API-ключ для котиков (породы на экране свайпов):**

- Взять ключ: [thecatapi.com](https://thecatapi.com) → Sign up / логин → Dashboard → API Key (бесплатно).
- Локально: `cp .env.example .env`, вписать в `.env` строку `CAT_API_KEY=ваш_ключ`. Файл `.env` в `.gitignore`, в репозиторий не коммитить.
- Запуск: `./run_with_api_key.sh` или `flutter run --dart-define=CAT_API_KEY=ваш_ключ`.

### Сборка APK

```bash
flutter build apk --release
```

APK: `build/app/outputs/flutter-apk/app-release.apk`

## Зависимости

- `http` — запросы к The Cat API
- `cached_network_image` — кэширование изображений
- `flutter_secure_storage` — хранение пароля (keychain)
- `shared_preferences` — флаг онбординга и user id
- `provider` — (опционально) для состояния

## Структура проекта

```
lib/
├── core/
│   ├── config/
│   │   └── env.dart
│   └── di/
│       └── app_container.dart
├── data/
│   ├── datasources/
│   │   ├── auth_local_datasource.dart
│   │   ├── onboarding_local_datasource.dart
│   │   └── cat_remote_datasource.dart
│   └── repositories/
│       ├── auth_repository_impl.dart
│       ├── onboarding_repository_impl.dart
│       └── cat_repository_impl.dart
├── domain/
│   ├── entities/
│   │   └── auth_user.dart
│   └── repositories/
│       ├── auth_repository.dart
│       ├── onboarding_repository.dart
│       └── cat_repository.dart
├── presentation/
│   └── screens/
│       ├── onboarding_screen.dart
│       ├── login_screen.dart
│       └── signup_screen.dart
├── models/
│   ├── breed.dart
│   └── cat_image.dart
├── screens/
│   ├── swipe_screen.dart
│   ├── breed_detail_screen.dart
│   └── breeds_list_screen.dart
├── widgets/
│   └── ...
└── main.dart
```

## Скриншоты

### Онбординг (шаги 1–3)
| Шаг 1 | Шаг 2 | Шаг 3 |
|-------|-------|-------|
| ![Онбординг — Свайпай котиков](screenshots/onboard1.png) | ![Онбординг — Детали породы](screenshots/onboard2.png) | ![Онбординг — Список пород](screenshots/onboard3.png) |

### Вход и регистрация
| Вход | Регистрация |
|------|--------------|
| ![Экран входа](screenshots/auth.png) | ![Экран регистрации](screenshots/rega.png) |

### Основное приложение
| Главный экран (свайп) | Деталь породы | Список пород |
|------------------------|----------------|--------------|
| ![Главный экран](screenshots/main.png) | ![Детальная информация](screenshots/card.png) | ![Список пород](screenshots/list.png) |

## Ссылка на APK

[Скачать APK](https://drive.google.com/uc?export=download&id=removed-android-build)

**Локальная сборка:** `flutter build apk --release` → `build/app/outputs/flutter-apk/app-release.apk`

### Аналитика (Firebase)

Логируются события: вход/регистрация (успех и ошибка), логаут, лайки/дизлайки котиков, просмотр породы, завершение онбординга. Настройка: [docs/FIREBASE_SETUP.md](docs/FIREBASE_SETUP.md).

## Firebase для аналитики

Firebase используется для необязательной аналитики. Для своего развёртывания настройте клиентскую конфигурацию своего проекта и в Google Cloud ограничьте API-ключ только нужными сервисами Firebase для соответствующей платформы. Серверные ключи и файлы сервисных аккаунтов храните отдельно.
