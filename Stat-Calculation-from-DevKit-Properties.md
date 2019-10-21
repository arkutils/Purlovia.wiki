<b>B</b><sub>DCSC</sub><b> * (1 + Lw</b><sub>Dino</sub><b> * Iw</b><sub>DCSC</sub><b> * IwM</b><sub>Server</sub><b>) * TBHM</b><sub>DCSC</sub><b> * (1 + IB</b><sub>Dino</sub><b> * IBM</b><sub>DCSC</sub><b> * IBM</b><sub>Server</sub><b>) + Ta</b><sub>DCSC</sub><b> * TaM</b><sub>Server</sub><b>) * (1 + TE</b><sub>Dino</sub><b> * Tm</b><sub>DCSC</sub><b> * TmM</b><sub>Server</sub><b>) * (1 + Ld</b><sub>Dino</sub><b> * Id</b><sub>DCSC</sub><b> * IdM</b><sub>Server</sub><b>)</b>

Stat Multipliers
* if not DontUseValue
* DontUseValue[12]
  * DONTUSESTAT_VALUES = (0, 0, 0, 0, 0, 1, 1, 0, 0, 0, 1, 1)
* MaxStatusValues[12]
  * BASE_VALUES = (100, 100, 100, 100, 100, 100, 0, 0, 0, 0, 0, 0)
  * IS_PERCENT_STAT = (0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 1)
* AmountMaxGainedPerLevelUpValue[12]
  * if CanLevelUpValue
    * CanLevelUpValue[12]
      * CANLEVELUP_VALUES = (0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0)
  * IW_VALUES = (0, 0, 0.06, 0, 0, 0, 0, 0, 0, 0, 0, 0)
  * TheMaxTorporIncreasePerBaseLevel
  * MaxGainedPerLevelUpValueIsPercent[12]
    * LevelUpValueIsPercent = (1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1)
* AmountMaxGainedPerLevelUpValueTamed[12]
  * if CanLevelUpValue
  * EXTRA_MULTS_VALUES = (1.35, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1)
  * ExtraTamedHealthMultiplier
* TamingMaxStatAdditions[12]
* TamingMaxStatMultipliers[12]

Extra Calculation Multipliers
* MaxTamingEffectivenessBaseLevelMultiplier
* DinoMaxStatAddMultiplierImprinting
  * IMPRINT_VALUES = (0.2, 0, 0.2, 0, 0.2, 0.2, 0, 0.2, 0.2, 0.2, 0, 0)
* bCanSuffocate
* bCanSuffocateIfTamed
* bForceGainOxygen
  * not ForceGainOxygen and not CanSuffocateTamed (defaults CanSuffocate)
* ExtraTamedBaseHealthMultiplier
* TamedBaseHealthMultiplier
  * TBHM * ETBHM
* DCSC.TamingIneffectivenessMultiplier = 1.0
* DCSC.MaxTamingEffectivenessBaseLevelMultiplier = 0.5