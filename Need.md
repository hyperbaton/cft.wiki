A Need represents a fundamental requirement of Xoonglins, which they have to satisfy to maintain their well-being and happiness. Each Need defines specific conditions that must be met periodically to keep the Xoonglins satisfied. If a Need is unmet, it can negatively affect the Xoonglins' happiness and even their health, encouraging players to actively manage their resources and infrastructure.

## Need types
Needs are categorized into different types, each of which has different mechanics for being satisfied. More Need types may be added on future versions of the mod, and it is even possible to create addons that introduce new need types. Currently, the need types are:

* **Goods Needs**: Represent consumable items that Xoonglins require, such as food or materials.

     _Example: Bread, potatoes, or other Minecraft items._
* **Home Needs**: Represent the physical environment required for the Xoonglins to live and feel comfortable.

     _Example: A wooden house or a cobblestone structure._
* **Altitude Needs**: A range of altitude (Y coordinate) the Xoonglin needs to live within.

     _Example: From 64 to 128 meters high._
* **Biome Needs**: A given set of biomes where the Xoonglin can live comfortably.

     _Example: The mountain biomes._
* **Fluid Needs**: Some fluids in a given quantity the Xoonglin consumes regularly.

     _Example: Half bucket of water (500mB) per day._
* **Energy Needs**: The Xoonglin needs some Forge Energy.

     _Example: 50 Forge Energy thrice a day._
* **Lighting Needs**: The Xoonglin likes to have an illuminated environment.

     _Example: Minimum light level of 10._
* **Social Needs**: The Xooling wants some company (but not too much).

     _Example: Minimum of 10 other Xoonglins of the same class, but not more than 3 of a higher class._

## Need lifecycle

Each need of a Xoonglin is, at any moment, satisfied to a given extent (measured as a percentage). There is a threshold above which the need is considered satisfied, and there is another threshold below which the Xoonglin will recieve damage.

A Need that is fulfilled will increase the Xoonglin's happiness over time.

When a Xoonglin changes its social class, its needs will change as well. They start right at the satisfaction threshold.

## Customizing Needs
Needs can be fully customized through datapacks. Modpack developers can:

- Add new needs (of an already present type).
- Adjust satisfaction thresholds, frequencies, and happiness impacts.
- Add new types of Needs (e.g., need for a new feature introduced by the mod; this requires code).
