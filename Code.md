# Раздел разнообразных боевых кодов
### Код для безостановочной генерации фабрик.
`function Active() {`<BR>
    `var context = this;`<BR>
    `CyberFight.API.intervalSet('Active', function () {`<BR>
        `context.update();`<BR>
    `});`<BR>
`}`<BR>

`Active.prototype.update = function () {`<BR>
    `var snapshot = CyberFight.API.snapshot();`<BR>

    `this.container = [];` <BR>

    `var context = this;`<BR>
    `CyberFight.API.loop(255, function (index) {`<BR>
        `if (snapshot[index].clientid) { context.container.push(snapshot[index]); }`<BR>
    `}, function () {`<BR>
        `CyberFight.API.loop(context.container.length, function (subindex) {`<BR>
        `var clasterByte = 11;`<BR>
            `if (context.container[subindex].entityType === 2 && context.container[subindex].bytes > clasterByte) {`<BR>
                `var target = Math.floor(Math.random() * (256 - 1 + 1) + 1);`<BR>
                `var movingByte = 11;`<BR>
                `CyberFight.API.move(context.container[subindex].entityid, target, movingByte);`<BR>
                `CyberFight.API.upgrade(target, "Factory");`<BR>
            `}`<BR>

            `if (context.container[subindex].entityType === 1) {`<BR>
                `CyberFight.API.move(context.container[subindex].entityid, 1, context.container[subindex].bytes);`<BR>
                `CyberFight.API.upgrade(1, "Factory");`<BR>
            `}`<BR>
        `}, function () {`<BR>

        `});`<BR>
    `});`<BR>
`}`<BR>

`CyberFight.API.storageSet('DD', new Active());`<BR>