The main potential of this mod is for modpack developers to create their own version of the Xoonglin needs and social classes. Of course, it can be develop in any manner, but the approach followed for the sample datapack is presented here as a guide.

## Steps for designing a social structure and needs
1. Decide which classes will make up the social structure and which relations there are among them, i.e., which upgrade and downgrade paths will be possible. Drawing a diagram can be very helpful.
2. Assign a percentage to each class, thinking on how would be the ideal distribution. Obviously, the percentages must sum 100.
3. Assign needs to each class. Decide if any need is needed for upgrading.
4. Decide on the frequency of each need, its thresholds and the damage they produce.
5. Set the maximum happiness per class. To do it, think on a population of 100 Xoonglins, distributed according to the percentages from 2). Set in a table how much happiness should be accumulated per class. Then, how long (in minecraft days) should it take to fill that happiness (in perfect conditions). Now, calculate the maximum happiness per individual and class.
6. Calculate how much happiness would be produced per day for a given Xoonglin of each class, to fulfill the conditions in the previous step. Distribute that amount into the needs of each class.
7. Set the other parameters of social class such as the spontaneus spawn and the mating thresholds.
8. Set the required happiness to upgrade and downgrade, based on how long it would take for a Xoonglin to change class given its happiness per day expectation.

Once all these parameters are decided, the JSON files for the datapack can be written down. They are explained in the [README](https://github.com/hyperbaton/cft/blob/main/README.md) of the mod.