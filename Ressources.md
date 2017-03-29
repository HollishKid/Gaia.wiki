## Ressources ? Kesako ?

Vous trouverez sur cette page les différentes "ressources" de développement.
Par _ressource_, entendez les différentes conventions pour harmoniser nos stuffs, quêtes, ...

***

- Commun (Blanc &f)

Attributes:
slot:
Armor: +1 (MAX)
Health: +1 (MAX)
KnockbackResistance: 0
Options:
Repairable: false
Enchantments:
ENCHANT:+1 (MAX)

Armes:
MainHand:
Damage: 4-7
OffHand:
Damage: 1-3

- Non-Commun (Vert &a)

Attributes:
slot:
Armor: +2 à 3 (MAX)
Health: +2 à 3 (MAX)
KnockbackResistance: 0
Options:
Repairable: false
Enchantments:
ENCHANT:+2 (MAX)

Armes:
MainHand:
Damage: 6-11
OffHand:
Damage: 3-5


- Rare (Bleu &9)

Attributes:
slot:
Armor: +4 à 6 (MAX)
Health: +3 à 4 (MAX)
KnockbackResistance: 1 à 3%
Enchantments:
ENCHANT:+3 (MAX)
ENCHANT:+1 (MAX)

Armes:
MainHand:
Damage: 12-19
OffHand:
Damage: 5-17

- Épique (Violet &5)

Attributes:
slot:
Armor: +7 à 9 (MAX)
Health: +4 à 5 (MAX)
KnockbackResistance: 3 à 5%
Enchantments:
ENCHANT:+3 (MAX)
ENCHANT:+3 (MAX)

Armes:
MainHand:
Damage: 20-29
OffHand:
Damage: 13-20

- Légendaire (Orange &6)

Attributes:
slot:
Armor: +10 à 15 (MAX)
Health: +5 à 6 (MAX)
KnockbackResistance: 5 à 10%
Enchantments:
ENCHANT:+4 (MAX)
ENCHANT:+3 (MAX)
ENCHANT:+3 (MAX)

Armes:
MainHand:
Damage: 30-40
OffHand:
Damage: 20-30

- Template du Nom et du Lore:
  NAME: &[couleur de la rareté] [nom de l'objet]

LORE:
- [description de l'objet]
- [petite description]
- ' '
- &7&oRareté : &[couleur de la rareté] [nom de la rareté]

***

Droprate d'Exp:  
  
Moblvl -> Exp  
  
Mobs normaux:  
1 -> 0  
2 -> 1  
3 -> 2  
etc...  
=> MobLvl - 1  
  
Mobs Elites:  
1 -> 1 + 0  
2 -> 2 + 1  
3 -> 3 + 1  
4 -> 4 + 2  
etc...  
=> MobLvl + MobLvl/2  
  
Boss:  
1 -> 2  
2 -> 4  
3 -> 6  
etc...  
=> MobLvl*2  