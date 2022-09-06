# Mend
**School:** Alteration

**Restrictions**: 
* No Enchanting
* Touch/Target Only

***

Upon casting, the spell generates a **Value Threshold**—a number that the target item's gold value is compared against—using the following formula.

`(min(Magnitude, 100) / 50)^2 * ( (Int * 1.25)^2 + (Wil * 0.75)^2 )`

The target object's gold value is compared to the Value Threshold to determine how much the object is repaired:

* If the gold value is <= value threshold, the object is repaired up to (Alteration)%.
* If the gold value is instead <= double the value threshold, the object is repaired half of the way to (Alteration)%, minimum 1 point.
* If the gold value is instead <= four times the value threshold, the object is repaired one quarter of the way to (Alteration)%, minimum 1 point.
* In all other cases, the object is repaired one eighth of the way to (Alteration)%, minimum 1 point.

A Mend spell can never repair an object to a higher condition percentage than the caster's Alteration score. If the caster's Alteration exceeds 100, it is treated as 100 for this limit.

***

### Stock Spells

***

**Artisan's Touch** (`bsb_mend_intermediate`)
> Mend 45pts - 55pts on Touch

> Vendors: 
> * None Currently


**Darning** (`bsb_mend_basic`)
> Mend 3pts - 12pts on Touch

> Vendors: 
> * None Currently


**Forge Anew** (`bsb_mend_master`)
> Mend 85pts on Touch

> Vendors: 
> * None Currently


**Wild Mending** (`bsb_mend_wild`)
> Mend 15pts - 75pts on Touch

> Vendors: 
> * None Currently