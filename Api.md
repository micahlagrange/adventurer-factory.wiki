# Using the Api

Once you've [started the server](https://github.com/micahlagrange/adventurer-factory/wiki/Starting-the-rack-server-with-rake) it will respond to the following paths:

## Roll a dice
`/dice/d20`

You can pass `d20`, `d10`,  or dice with any number of sides.

```json
{"sides":20,"value":6}
```

## Bulk operations

`/dice/d20/3`
```json
[{"sides":20,"value":20},{"sides":20,"value":15},{"sides":20,"value":7}]
```

## Advantage / disadvantage 

Following the [D&D 5th edition rules](https://www.dndbeyond.com/compendium/rules/basic-rules/using-ability-scores#AdvantageandDisadvantage)

### Advantage

`/dice/d20/advantage`

rolls 2 dice and returns the higher one

### Disadvantage

`/dice/d20/disadvantage`

rolls 2 dice and returns the lower one

