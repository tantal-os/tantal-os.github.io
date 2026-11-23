---
layout: home
markdownStyles: false

landing:
  hero:
    title: [Твой Android., С твоим ИИ.]
    text: >-
      Tantal — прошивка Android для Pixel в разработке. Мы создаём набор
      приложений Material You, настраиваемый лаунчер и инструменты машинного
      обучения, которые работают прямо на телефоне.
    follow: Следить за разработкой
    apps: Посмотреть приложения
    base: На базе GrapheneOS.
    baseText: Отличия по безопасности
    baseLink: /ru/docs/vs-grapheneos
    logo: Логотип Tantal
  apps:
    base: /ru/apps/
    title: Приложения Tantal
    text: >-
      Мы проектируем и разрабатываем приложения в едином стиле Material You.
      Их цвета подстраиваются под обои.
    list:
      - { page: phone, icon: call, name: Телефон }
      - { page: messages, icon: sms, name: Сообщения }
      - { page: gallery, icon: photo_library, name: Галерея }
      - { page: calendar, icon: calendar_month, name: Календарь }
      - { page: clock, icon: alarm, name: Часы }
      - { page: calculator, icon: calculate, name: Калькулятор }
      - { page: music, icon: music_note, name: Музыка }
      - { page: weather, icon: partly_cloudy_day, name: Погода }
      - { page: recorder, icon: mic, name: Диктофон }
      - { page: keyboard, icon: keyboard, name: Клавиатура }
      - { page: notepad, icon: description, name: Блокнот }
      - { page: launcher, icon: home, name: Лаунчер }
  ai:
    title: Твой ИИ, твои правила
    text: >-
      Системный сервис на Rust запускает модели прямо на чипе Tensor в
      телефоне: распознавание речи, перевод, озвучку текста и небольшие
      языковые модели. Приложения получают к нему доступ только с вашего
      разрешения, а модели приходят через наш магазин и проверяются перед
      запуском.
    points:
      - icon: shield
        title: Приватно по умолчанию
        text: У ядра нет доступа в сеть. Голос, тексты и запросы остаются на устройстве.
      - icon: cloud_off
        title: Работает офлайн
        text: Голосовой ввод, расшифровка записей и субтитры работают без связи, даже в режиме полёта.
      - icon: memory
        title: Написано на Rust
        text: Безопасная работа с памятью там, где ядро разбирает чужие данные — звук, текст и файлы моделей.
    diagram:
      label: Ваши данные и ИИ-ядро обмениваются данными внутри телефона; связи с облаком нет.
      data: Ваши данные
      dataNote: голос, заметки, записи
      core: ИИ-ядро
      coreNote: на телефоне
      cloud: Облако
      cloudNote: нет связи
    details: Подробнее о компонентах
    detailsLink: /ru/docs/on-device-ml
  join:
    title: Tantal в активной разработке
    text: >-
      Прошивка пока недоступна для установки. Следите за кодом, предлагайте
      идеи и сообщайте об ошибках на GitHub.
    contact: Связаться
    contactLink: /ru/contacts
---

<Home />
