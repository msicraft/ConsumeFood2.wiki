# Material
- material

# TextureValue
- Texture value when Material is Player_Head

# DisplayName
- DisplayName of the item

# CustomModelData
- CustomModelData
# Lore
- The lore of the item

# PotionEffect
- Potion effects applied when consumed
- Format: [potionType]:[level]:[duration]:[chance]
- Examples (The examples all provide the same effect)
```
- saturation:1:100:0.5
- saturation:1:100:50%
- saturation:1:5s:0.5
- saturation:1:5s:50%
```

# Command
- Execute commands applied when consumed
- Format: [executeType]:[command]
- executeType
```
- console
- player
```
# FoodLevel
- Amount of food level restored when consumed

# Saturation
- Amount of saturation restored when consumed

# CoolDown
- The value used when the value of CooldownType is personal

# Enchant
- List of enchantments to be applied to items
- Format: [enchant]:[level]

# HideEnchant
- Whether or not the item is enchanted

# DisableCrafting
- Prevent crafting of item

# DisableSmelting
- Prevent smelting of item

# DisableAnvil
- Prevent anvil of item

# DisableEnchant
- Prevent enchant of item

# Sound
- Sound to be played when consumed
- Format: [sound]:[volume]:[pitch]

# PotionColor
- Value used when the material is a potion

# HidePotionEffect
- Whether or not the item is potion effect

# HideAdditionalToolTip (+ 1.20.5)
- Hide potion effects, book and firework information, map tooltips, patterns of banners

# Unstackable
- Prevent stacking of items

# InstantEat
- Right click to eat the item immediately

# AlwaysEat (+ 1.20.5)
- Can eat anytime

# EatSeconds (+ 1.20.5)
- Eat seconds (-1 is disable)

# MaxStackSize (+ 1.20.5)
- Max Stack Size (-1 is disable)