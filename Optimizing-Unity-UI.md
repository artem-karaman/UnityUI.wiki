полезная информация из курса  -> [Unity - Optimizing Unity UI](https://learn.unity.com/tutorial/optimizing-unity-ui?language=en)

ссылка на репозитории unity на bitbucket => https://bitbucket.org/Unity-Technologies/workspace/projects/PROJ

## Unity profiler

Если открыть вкладку - CPU Usage -> выбрать Live и отсортировать по Canvas. то надо смотреть на два параметра:

Canvas.BuildBatch - просчеты нативного кода для отрисовки канваса

Canvas.SendWillRenderCanvases - содержит вызов скрипта c# который подписан на компоненты канваса с событием willRenderCanvases. 

CanvasUpdateRegistry класс получает эти события и использует их для запуска процесса пересборки ui. Он ожидает что любой ui компонент помеченный как dirty будет по новому отрендерен.

Для более легкого понимания графика на вкладке CPU Usage выделить только Rendering, Scripts, UI
Canvas.SendWillRenderCanvases рисуется в категории UI
Canvas.BuildBatch рисуется в категории 'Others' и 'Rendering'

Если перейти на вкладку UI Details  - то откроется в нижней панели Batch viewer. Batch viewer представляет интересные детали о каждом канвасе или батче, и есть отдельная колонка [важная для понимания как оптимизировать ui] в которой указывается причина почему не могут батчи объединиться.

Уменьшение количества батчей - это одно из самых эффективных путей оптимизации UI перформанса, поэтому важно понимать почему батчи не могут объединиться.

Одна из причин - разные текстуры. Это можно решить использованием sprite atlas.

