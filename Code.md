# Раздел разнообразных боевых кодов
### Код для безостановочной генерации фабрик.
`function Active() {`
    `var context = this;`
    `CyberFight.API.intervalSet('Active', function () {`
   `     context.update();`
   ` });`
`}`

`Active.prototype.update = function () {
    var snapshot = CyberFight.API.snapshot();`

    this.container = [];

    var context = this;
    CyberFight.API.loop(255, function (index) {
        if (snapshot[index].clientid) { context.container.push(snapshot[index]); }
    }, function () {
        CyberFight.API.loop(context.container.length, function (subindex) {
            if (context.container[subindex].entityType === 2 && context.container[subindex].bytes > 30) {
                var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);

                CyberFight.API.move(context.container[subindex].entityid, target, 11);
                CyberFight.API.upgrade(target, "Factory");
            }

            if (context.container[subindex].entityType === 1) {
                CyberFight.API.move(context.container[subindex].entityid, 1, context.container[subindex].bytes);
                CyberFight.API.upgrade(1, "Factory");
            }
        }, function () {

        });
    });
`}`
`CyberFight.API.storageSet('DD', new Active());`