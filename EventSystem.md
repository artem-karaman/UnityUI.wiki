# Event system

![event system screenshot](https://github.com/namarakM/UnityUI/blob/master/documentation/event_system.png)

ссылка на обучение от юнити: [Working with the Event System](https://learn.unity.com/tutorial/working-with-the-event-system#5fb9715fedbc2a36e7114985)

документация от юнити: [EventSystem_UnityManual](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/EventSystem.html)

Event System - это способ отправки событий к обьектам в приложении основана на пользовательском вводе, будь то клавиатура, мышь, тач, или кастомный ввод.

Главная роль Event System:
* Управление какой GameObject определить как выделенный
* Управление какой модуль ввода используется
* Упраление отправкой лучей
* Обновление всех модулей ввода

# Input Modules

Модули ввода - место где главная логика, о том как система событий должна себя вести. Используется для:

* Управлением ввода
* Управление состоянием событий
* Отправкой сообщений к объектам сцены

Только один модуль ввода может быть активен с EventSystem одновременно, и он должен висеть на том же GameObject е что и Event System компонент.

# Raycasters

Бросание лучей используется для определения куда было нажато. 

3 виде Reycasters существуют по умолчанию:
* Graphic Raycaster - используется для UI элементов
* Physics 2D Raycaster - используется для элементов 2D физики
* Physics Raycaster - используется для элементов 3D физики

Если у вас 2d/3d лучи (Raycasters), то легче не использовать модуль ввода. Проще прикрепить к объекту скрипт и реализовать один из интерфейсов событий.
(Пр.  IPointerEnterHandler, IPoinerClickHandler)

