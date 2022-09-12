# Scour
**School:** Destruction

**Restrictions**: 
* _None_

***

Any diseases the victim has are removed. The victim then suffers heavy health and stamina damage based on how many diseases were eliminated using the following formula.

`CommonDamage = (CommonDiseaseTotal * 2) * (max(0,min(100,ResistCommonDisease)) / 100)`
`BlightDamage = (BlightDiseaseTotal * 3) * (max(0,min(100,ResistBlightDisease)) / 100)`
`(CommonDamage + BlightDamage) * (30 * (0.5 + (Potency / 200))`

If the victim has Corprus disease, Scour spells have no effect.

`(min(Magnitude, 100) / 50)^2 * ( (Int * 1.25)^2 + (Wil * 0.75)^2 )`

***

### Stock Spells

***

**Pusbloom** (`bsb_mend_basic`)
> Scour 3pts - 6pts on Touch

> Vendors: 
> * None Currently


**Peryite's Embrace** (`bsb_mend_master`)
> Scour 52pts - 64pts in 10ft on Target

> Vendors: 
> * None Currently


**Rampant Illness** (`bsb_scour_wild`)
> Scour 5pts - 75pts on Target

> Vendors: 
> * None Currently


**Screaming Fever** (`bsb_mend_intermediate`)
> Scour 20pts - 48pts on Touch

> Vendors: 
> * None Currently