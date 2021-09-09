# Sprites

[Unity manual about sprites](https://docs.unity3d.com/Manual/Sprites.html)

## Sprite renderer

[Unity learn - intro to sprite renderer](https://learn.unity.com/tutorial/introduction-to-the-sprite-renderer?language=en#)

Компонент Sprite Renderer:

свойства

- _**Sprite**_ - сюда помещается спрайт, который будет отрисовываться.
- _**Color**_ - сюда устанавливается цвет, который подсветит или полностью закрасит спрайт.
- _**Flip**_ - отразит спрайт по нужной оси. Эти настройки не затрагивают настройки Transform этого GameObject а
- _**Material**_ - устанавливается материал используемый для отрисовки спрайта
- _**Draw Mode**_
    - _Simple_ - масштаб картинки меняется с ее растягиванием. По умолчанию стоит оно.
    - _Sliced_ - выбирать этот режим можно когда спрайт используется как 9-sliced
    - _Tiled_ - по умолчанию этот режим позволяет не растягивать спрайт при изменениях размеров, а повторять показывать один и тот же квадрат из центрального квадрата 9-sliced cпрайта
        - _Contious_ - по умолчанию, равномерно распределяет цетральную часть 9 - sliced спрайта
        - _Adaptive_ - похож на simple режим. Растягивается когда размеры картинки меняются.
        - _Stretch value_ - тяните ползунок слайдера. шкала от 0 до 1. 1 равно двойному масштабу спрайта
- _**Sorting layer**_ - слой, определяющий приоритет отрисовки. можно выбрать из выпадающего списка имеющийся или задать свой слой.
- _**Order in layer**_ - устанавливает приоритет отрисовки в определенном слое. 0 будет отрисовываться первым. Спрайты с выше номером будут перекрыты.
- _**Mask Interaction**_ - устанавливается как вести себя спрайту при взаимодействии с компонентом Sprite Mask.
    - _None_ - свойство по умолчанию. Спрайт никак не реагирует при взаимодействии с компонентом Sprite Mask.
    - _Visible inside Mask_ - видно все что внутри компонента Sprite Mask.
    - _Visible Outside Mask_ - видно все что снажу компонента Sprite Mask.
- _**Sprite Sort Point**_ - выбери между центром спрайта или его точкой вращения (Pivot point) когда подсчитывается дистанция между спрайтом и камерой.

для более подробного описания </br>
[Unity Manual - Sprite Renderer](https://docs.unity3d.com/2021.2/Documentation/Manual/class-SpriteRenderer.html)

## Sprite Creator

Тулза в Unity позволяющая создавать плейсхолдеры, которые затем можно заменить на настоящие картинки.

для более подробного описания 

[Unity Manual - Sprite Creator](https://docs.unity3d.com/2021.2/Documentation/Manual/SpriteCreator.html)

## Sprite Editor

Этот инструмент используется для разделения спрайта в котором собран набор картинок, к примеру для анимации

[[https://github.com/artem-karaman/UnityUI/blob/master/documentation/sprite_editor.png|alt=sprite_editor]]

самый простой способо использовать Sprite Editor - это выделить нужный спрайт в ручную, и при выделении этой области будет появлять меню в котором можно задать параметры выделения.

[[https://github.com/artem-karaman/UnityUI/blob/master/documentation/sprite_editor_single_sprite_setings.png|alt=sprite_editor_sprite_setting]]

Задание рамки доступно только для ui компонентов в 2d.

Так же есть возможность автоматически поделить на картинки инструментом Automatic Slicing, Grid by cell size, Grid by cell count.
Примеры как это выглядит смотри 

## Polygon Resizing
В Sprite Editor есть возможность задавать различные многоугольники и по ним будет обрезан спрайт.
пример - в разделе Sprite на [странице примеров](https://artem-karaman.github.io/UnityUI/)

## 9 slicing sprite
Это 2d техника которая позволяет переиспользовать картинку на различные размеры без подготовки картинок под каждый размер. просто картинка делиться на 9 частей и когда растягивается картинка то различные части растягиваются (повторяются) для сохранения пропорций спрайта. Это полезно когда создаются к примеру стены или пол 2d окружения.

[9-slicing sprite - unity manual](https://docs.unity3d.com/2021.2/Documentation/Manual/9SliceSprites.html)

## Sprite atlas
Это ассет который может содеражать несколько текстур в одной комбинированной текстуре. Unity прогружает этот спрайт за один вызов, а не один вызов отрисовки на одну картинку, и при большом количестве картинок идет выигрыш по производительности. 

[Sprite Atlas - unity manual](https://docs.unity3d.com/2021.2/Documentation/Manual/class-SpriteAtlas.html)

более подробно <br/>
[Unity Manual - Sprite Editor](https://docs.unity3d.com/2021.2/Documentation/Manual/SpriteEditor.html)

# Textures

Текстура - это стандартное растровое изображение, которое накладывается поверх сетки поверхности. 

## Tекстуры на 3d объектах

Текстуры к 3d объектам применяются с помощью материалов. Материалы используют специальные программы называемые Шейдерами для отрисовки текстуры на сетке поверхности.

YouTube video about textures 
- https://www.youtube.com/watch?v=-6iquaC0Hf4

[Unity manual about textures](https://docs.unity3d.com/Manual/Textures.html)