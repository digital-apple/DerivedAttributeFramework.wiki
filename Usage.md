To add or edit a new derived attribute, you must edit `DerivedAttributeFramework.toml` under the `Attributes` section:

Attribute names uses their default identifiers. They can be seen in [UESP](https://en.uesp.net/wiki/Skyrim_Mod:Actor_Value_Indices).

Basic Syntax:
```toml
# Main section.
[[Attributes]]
# Target main attribute. Only Health, Magicka or Stamina are supported by default.
Attribute = "Health"
# The amount (magnitude) of the target attribute that the player receives per level up.
Weight = 5.0

# Derived attribute section. At least one entry is required
[[Attributes.Derived]]
# Target derived attribute.
Attribute = "MeleeDamage"
Weight = 1.5

[[Attributes]]
Attribute = "Magicka"
Weight = 7.0

[[Attributes.Derived]]
Attribute = "AlterationMod"
Weight = 0.625

[[Attributes]]
Attribute = "Stamina"
Weight = 6.0

[[Attributes.Derived]]
Attribute = "SpeedMult"
Weight = 0.3
```
While at least one derived attribute is required, you can add as many as you want to the list:
```toml
[[Attributes]]
Attribute = "Health"
Weight = 5.0

[[Attributes.Derived]]
Attribute = "MeleeDamage"
Weight = 1.5

[[Attributes.Derived]]
Attribute = "WeaponSpeedMult"
Weight = 0.005

[[Attributes.Derived]]
Attribute = "ShoutRecoveryMult"
Weight = 1.25
```
**Optionally**, extra values can be added for both main and derived attributes, the player receives every extra attribute that is owned by their selected attribute:
```toml
[[Attributes]]
Attribute = "Health"
Weight = 5.0

# No extra derived attributes are granted when choosing 'CarryWeight'!
[[Attributes.Derived]]
Attribute = "CarryWeight"
Weight = 5.5

[[Attributes.Derived]]
Attribute = "MeleeDamage"
Weight = 1.5

# The player receives extra derived 'Enchanting' levels, but only if 'MeleeDamage' was chosen.
[[Attributes.Derived.Extra]]
Attribute = "Enchanting"
Weight = 1.6

# The player receives every attribute below if 'Health' was chosen.
[[Attributes.Extra]]
Attribute = "Alchemy"
Weight = 4.0

[[Attributes.Extra]]
Attribute = "PoisonResist"
Weight = 1.0
```
Optionally, Global Variables can be included under an entry. When set, the Weight value is read from them instead.
```toml
[[Attributes]]
Attribute = "Health"
Weight = 5.0
Global = "0x123~Skyrim.esm" # The default weight '5.0' is ignored and whatever value 
                            # the global variable of form id 0x123 contains is used instead.
[[Attributes.Derived]]
Attribute = "MeleeDamage"
Weight = 1.5

[[Attributes]]
Attribute = "Magicka"
Weight = 7.0

[[Attributes.Derived]]
Attribute = "AlterationMod"
Weight = 0.625
```