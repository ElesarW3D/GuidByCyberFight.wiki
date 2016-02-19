# Функции API
Функция предназначена для помещения объекта на сервер в хранилище объектов.<br>
` storageSet: function(name, obj) `

Функция предназначена для получения объекта, помещенного в хранилище объектов.<br>
` storageGet: function (name) `

Позволяет создать таймер и подвесить метод обработчик по нему.<br>
`intervalSet: function (name, callback,time=1000) `
           

            intervalClear: function(name) {
                clearInterval(player.intervals[name]);
                delete player.intervals[name];
                console.log(' --> CyberFight.Framework.Instance static.api > intervalSet > interval ' + name + ' cleared');
            },

            //VALIDATED
           
            },

            //VALIDATED
            move: function (from, to, count) {
                console.log(' --> CyberFight.Framework.Instance static.api > move > called with params [from: ' + from + ', to: ' + to + ', count: ' + count + ']');
                context.model.add(context.gameTick, new CyberFight.Server.Commands.Move(context.model, from, to, count, context, player), (result) => {});
            },

            //VALIDATED
            upgrade: function (from, type) {
                console.log(' --> CyberFight.Framework.Instance static.api > upgrade > called with params [from: ' + from + ', type: ' + type + ']');
                context.model.add(context.gameTick, new CyberFight.Server.Commands.UpgradeFromAPI(context.model, { entity: {} }, type, from, context, player), (result) => {});
            },

            //VALIDATED
            degrade: function (from, type) {
                console.log(' --> CyberFight.Framework.Instance static.api > degrade > called with params [from: ' + from + ', type: ' + type + ']');
                context.model.add(context.gameTick, new CyberFight.Server.Commands.DegradeFromAPI(context.model, { entity: {} }, type, from, context, player), (result) => { });
            },

            //VALIDATED
            invoke: function(from, method, params) {
                console.log(' --> CyberFight.Framework.Instance static.api > invoke > called with params [name: ' + method);

                let entity = context.model._controller.getEntityWithid(from);
                if (entity) entity.handlerExecute(method, params);
            },

            //VALIDATED
            snapshot: function () {
                console.log(' --> CyberFight.Framework.Instance static.api > snapshot > called');

                var snapshot = [];
                context.model._controller.entities.forEach(function (key, item) {
                    snapshot.push({
                        entityid: item.entityid,
                        clientid: item.clientid === player.clientid ? item.clientid : 0,
                        bytes: item.clientid === player.clientid ? item.bytes : 0,
                        entityType: item.clientid === player.clientid ? item.entityType : 1
                    });
                });

                snapshot.sort(function (a, b) {
                    if (a.entityid > b.entityid) return 1;
                    if (b.entityid > a.entityid) return -1;

                    return 0;
                });

                return snapshot;
            },

            //VALIDATED
            loop: function (length, callback, finishCallback) {
                if (length > 1000) return;

                player.loop(length, callback, finishCallback);
            }
<BR>В игре существует дерево объектов<BR>
![дерево объектов](http://s018.radikal.ru/i526/1602/bf/ef4a32a3d6b8.png)