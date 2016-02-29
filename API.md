API игры - это механизм при помощи которого, вы можете манипулировать игровой моделью. Он защищает сервер от перегрузок, и не позволяет игроку своими алгоритмами заблокировать другого игрока. Более подробно в [инфраструктуре игры](https://github.com/ElesarW3D/GuidByCyberFight/wiki/infrastructure).
В игре cyberfight два пространства имен. Пространство имен API - предназначено, для стандартных функций, а Community - общедоступное пространство имен для всех пользователей, которое может быть ими расширено.
#Функции API

## Функции CyberFight.API
### storageSet(string name,object obj)
Функция предназначена для помещения объекта на сервер в хранилище объектов.<br>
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

### storageGet(string name)
Функция предназначена для получения объекта, помещенного в хранилище объектов.<br>
* name - имя объекта извлекаемого с хранилища<br>
<br>

### intervalSet(string name, fanction callback,string time=1000)
Позволяет создать таймер и назначить метод обработчик к нему. У каждого пользователя одновременно не может быть более 5 интервалов.<br>
* name - имя таймера;
* callback - это метод, который будет выполнять по таймеру.
* time - интервал таймер в миллисекундах    
Пример:<br>
`function Active() {`<br>
    `var context = this;`<br>
    `CyberFight.API.intervalSet('Active', function () {`<br>
        `context.update();`<br>
    `});`<br>

### intervalClear(string name)
Очищает ранее установленный таймер.<br>
  * name - имя таймера;     <br>  

### move(int from,int to,int count)

Метод для перемещения байт<br>
* from - позиция информационного объекта применяемого, из которой будут изъяты байты.
* to - кластер куда они будут помещены. 
* count - количество байт для перемещения<br>
Пример<br>
`var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);`<br>  
`CyberFight.API.move(context.container[subindex].entityid, target, 13);`

### upgrade(int from,string type)
Позволяет изменить тип информационного объекта, на одного из потомков.<br>    
* from - позиция информационного объекта применяемого, который будет преобразован объект потомок.
* type - Название информационного объекта - потомка. см Дерево объектов<br>
Пример<br>
`var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);`<br>  
`CyberFight.API.move(context.container[subindex].entityid, target, 13);`<br>  
`CyberFight.API.upgrade(target, "Factory");`

### degrade(int from,string type)
 Позволяет изменить тип информационного объекта, на одного из предков.<br>
        
* from - позиция информационного объекта применяемого, который будет преобразован объект предок.
* type - Название информационного объекта - предка. см Дерево объектов<br>

### invoke(int from,string method,object[] params)
Позволяет использовать активные методы информационных объектов.<br>
         
* from - позиция информационного объекта применяемого, который будет использовать метод.
* method - строковое название метода
* params - параметры используемого метода. Зависят от информационного объекта<br>

### snapshot()
Возвращает объект содержащий картину мира.<br>
Каждый элемент массива snapshot содержит следующие поля:
* entityType - возвращает число означающие тип кластера :<br>

1. Claster
2. Factory 
3. Detector 
4. Generator
5. Defender
6. Disabler
7. Improver

* bytes - количество байт в кластере
* entityid - адрес памяти на поле: 1 = первая ячейка, а 256 последняя.
* clientid - содержит id клиента или врага(если он был разведан).


### clientidGet()

Свойство возвращающее ID клиента.


### loop(int length, function callback,function  finishCallback)
Метод реализующий асинхронный цикл. Количество итераций не превышает 1000, таймер между итерациями около 10 мс.<br>
* length - количество итераций.
* callback - метод исполняемый по каждой итерации
* finishCallback - метод исполняемый по завершении всех итераций<br>