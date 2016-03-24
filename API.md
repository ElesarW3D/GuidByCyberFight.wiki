
## Вспомогательные объект API
### outcome
Специальный объект при помощи которого на клиенте можно получить результат выполнения действий на сервере. В нем можно создавать произвольные поля, куда помещать информацию.

```javascript
outcome.snapshot = CyberFight.API.snapshot();
```

## Функции CyberFight.API

### storageSet(name, obj)
Функция предназначена для помещения объекта в хранилище на сервере.

* `name: string` - имя объекта;
* `obj: object` - объект помещаемый на сервер.
* тип функции: **синхронная**

Пример:

```javascript
CyberFight.API.storageSet('Message', "Hello, world");
```

### storageGet(name)
Функция предназначена для получения объекта, помещенного в хранилище на сервере.

* `name: string` - имя объекта извлекаемого из хранилища
* тип функции: **синхронная**

Пример:

```javascript
var message = CyberFight.API.storageGet('Message');
```

### intervalSet(name, time)
Позволяет создать таймер и назначить метод обработчик к нему. У каждого пользователя одновременно не может быть более 5 интервалов. Все последующие методы в одной цепочке будут выполняться в рамках этого интервала.

* `name: string`  - имя таймера;
* `time: number`  - интервал таймер в миллисекундах.
* тип функции: **асинхронная**

Пример:

```javascript
CyberFight.API
    .intervalSet("Tick",1000)
    .method(function(){
     //рабочий код
    });
```

### intervalClear(name)
Очищает ранее установленный таймер.

  * `name: string`  - имя таймера.     
  * тип функции: **синхронная**

```javascript
CyberFight.API.intervalClear("Tick");
```

### move(from, to, count)

Метод для перемещения байт. **Внимание**! Если переместить все байты из ячейки, то ячейка разрушится и станет нейтральной с 0 байт.

* `from: number` - позиция информационного объекта игрока, из которой будут изъяты байты;
* `to: number` - кластер куда они будут помещены;
* `count: number`  - количество байт для перемещения.
* тип функции: **синхронная**

Пример:

```javascript
CyberFight.API.move(100, 101, 11);
```

### upgrade(from, type)
Позволяет изменить тип информационного объекта на одного из потомков.

* `from: number` - позиция информационного объекта игрока, который будет преобразован в объект потомок;
* `type: string` - название информационного объекта - потомка. см [Дерево объектов](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree).
* тип функции: **синхронная**

Пример:

```javascript
var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);
CyberFight.API.upgrade(target, "Factory");
```

### degrade(from, type)
 Позволяет изменить тип информационного объекта на одного из предков.
        
* `from: number` - позиция информационного объекта игрока, который будет  преобразован в объект предок;
* `type: string` - название информационного объекта - предка. см [Дерево объектов](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree).
* тип функции: **синхронная**

```javascript
var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);
CyberFight.API.degrade(target, "Cluster");
```

### invoke(from, method, params)
Позволяет использовать активные методы информационных объектов.
         
* `from: number` - позиция информационного объекта игрока, из которой используется метод;
* `method: string` - строковое название метода. **Обязательно** с точкой - частью активного имени объекта;
* `params: array` - параметры используемого метода. Зависят от информационного объекта. Примеры см. в [дереве объектов](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)
* тип функции: **синхронная**

### snapshot()
Возвращает объект содержащий картину мира.
Каждый элемент массива snapshot содержит следующие поля:

* entityType - возвращает число означающие тип кластера:

    **1** -  [Cluster](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
    **2** -  [Factory](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br> 
    **3** -  [Detector] (https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
    **4** -  [Generator](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
    **5** -  [Defender](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
    **6** -  [Disabler](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
    **7** -  [Improver](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)
* bytes - количество байт в кластере;
* entityid - адрес памяти на поле: 1 = первая ячейка, а 256 последняя;
* clientid - содержит id клиента или врага, если он был разведан.
* тип функции: **синхронная**

### clientidGet(function(val))

Свойство возвращающее ID клиента. В объекте полученном при помощи snapshot() есть поле - **clientid**. Оно содержит идентификатор клиента или врага, если он был разведан. Если **clientid** равен  **clientidGet()**, то ячейка принадлежит игроку. У нейтральной клетки **clientid** === 0.
 
* function - метод использующий **clientid**;
   * val - val = **clientid**;
* тип функции: **синхронная**

### loop(length, callback)
Метод реализующий асинхронный цикл. Количество итераций не превышает 1024, таймер между итерациями 1 мс. Методы могут принимать параметры. Моделью запрещено помещать внутри loop еще один цикл loop.

* `length: number`- количество итераций;
* `callback: function` - принимает `index`, вызываемая каждую итерацию;
  * `index: number` - индекс итерации.
* тип функции: **асинхронная**

```javascript 
CyberFight.API.loop(255, function(index){});
```

### method(callback)
Метод API предназначенный для добавления в цепочку вызовов.

* `callback: function` - пользовательская функция;
* тип функции: **синхронная**

```javascript 
CyberFight.API.method(function(){});
```

### define(name, obj)
Метод API предназначенный для добавления поля в контекст.<br>
* `name: string` - имя объекта;
* `obj: object` - объект добавляемый в контекст.
* тип функции: **синхронная**

```javascript 
CyberFight.API
    .define("ten",10);
    .method(function(){
     var getTen = this.ten
    }
```