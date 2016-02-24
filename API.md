# Функции API

Что такое API
инфраструктура

### Функция CyberFight.API.storageSet(name, obj)
Функция предназначена для помещения объекта на сервер в хранилище объектов.<br>
` storageSet: function(name, obj) `
* name - имя объекта;
* obj - это объект помещаемый на сервер.<br>
Пример:<br>
`function Active() {`<br>
    `var context = this;`<br>
    `CyberFight.API.intervalSet('Active', function () {`<br>
        `context.update();`<br>
    `});`<br>
`}`<br>
`CyberFight.API.storageSet('DD', new Active());`<br>

### Функция CyberFight.API.storageGet(name)
Функция предназначена для получения объекта, помещенного в хранилище объектов.<br>
` storageGet: function (name) `<br>
* name - имя объекта извлекаемого с хранилища<br>
<br>

### Функция CyberFight.API.intervalSet(name, callback,time=1000)

Позволяет создать таймер и назначить метод обработчик к нему.<br>
`intervalSet: function (name, callback,time=1000) `
* name - имя таймера;
* callback - это метод, который будет выполнять по таймеру.
* time - интервал таймер в миллисекундах    
Пример:<br>
`function Active() {`<br>
    `var context = this;`<br>
    `CyberFight.API.intervalSet('Active', function () {`<br>
        `context.update();`<br>
    `});`<br>

### Функция CyberFight.API.intervalClear(name)
Очищает ранее установленный таймер.<br>
          `  intervalClear: function(name)`
  * name - имя таймера;     <br>  

### Функция CyberFight.API.move(from, to, count)

Метод для атаки байтами и их перемещения в свободные клетки<br>
Если байты используются для атаки кластера противника, то из его множества байт в данном кластере будет вычтена соответствующее параметру count количество байт, если это величина уйдет в минус, то на месте появится кластер атакующего.
        `    move: function (from, to, count)`
* from - позиция информационного объекта применяемого, из которой будут изъяты байты.
* to - кластер куда они будут помещены. 
* count - количество байт для перемещения<br>
Пример<br>
`var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);`<br>  
`CyberFight.API.move(context.container[subindex].entityid, target, 13);`

### Функция CyberFight.API.upgrade(from, type)
Позволяет изменить тип информационного объекта, на одного из потомков.<br>
         `   upgrade: function (from, type) `
* from - позиция информационного объекта применяемого, который будет преобразован объект потомок.
* type - Название информационного объекта - потомка. см Дерево объектов<br>
Пример<br>
`var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);`<br>  
`CyberFight.API.move(context.container[subindex].entityid, target, 13);`<br>  
`CyberFight.API.upgrade(target, "Factory");`

### Функция CyberFight.API.degrade(from, type)
 Позволяет изменить тип информационного объекта, на одного из предков.<br>
         `   degrade: function (from, type) `
* from - позиция информационного объекта применяемого, который будет преобразован объект предок.
* type - Название информационного объекта - предка. см Дерево объектов<br>

### Функция CyberFight.API.invoke(from, method, params)
Позволяет использовать активные методы информационных объектов.<br>
            invoke: function(from, method, params) 
* from - позиция информационного объекта применяемого, который будет использовать метод.
* type - Название информационного объекта - предка. см Дерево объектов
* params - параметры используемого метода. Зависят от информационного объекта<br>

### Функция CyberFight.API.snapshot()
Возвращает объект содержащий картину мира.<br>
           ` snapshot: function () `
Каждый элемент массива snapshot содержит следующие поля:
* entityType - возвращает число означающие тип кластера :<br>
<ol type="1">
<li>Claster</li>
<li>Factory </li>
<li>Detector </li>
<li>Generator</li>
<li>Defender</li>
<li>Disabler </li>
<li>Improver </li>
<ol>

* bytes - количество байт в кластере
* entityid - адрес памяти на поле: 1 = первая ячейка, а 256 последняя.
* clientid - содержит id клиента или врага(если он был разведан).


### Функция CyberFight.API.clientidGet()

Свойство возвращающее ID клиента.


### Функция CyberFight.API.loop(length, callback, finishCallback)
Метод реализующий цикл. Количество итераций не превышает 1000.<br>
            `loop: function (length, callback, finishCallback) `
* length - количество итераций.
* callback - метод исполняемый по каждой итерации
* finishCallback - метод исполняемый по завершении всех итераций<br>

# Дерево объектов
В игре существует дерево объектов<BR>
![дерево объектов](http://s018.radikal.ru/i526/1602/bf/ef4a32a3d6b8.png)
В каждой игровой ячейке может располагаться информационный объект.<br>
Все объекты составляют дерево. Корневой узел дерева - [кластер](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%9A%D0%BB%D0%B0%D1%81%D1%82%D0%B5%D1%80). Его внутренний узел - [фабрика](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%A4%D0%B0%D0%B1%D1%80%D0%B8%D0%BA%D0%B0). Фабрика является родителем следующих объектов:<Br>
1. [Бластер](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%91%D0%BB%D0%B0%D1%81%D1%82%D0%B5%D1%80)<br>
2. [Усилитель](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%A3%D1%81%D0%B8%D0%BB%D0%B8%D1%82%D0%B5%D0%BB%D1%8C)<br>
3. [Сканер](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%A1%D0%BA%D0%B0%D0%BD%D0%B5%D1%80)<br>
4. [Защитник](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%97%D0%B0%D1%89%D0%B8%D1%82%D0%BD%D0%B8%D0%BA)<br>
5. [Выключатель](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%91%D0%BB%D0%BE%D0%BA%D0%B8%D1%80%D0%BE%D0%B2%D1%89%D0%B8%D0%BA)<br>
6. [Генератор](https://github.com/ElesarW3D/Mathmatic-model-CyberFight/wiki/%D0%93%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80)