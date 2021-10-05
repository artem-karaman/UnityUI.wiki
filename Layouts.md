# Basic layout
* [Basic layout - Unity manual](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/UIBasicLayout.html) 
</br>
Тут рассказываются о том, как вообще работает RectTransform, RectTool, Pivot, Anchors

# Auto Layout

* [AutoLayout - Unity manual](https://docs.unity3d.com/Packages/com.unity.ugui@1.0/manual/UIAutoLayout.html)
</br>
Система Auto Layout основана на двух компонентах: 
* Лейаут элементы
* Лейаут контроллеры

Лейаут элемент имеет свойства, которые потом используются лейаут контроллером:
1. Minimum width
1. Minimum height
1. Preferred width
1. Preferred height
1. Flexible width
1. Flexible height

Базовый принцип как подсчитываются размеры в контроллере такой:
1. Первым берутся минимальные значения лейаута
1. Если достаточно еще свободного места, берутся предпочтительные размеры
1. Eсли есть еще свободное место, берутся flexible размеры

Примеры Layout контроллеров: Layout Groups, Content Size Fitter, Aspect Ration Fitter

 **Интерфейсы лейаутов**
* _**ILayoutElement**_ - если элемент должен работать с Aвто лейаутом
* _**ILayoutGroup**_ - если компонент должен управлять Rect Transform om вложенных в него компонентов (childrens)
* **_ILayoutSelfController_** - если компоненты должен управлять своим Rect Transorm ом


 _Для того чтоб тригернуть что лейаут нужно пересобрать можно вызвать код:_

``` c#
LayoutRebuilder.MarkLayoutForRebuild (transform as RectTransform);
```




