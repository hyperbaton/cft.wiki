Each Xoonglin belongs to a Social Class. Each social class has a different set of needs.

Xoonglins may change of social class if they meet certain criteria. This creates a hyerarchical tree of social classes, whithin which a Xoonglin may upgrade or downgrade.

## Requirements for upgrading the social class

There are three kinds of requirements for upgrading into a new social class, all of which must be checked in order to change the class:
- A minimum level of happiness must be reached.
- Some social classes require that a given need is satisfied at least to some ammount.
- Some social structure must be respected. If there are too many Xoonglins of some social classes, the upgrade is not possible.

All of these requirements can be configured per social class in datapacks.

## Requirements for downgrading the social class

If the Xoonglins don't get their needs satisfied, they may downgrade to a lower social class. This will happen if any of the requirements for keeping its class is not satisfied:
- A minimum level of happiness must be maintained.
- Some social classes require that a given need is satisfied at least to some ammount.
- Some social structure must be respected. If there are too many Xoonglins of some social classes, some of them will be dropped to another social class.

In the same manner as the upgrading, all of these requirements can be configured per social class in datapacks.

## Datapack configuration of social classes

<details>
    <summary>Sample social class file</summary>

```json
{
  "id": "cft:patrician",
  "maxHappiness": 4000.0,
  "matingHappinessThreshold": 800.0,
  "spontaneouslySpawnPopulation": 0,
  "needs": [
    "cft:gold_nugget_need",
    "cft:book_need",
    "cft:pork_need",
    "cft:patrician_home"
  ],
  "upgrades": [
    {
      "nextClass": "cft:noble",
      "requiredHappiness": 1000,
      "requiredNeeds": [
        {
          "need": "cft:gold_nugget_need",
          "satisfactionThreshold": 0.85
        }
      ],
      "socialStructureRequirements": [
        {
          "socialClass": "cft:patrician",
          "percentage": 0.06
        }
      ]
    }
  ],
  "downgrades": [
    {
      "nextClass": "cft:citizen",
      "requiredHappiness": 60,
      "requiredNeeds": [
        {
          "need": "cft:gold_nugget_need",
          "satisfactionThreshold": 0.40
        }
      ],
      "socialStructureRequirements": []
    }
  ]
}
```

</details>

- `id`: Identifier of the social class.
- `maxHappiness`: Happiness for a single Xoonglin of this class will not get greater
  than this.
- `matingHappinessThreshold`: The happiness value a Xoonglin needs to achieve to consider
  mating. Extra conditions may apply.
- `spontaneouslySpawnPopulation`: The number of individuals of this class that will
  spawn (per player) if homes are available. Apart from these, they need to mate or come
  from other classes.
- `needs`: The list of needs, as references, for this class.
- `upgrades`: A list of ways a Xoonglin can become a higher class.
    - `nextClass`: Reference to next class.
    - `requiredHappiness`: Minimum happiness level to consider upgrading.
    - `requiredNeeds`: These needs have to be satisfied at the given value for the upgrade
      to be possible.
    - `socialStructureRequirements`: A list of such requirements. Each social class mentioned
      must represent a percentage lower or equal to this one. Always in the range [0,1].
- `downgrade`: A list of ways a Xoonglin can become a lower class.
    - `nextClass`: Reference to next class.
    - `requiredHappiness`: If happiness gets lower than this, the Xoonglin will downgrade.
    - `requiredNeeds`: These needs have to be satisfied at the given value or the Xoonglin will
      downgrade.
    - `socialStructureRequirements`: A list of such requirements. Each social class mentioned
      must represent a percentage higher or equal to this one. Always in the range [0,1].
