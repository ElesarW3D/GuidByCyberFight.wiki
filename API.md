
# Функции CyberFight.API

## Стандартные методы : объявления переменных, методов и циклов

### define(name, obj)
Метод API, предназначенный для добавления поля в контекст.**Внимание**! На данный момент в игре нельзя создавать поля в контексте с одноименными методами API. Это приведет к их перезаписи.

* `name : string` - имя объекта;
* `obj : object` - объект добавляемый в контекст.
* тип функции : **синхронная**

```javascript 
CyberFight.API
    .define("ten",10);
    .method(function(){
     var getTen = this.ten
    }
```

### intervalSet(name, time)
Позволяет создать таймер и назначить метод обработчик к нему. У каждого пользователя одновременно не может быть более 5 интервалов. Все последующие методы в одной цепочке будут выполняться в рамках этого интервала.

* `name : string`  - имя таймера;
* `time : number`  - интервал таймер в миллисекундах.
* тип функции : **асинхронная**

Пример : 

```javascript
CyberFight.API
    .intervalSet("Tick",1000)
    .method(function(){
     //рабочий код
    });
```

### intervalClear(name)
Очищает ранее установленный таймер.

  * `name : string`  - имя таймера.     
  * тип функции : **синхронная**

```javascript
CyberFight.API.intervalClear("Tick");
```
### loop(length, callback)
Метод реализующий асинхронный цикл. Количество итераций не превышает 1024, таймер между итерациями 1 мс. Методы могут принимать параметры. Моделью запрещено помещать внутри loop еще один цикл loop.

* `length : number`- количество итераций;
* `callback : function` - принимает `index`, вызываемая каждую итерацию;
  * `index : number` - индекс итерации.
* тип функции : **асинхронная**

```javascript 
CyberFight.API.loop(256, function(index){});
```
### method(callback)
Метод API, предназначенный для добавления в цепочку вызовов.

* `callback : function` - пользовательская функция;
* тип функции : **синхронная**

```javascript 
CyberFight.API.method(function(){});
```

## Методы игрового взаимодействия

### degrade(from, type)
 Позволяет изменить тип информационного объекта на одного из предков.
        
* `from : number` - позиция информационного объекта игрока, который будет  преобразован в объект предок;
* `type : string` - название информационного объекта - предка. см [Дерево объектов](https : //github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree).
* тип функции : **синхронная**

```javascript
var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);
CyberFight.API.degrade(target, "Cluster");
```

### invoke(from, method, params)
Позволяет использовать активные методы информационных объектов.
         
* `from : number` - позиция информационного объекта игрока, из которой используется метод;
* `method : string` - строковое название метода. **Обязательно** с точкой - частью активного имени объекта;
* `params : array` - параметры используемого метода. Зависят от информационного объекта. Примеры см. в [дереве объектов](https : //github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)
* тип функции : **асинхронная**

### move(from, to, count)

Метод для перемещения байт. **Внимание**! Если переместить все байты из ячейки, то ячейка разрушится и станет нейтральной с 0 байт.

* `from : number` - позиция информационного объекта игрока, из которой будут изъяты байты;
* `to : number` - кластер, куда они будут помещены;
* `count : number`  - количество байт для перемещения.
* тип функции : **синхронная**

Пример : 

```javascript
CyberFight.API.move(100, 101, 11);
```

### upgrade(from, type)

Позволяет изменить тип информационного объекта на одного из потомков. Можно пройти из Cluster в Detector минуя фабрику, но тогда сумма полного улучшения будет как итоговая сумма.

* `from : number` - позиция информационного объекта игрока, который будет преобразован в объект потомок;
* `type : string` - название информационного объекта - потомка. см [Дерево объектов](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree).
* тип функции : **синхронная**

Пример : 

```javascript
var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);
CyberFight.API.upgrade(target, "Factory");
```

## Вспомогательные методы


### clientidGet(callback)

Свойство возвращающее ID клиента. В объекте, полученном при помощи snapshot() есть поле - **clientid**. Оно содержит идентификатор клиента или врага, если он был разведан. Если **clientid** равен  **clientidGet()**, то ячейка принадлежит игроку. У нейтральной клетки **clientid** === 0.
 * `callback : function(clientid)` - - метод использующий **clientid**.
  * `clientid : string` - значение **clientid**.
* тип функции : **синхронная**
```javascript
CyberFight.API.clientidGet(function(el){this.define("el",el)});
```

### snapshot(callback)
Возвращает объект, содержащий картину мира.
* `callback : function(snapshot)` - метод, использующий картину мира.
  * `snapshot : array` - массив значений картины мира.

Каждый элемент массива snapshot содержит следующие поля : 

* `entityType : number` - возвращает число означающие тип кластера : 

    **1** -  [Cluster](https : //github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
    **2** -  [Factory](https : //github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br> 
    **3** -  [Detector] (https : //github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
    **4** -  [Generator](https : //github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
    **5** -  [Defender](https : //github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
    **6** -  [Disabler](https : //github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
    **7** -  [Improver](https : //github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
    **8** -  [Shooter](https : //github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
* `bytes : number` - количество байт в кластере;
* `entityid : number` - адрес памяти на поле : 1 = первая ячейка, а 256 последняя;
* `clientid : number` - содержит id клиента или врага, если он был разведан.
* `handlers : array` - содержит информацию о методах.
    * `name : string` - имя метода. Массив handlers ассоциативный, поэтому по полю name к нему можно обращаться;
    * `type : number` - принимает значения 0 и 1. 0 - означает что способность пассивная,а 1 - активная;
    * `current : number` - отражает процесс выполнения способности, если он равен 0, то способность можно использовать;
* `statuses : array` - содержит число, означающее наличие статуса.

    **1** - Increased<br>
    **2** - Decreased<br>
    **3** - Protected<br>
    **4** - Disabled<br>
* тип функции : **синхронная**

```javascript
CyberFight.API.snapshot(function(mas){
    this.define("mas",mas)
    });
```

### storageGet(name,callback)
Функция предназначена для получения объекта, помещенного в хранилище на сервере.
* `name : string` - имя объекта извлекаемого из хранилища
* `callback : function(val)` -  метод использующий объект из хранилища.
 * `val` - объект из хранилища.
* тип функции : **синхронная**

Пример : 

```javascript
CyberFight.API.storageGet('Message',function(message){
    this.define("Message",message);
    });
```

### storageSet(name, obj)
Функция предназначена для помещения объекта в хранилище на сервере.

* `name : string` - имя объекта;
* `obj : object` - объект помещаемый на сервер.
* тип функции : **синхронная**

Пример : 

```javascript
CyberFight.API.storageSet('Message', "Hello, world");
```

### outcome
Специальный объект при помощи которого на клиенте можно получить результат выполнения действий на сервере. В нем можно создавать произвольные поля, куда помещать информацию. К нему есть доступ только из консоли.

```javascript
CyberFight.API.snapshot(function(snapshot){outcome.snapshot = snapshot});
```