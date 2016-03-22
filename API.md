
## Вспомогательные объекты API
### outcome
Специальный объект при помощи которого на клиенте можно получить результат выполнения действий на сервере. В нем можно создавать произвольные поля, куда помещать информацию.<br>
`outcome.A = CyberFight.API.snapshot();`

## Функции CyberFight.API

### storageSet(name, obj)
Функция предназначена для помещения объекта в хранилище на сервере.<br>
* name:string - имя объекта;
* obj:object - объект помещаемый на сервер.<br>
* тип функции: **синхронная**<br>

Пример:<br>
`CyberFight.API.
storageSet('Message', "Hello, world");`<br>

### storageGet(name)
Функция предназначена для получения объекта, помещенного в хранилище на сервере.<br>
* name:string - имя объекта извлекаемого из хранилища<br>
* тип функции: **синхронная**<br>
Пример:<br>
`CyberFight.API.storageSet('Message', "Hello, world");`<br>


### intervalSet(name,time)
Позволяет создать таймер и назначить метод обработчик к нему. У каждого пользователя одновременно не может быть более 5 интервалов. Все последующие методы в одной цепочке будут выполняться в рамках этого интервала.<br>
* name:string  - имя таймера;
* time:int  - интервал таймер в миллисекундах.
* тип функции: **асинхронная**<br>
Пример:<br>

`CyberFight.API.intervalSet("Tick",1000)`<br>
`.method(function())`<br>

### intervalClear(name)
Очищает ранее установленный таймер.<br>
  * name:string  - имя таймера.     <br>  
  * тип функции: **синхронная**<br>

`CyberFight.API.intervalClear("Tick")`<br>

### move(from,to,count)

Метод для перемещения байт. **Внимание**! Если переместить все байты из ячейки, то ячейка разрушится и станет нейтральной с 0 байт.<br>
* from:int - позиция информационного объекта игрока, из которой будут изъяты байты;
* to:int - кластер куда они будут помещены;
* count:int  - количество байт для перемещения.<br>
* тип функции: **синхронная**<br>
Пример<br>
`var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);`<br> 
`var myPosition = CyberFight.API.storageGet("myPosition");`
`CyberFight.API.move(myPosition, target, 11);`

### upgrade(from,type)
Позволяет изменить тип информационного объекта на одного из потомков.<br>    
* from:int  - позиция информационного объекта игрока, который будет преобразован в объект потомок;
* type:string - название информационного объекта - потомка. см [Дерево объектов](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree).<br>
* тип функции: **синхронная**<br>
Пример<br>
`var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);`<br>  
`var myCluster = CyberFight.API.storageGet("myCluster");`
`CyberFight.API.move(myCluster, target, 11);`<br>  
`CyberFight.API.upgrade(target, "Factory");`

### degrade(from,type)
 Позволяет изменить тип информационного объекта на одного из предков.<br>
        
* from:int - позиция информационного объекта игрока, который будет  преобразован в объект предок;
* type:string - название информационного объекта - предка. см [Дерево объектов](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree).<br>
* тип функции: **синхронная**<br>

### invoke(from,method,params)
Позволяет использовать активные методы информационных объектов.<br>
         
* from:int - позиция информационного объекта игрока, из которой используется метод;
* method:string - строковое название метода. **Обязательно** с точкой - частью активного имени объекта;
* params:Array - параметры используемого метода. Зависят от информационного объекта. Примеры см. в [дереве объектов](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree)<br>
* тип функции: **синхронная**<br>

### snapshot()
Возвращает объект содержащий картину мира.<br>
Каждый элемент массива snapshot содержит следующие поля:
* entityType - возвращает число означающие тип кластера :<br>

1. [Cluster](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree);
2. [Factory](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree); 
3. [Detector] (https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree);
4. [Generator](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree);
5. [Defender](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree);
6. [Disabler](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree);
7. [Improver](https://github.com/ElesarW3D/GuidByCyberFight/wiki/ObjectTree).

* bytes - количество байт в кластере;
* entityid - адрес памяти на поле: 1 = первая ячейка, а 256 последняя;
* clientid - содержит id клиента или врага, если он был разведан.
* тип функции: **синхронная**<br>

### clientidGet()

Свойство возвращающее ID клиента. В объекте полученном при помощи snapshot() есть поле - **clientid**. Оно содержит идентификатор клиента или врага, если он был разведан. Если **clientid** равен  **clientidGet()**, то ячейка принадлежит игроку. У нейтральной клетки **clientid** === 0. 
* тип функции: **синхронная**<br>

### loop(length, function(index))
Метод реализующий асинхронный цикл. Количество итераций не превышает 1024, таймер между итерациями 1 мс. Методы могут принимать параметры. Моделью запрещено помещать внутри loop еще один цикл loop.<br>
* length:int - количество итераций;
* function(index):function - метод исполняемый при наступлении каждой итерации;
  * index:int - текущее значение length в итерации.
* тип функции: **асинхронная**<br>  
`CyberFight.API.loop(255, function(index){});`

### method(callback)
Метод API предназначенный для добавления в цепочку метода.<br>
* callback:function - метод исполняемый при наступлении каждой итерации;
* тип функции: **синхронная**<br>

### define(name, obj)
Метод API предназначенный для добавления поля в контекст.<br>
* name:string - имя объекта;
* obj:object - объект добавляемый в контекст.
* тип функции: **синхронная**<br>