<a href="https://github.com/dimabakhtin1/SensorHub_P2">
  <picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/dimabakhtin1/dimabakhtin1/main/sensorhub-mobile.png">
    <img width="100%" src="https://raw.githubusercontent.com/dimabakhtin1/dimabakhtin1/main/sensorhub-header.png" alt="Дмитрий Бахтин · Инженер-разработчик электроники. Плата SensorHub P2 в KiCad">
  </picture>
</a>

[dima.bakhtin1@gmail.com](mailto:dima.bakhtin1@gmail.com) · [Карточка в PDF](https://github.com/dimabakhtin1/dimabakhtin1/blob/main/Dmitry-Bakhtin.pdf) · [PNG](https://github.com/dimabakhtin1/dimabakhtin1/blob/main/Dmitry-Bakhtin.png)

Разрабатываю электронику для измерительных приборов. Рассчитываю усилители и фильтры, подбираю компоненты, проектирую печатные платы и готовлю документацию для сборки и наладки.

**Инструменты** · KiCad, Altium Designer, КОМПАС-3D, SolidWorks

### [SensorHub P2](https://github.com/dimabakhtin1/SensorHub_P2) · Плата сопряжения датчиков

На двухслойной плате **42 × 110 мм** объединил каналы измерения давления и температуры (Pt1000) с четырьмя сигнальными цепями S2. Плата передаёт данные во внешнюю измерительную систему по трём аналоговым выходам.

Чтобы сделать входные цепи короче, разместил усилители INA333 рядом с разъёмом датчиков. Для наладки предусмотрел [24 контрольные точки](https://github.com/dimabakhtin1/SensorHub_P2/blob/main/%D0%9A%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5_%D1%82%D0%BE%D1%87%D0%BA%D0%B8.pdf). В точке TP16 можно проверить сигнал давления после фильтра, а в TP18 — сигнал температуры.

[Принципиальная схема](https://github.com/dimabakhtin1/SensorHub_P2/blob/main/%D0%AD3_SensorHub_P2.pdf) · [Плата в KiCad](https://github.com/dimabakhtin1/SensorHub_P2/blob/main/SensorHub_Layout.kicad_pcb) · [Монтаж](https://github.com/dimabakhtin1/SensorHub_P2/blob/main/%D0%9C%D0%BE%D0%BD%D1%82%D0%B0%D0%B6_P2.png) · [Перечень элементов](https://github.com/dimabakhtin1/SensorHub_P2/blob/main/%D0%9F%D0%AD3_SensorHub_P2.csv) · [Описание](https://github.com/dimabakhtin1/SensorHub_P2/blob/main/docs/TECHNICAL_DESCRIPTION.md)
