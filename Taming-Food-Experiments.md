An intro to experimenting on the `feature-taming-foods` branch, in the interactive prompt (`pipenv run i`).

The imports:
```py
>>> import ark.taming_food.species ; import ark.taming_food.items ; import ark.taming_food.calc
>>> import ark.taming_food.debug ; from tests.common import *
```

Scan and gather all items and their food effects from the core game - no mods:
```py
>>> ark.taming_food.items.gather_items(loader, limit_modids=[''])
```

Show data for Narcoberry:
```py
>>> ark.taming_food.debug.print_item_effects(ark.taming_food.items.items[BERRYNARC_ITEM].data)
Narcoberry:
      Food:  4.000 @ 3.0
    Torpor:  7.000 @ 3.0
  Affinity:  0.000 @ 1.0
```

Show overrides for the Dodo species:
```py
>>> ark.taming_food.debug.print_species_overrides(ark.taming_food.species.collect_species_data(DODO_CHR, loader), loader)
classname             pri     food*    torp*    aff*    aff=
------------------  -----  --------  -------  ------  ------
SuperTestMeat           1    1             0       1  100000
Kibble_Base_XSmall      1    0.888         0       1     400
Kibble_Base             1    6             0       1      60
Veggie_Base             1    2             0       1      40
Berry_Mejoberry         1   20             0       1      30
Berry_Amarberry         1   13.3333        0       1      20
Berry_Azulberry         1   13.3333        0       1      20
Berry_Tintoberry        1   13.3333        0       1      20
Berry_Stimberry         1  -10             0       1       0
CookedMeat              1    0             0       1       0
CookedPrimeMeat         1    0             0       1       0
RawMeat                 1    0             0       1       0
RawPrimeMeat            1    0             0       1       0
SpoiledMeat             1    0             0       1       0
SweetVeggieCake         1    1             0       1       0
```
(sorted by affinity)

Columns are:
 1) Classname (full blueprint internally, classname only used for convenient display)
 1) Priority (presumably for choosing what to eat first)
 1) Food multiplier (applied to the item's food effect)
 1) Torpor multiplier (applied to the item's torpor effect)
 1) Affinity multiplier (always 1)
 1) Affinity override (how much affinity is gained from the item)