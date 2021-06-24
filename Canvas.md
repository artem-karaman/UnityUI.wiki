## Canvas

# Что такое, зачем нужен?

ссылка на оф документацию: 
* https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/class-Canvas.html
* https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/UICanvas.html

как понял из документации:

Canvas - дочерний объект на котором размещаются UI компоненты и отрисовываются. Нужен для отрисовки UI компонентов.

# Render mode

режим отрисовки - как будет отрисовывается, либо это экран, либо объект в 3д мире.

Имеет опции:

* Screen Space - Overlay

* Screen Space - Camera

* World Space

## **Screen Space - Overlay** 
этот режим отрисовывает поверх сцены. Если экран изменяет размеры, то Canvas автоматически изменяет размеры соответственно экрану.
</br>

## **Screen Space - Camera** 
то же самое что и Screen Space - Overlay, но объект Canvas распологается на заданном расстоянии от объекта Camera. Элементы UI отрисовываются объектом Camera, что значит что настройки Camera могут влиять на отрисовку UI. И так же если размеры экрана меняются, то Canvas подстраивается автоматически.
</br>

## **World Space** 
в этом режиме Canvas будет вести себя как любой объект в 3d сцене. Размер может быть задан произвольно в компоненте Rect Transform. Отрисовка UI элементов будет впереди или позади других объектов в сцене. Удобно для компонентов которые должны быть частью 3d мира.
</br>

# Pixel Perfect - свойство настроек Canvas

## **Pixel Perfect**</br>
https://docs.unity3d.com/ScriptReference/Canvas-pixelPerfect.html</br></br>
работает только в режимах Screen Space - Overlay и Screen Space - Camera. Принудительное выравнивание элементов холста по пикселям. Включение этого флага может позволить предотвратить размытость и UI будет выглядеть больее четким. Однако если с объектом происходит много всяких вращений и перемещений лучше этот флаг не включать.
</br>

# Order in Layer - как работает свойство
</br>



# Sorting Layer - как работает свойство
//TODO

# Camera - как работает свойство
//TODO

# Additional shader channels
https://docs.unity3d.com/ScriptReference/Canvas-additionalShaderChannels.html
</br>
Свойсто объекта Canvas которое можно задать для создания общего меша канваса.

Канвас всегда добавляет позицию, цвет и uv0 каналы шейдеров когда создает картинку для режима Screen Space Overlay и всегда добавляет Normal и Tangent каналы шейдеров для ScreenSpace.Camera и World space
</br>

# Canvas Scaler - какие есть режимы, как настраиваются

## Режимы растягивания (UI Scale mode)
* Constant Pixel Size - делает элементы тот же размер что и размер экрана
    * Scale Factor - масштабирует все Ui элементы в канвасе на указанный тут размер.
    * Reference Pixels Per Unit - если спрайт имеет свойство Pixel Per Unit тогда один пиксель спрайта будет покрывать один юнит в Ui.

* Scale with screen size - делает элемент экрана больше если размер увеличивается и наоборот.
    * Reference resolution - разрешение экрана для которого создается Ui. Если разрешение экрана выше, UI будет увеличиваться, если меньше то уменьшаться.
    * Screen match mode - режим используемый для масштабирования площади Canvas если соотношение сторон данного разрешения не соответствует тому что указано в Reference resolution.
        * 

* Constant Physical size - делает элементы того же размера в зависимости от размера экрана и разрешения.


# GraphicRaycaster - что такое, как работает, какие есть настройки
//TODO

# В каком порядке и как отрисовываются элементы (подготавливаются меши для системы рендеринга CanvasRebuild)
//TODO

# CanvasUpdateRegistry - что такое, как работает
//TODO