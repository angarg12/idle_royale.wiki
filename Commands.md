# Commands

This section shows which commands are available to your script.

## Global

**goal**: power goal of the round.

**turn**: current turn.

**production**: your total production per turn.

**cache**: cache where you can store variables between turns.

**actor**: object that contains the player data. It has the following format.

    actor = {
      power: 15e6,
      generators: {
        'Tier 1':{level:0}...
      },
      upgrades: {
        "Tier 1-1": {bought:false}...
      },
      spells: {
        'Surge':{
          active: false
        }...
      }
    }

**opponent**: object that contains the enemy data. It has the same format as actor.

## Generator

Generators produce power each turn.

**generator**.getKeys(): list of all generator names.

**generator**.getGenerators(): generator object. It has the following format.

    generators = {
      'Tier 1':{
        price:15,
        power:1,
        upgrades: [
          "Tier 1-1",
          "Tier 1-2"...
        ]
      }...
    }

**generator**.buyPrice(name, number): price to buy number of generators name.

**generator**.maxBuy(name): how many generators of name you can buy.

**generator**.buyGenerators(name, number): buy number of generator name. Return true if it succeeds, false otherwise.

## Upgrade

Upgrades power up generators.

**upgrade**.getKeys(): list of all upgrade names.

**upgrade**.getUpgrades(): upgrade object. It has the following format.

    upgrades = {
        "Tier 1-1": {
          "price" : 100,
          "description" : "Tier 1 production x2",
          "power" : 2
        }...
    }

**upgrade**.buyUpgrade(name): buy the upgrade name. Return true if it succeeds, false otherwise.

## Spell

Spell create unique effects. Spells may have: duration, how many turns they are active; cooldown: how many turns you have to wait between casts; chargers: how many times you can cast it per round.

**spell**.getKeys(): list of all spell names.

**spell**.getSpells(): spell object. It has the following format.

    spells = {	  
      'Surge':{
        description: 'Increase production by 10%',
        price: 1e4,
        duration: 60,
        cooldown: 150
      }...
    }

**spell**.activateSpell(name): activate the spell name. Return true if it succeeds, false otherwise.