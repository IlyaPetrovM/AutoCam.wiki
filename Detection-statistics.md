#faceDetPer
```
--faceDetPer=[15]
```

#aimUpdatePer

```
--aimUpdatePer=[15]
```
Период обновления цели (каждые N кадров), к которой будет следовать виртуальная камера.
В течение N кадров детектированные лица будут собираться в отдельный массив. Каждые N кадров все детектированные области усредняются (находится медиана) и итоговый прямоугольник отображает точное расположение лица.

![](https://lh4.googleusercontent.com/q72K0T6KPGPjlF5NwcbH5EhjwAmQNHboH4XCmM1GywQTnnOo4AkBn7KNmI-VdFMHjDAMFM8jMzLsKr0=w1920-h950)