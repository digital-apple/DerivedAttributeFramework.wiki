To add or edit a new derived attribute, you must edit `DerivedAttributeFramework.toml` under the `**Attributes**` section:

Basic Syntax:
```toml
# Main section.
[[Attributes]]
# Target attribute. Only Health, Magicka or Stamina are supported by default.
Attribute = "Health"
# The amount (magnitude) of the target attribute that the player receives per level up.
Weight = 5.0

# Derived attribute section. At least one entry is required
[[Attributes.Derived]]
# Target derived attribute.
Attribute = "MeleeDamage"
Weight = 1.5
```