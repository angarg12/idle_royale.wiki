# Examples

Buy 6 generators of Tier 1. If you can't buy 6, it won't do anything.

    generator.buyGenerators('Tier 1',6);

Buy upgrade Tier 1-1.

    upgrade.buyUpgrade('Tier 1-1');

Activate spell Armageddon.

    spell.activateSpell('Armageddon');

Buy as many generators as you can of Tier 1.

    generator.buyGenerators('Tier 1',generator.maxBuy('Tier 1'));

Buy 1 of each generator.

    for (var genName in generator.getKeys()){
      generator.buyGenerators(generator.getKeys()[genName],1);
    }

Use the cache to store a variable and use it between turns. Cache gets reset each time you load the script.

    if(!cache.counter){
      cache.counter = 10;
    }
    if(cache.counter > 0){
      // do something
      cache.counter--;
    }

Access object fields to use its value in your code.

    actor.power // your current power
    opponent.power // your enemy power
    generator.getGenerators()['Tier 1'].price
    upgrade.getUpgrades()['Tier 1-1'].price
    spell.getSpells()['Surge'].price