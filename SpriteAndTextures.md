# Sprites

[Unity manual about sprites](https://docs.unity3d.com/Manual/Sprites.html)

## Sprite renderer

[Unity learn - intro to sprite renderer](https://learn.unity.com/tutorial/introduction-to-the-sprite-renderer?language=en#)

Компонент Sprite Renderer:

свойства

- Sprite - сюда помещается спрайт, который будет отрисовываться.
- Color - сюда устанавливается цвет, который подсветит или полностью закрасит спрайт.
- Flip - отразит спрайт по нужной оси. Эти настройки не затрагивают настройки Transform этого GameObject а
- Material - устанавливается материал используемый для отрисовки спрайта
- Draw Mode
    - Simple - масштаб картинки меняется с ее растягиванием. По умолчанию стоит оно.
    - Sliced - выбирать этот режим можно когда спрайт используется как 9-sliced
    - Tiled - по умолчанию этот режим позволяет не растягивать спрайт при изменениях размеров, а повторять показывать один и тот же квадрат из центрального квадрата 9-sliced cпрайта
        - Contious - по умолчанию, равномерно распределяет цетральную часть 9 - sliced спрайта
        - Adaptive - похож на simple режим. Растягивается когда размеры картинки меняются.
        - Stretch value - тяните ползунок слайдера. шкала от 0 до 1. 1 равно двойному масштабу спрайта
- Sorting layer - слой, определяющий приоритет отрисовки. можно выбрать из выпадающего списка имеющийся или задать свой слой.
- Order in layer - устанавливает приоритет отрисовки в определенном слое. 0 будет отрисовываться первым. Спрайты с выше номером будут перекрыты.
- Mask Interaction - устанавливается как вести себя спрайту при взаимодействии с компонентом Sprite Mask.
    - None - свойство по умолчанию. Спрайт никак не реагирует при взаимодействии с компонентом Sprite Mask.
    - Visible inside Mask - видно все что внутри компонента Sprite Mask.
    - Visible Outside Mask - видно все что снажу компонента Sprite Mask.
- Sprite Sort Point - выбери между центром спрайта или его точкой вращения (Pivot point) когда подсчитывается дистанция между спрайтом и камерой.

для более подробного описания </br>
[Unity Manual - Sprite Renderer](https://docs.unity3d.com/2021.2/Documentation/Manual/class-SpriteRenderer.html)

# Textures

[Unity manual about textures](https://docs.unity3d.com/Manual/Textures.html)