# Explanation
The following results are the return values of all public methods in the API excluding getters.
The result recieved can vary due to randomizing functions however the format should reflect those seen below.
> This acts as the projects first test report and all tests were conducted 09/25-23
# generateRandomizedCharacter
![image](https://github.com/wachtelhund/dnd_api_helper/assets/85429142/2cf1aa3c-94b1-4d9e-943c-997e9bc0ed19)
```js
{
  "character": {
    "race": {
      "index": "halfling",
      "name": "Halfling",
      "speed": 25,
      "ability_bonuses": [
        {
          "ability_score": {
            "index": "dex",
            "name": "DEX",
            "url": "/api/ability-scores/dex"
          },
          "bonus": 2
        }
      ],
      "age": "A halfling reaches adulthood at the age of 20 and generally lives into the middle of his or her second century.",
      "alignment": "Most halflings are lawful good. As a rule, they are good-hearted and kind, hate to see others in pain, and have no tolerance for oppression. They are also very orderly and traditional, leaning heavily on the support of their community and the comfort of their old ways.",
      "size": "Small",
      "size_description": "Halflings average about 3 feet tall and weigh about 40 pounds. Your size is Small.",
      "starting_proficiencies": [],
      "languages": [
        {
          "index": "common",
          "name": "Common",
          "url": "/api/languages/common"
        },
        {
          "index": "halfling",
          "name": "Halfling",
          "url": "/api/languages/halfling"
        }
      ],
      "language_desc": "You can speak, read, and write Common and Halfling. The Halfling language isn't secret, but halflings are loath to share it with others. They write very little, so they don't have a rich body of literature. Their oral tradition, however, is very strong. Almost all halflings speak Common to converse with the people in whose lands they dwell or through which they are traveling.",
      "traits": [
        {
          "index": "brave",
          "name": "Brave",
          "url": "/api/traits/brave"
        },
        {
          "index": "halfling-nimbleness",
          "name": "Halfling Nimbleness",
          "url": "/api/traits/halfling-nimbleness"
        },
        {
          "index": "lucky",
          "name": "Lucky",
          "url": "/api/traits/lucky"
        }
      ],
      "subraces": [
        {
          "index": "lightfoot-halfling",
          "name": "Lightfoot Halfling",
          "url": "/api/subraces/lightfoot-halfling"
        }
      ],
      "url": "/api/races/halfling"
    },
    "class": {
      "index": "monk",
      "name": "Monk",
      "hit_die": 8,
      "proficiency_choices": [
        {
          "desc": "Choose two from Acrobatics, Athletics, History, Insight, Religion, and Stealth",
          "choose": 2,
          "type": "proficiencies",
          "from": {
            "option_set_type": "options_array",
            "options": [
              {
                "option_type": "reference",
                "item": {
                  "index": "skill-acrobatics",
                  "name": "Skill: Acrobatics",
                  "url": "/api/proficiencies/skill-acrobatics"
                }
              },
              {
                "option_type": "reference",
                "item": {
                  "index": "skill-athletics",
                  "name": "Skill: Athletics",
                  "url": "/api/proficiencies/skill-athletics"
                }
              },
              {
                "option_type": "reference",
                "item": {
                  "index": "skill-history",
                  "name": "Skill: History",
                  "url": "/api/proficiencies/skill-history"
                }
              },
              {
                "option_type": "reference",
                "item": {
                  "index": "skill-insight",
                  "name": "Skill: Insight",
                  "url": "/api/proficiencies/skill-insight"
                }
              },
              {
                "option_type": "reference",
                "item": {
                  "index": "skill-religion",
                  "name": "Skill: Religion",
                  "url": "/api/proficiencies/skill-religion"
                }
              },
              {
                "option_type": "reference",
                "item": {
                  "index": "skill-stealth",
                  "name": "Skill: Stealth",
                  "url": "/api/proficiencies/skill-stealth"
                }
              }
            ]
          }
        },
        {
          "desc": "Choose one type of artisan’s tools or one musical instrument",
          "type": "proficiencies",
          "choose": 1,
          "from": {
            "option_set_type": "options_array",
            "options": [
              {
                "option_type": "choice",
                "choice": {
                  "desc": "artisan's tools",
                  "type": "proficiencies",
                  "choose": 1,
                  "from": {
                    "option_set_type": "options_array",
                    "options": [
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "alchemists-supplies",
                          "name": "Alchemist's Supplies",
                          "url": "/api/proficiencies/alchemists-supplies"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "brewers-supplies",
                          "name": "Brewer's Supplies",
                          "url": "/api/proficiencies/brewers-supplies"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "calligraphers-supplies",
                          "name": "Calligrapher's Supplies",
                          "url": "/api/proficiencies/calligraphers-supplies"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "carpenters-tools",
                          "name": "Carpenter's Tools",
                          "url": "/api/proficiencies/carpenters-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "cartographers-tools",
                          "name": "Cartographer's Tools",
                          "url": "/api/proficiencies/cartographers-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "cobblers-tools",
                          "name": "Cobbler's Tools",
                          "url": "/api/proficiencies/cobblers-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "cooks-utensils",
                          "name": "Cook's utensils",
                          "url": "/api/proficiencies/cooks-utensils"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "glassblowers-tools",
                          "name": "Glassblower's Tools",
                          "url": "/api/proficiencies/glassblowers-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "jewelers-tools",
                          "name": "Jeweler's Tools",
                          "url": "/api/proficiencies/jewelers-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "leatherworkers-tools",
                          "name": "Leatherworker's Tools",
                          "url": "/api/proficiencies/leatherworkers-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "masons-tools",
                          "name": "Mason's Tools",
                          "url": "/api/proficiencies/masons-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "painters-supplies",
                          "name": "Painter's Supplies",
                          "url": "/api/proficiencies/painters-supplies"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "potters-tools",
                          "name": "Potter's Tools",
                          "url": "/api/proficiencies/potters-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "smiths-tools",
                          "name": "Smith's Tools",
                          "url": "/api/proficiencies/smiths-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "tinkers-tools",
                          "name": "Tinker's Tools",
                          "url": "/api/proficiencies/tinkers-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "weavers-tools",
                          "name": "Weaver's Tools",
                          "url": "/api/proficiencies/weavers-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "woodcarvers-tools",
                          "name": "Woodcarver's Tools",
                          "url": "/api/proficiencies/woodcarvers-tools"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "disguise-kit",
                          "name": "Disguise Kit",
                          "url": "/api/proficiencies/disguise-kit"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "forgery-kit",
                          "name": "Forgery Kit",
                          "url": "/api/proficiencies/forgery-kit"
                        }
                      }
                    ]
                  }
                }
              },
              {
                "option_type": "choice",
                "choice": {
                  "desc": "musical instrument",
                  "type": "proficiencies",
                  "choose": 1,
                  "from": {
                    "option_set_type": "options_array",
                    "options": [
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "bagpipes",
                          "name": "Bagpipes",
                          "url": "/api/proficiencies/bagpipes"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "drum",
                          "name": "Drum",
                          "url": "/api/proficiencies/drum"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "dulcimer",
                          "name": "Dulcimer",
                          "url": "/api/proficiencies/dulcimer"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "flute",
                          "name": "Flute",
                          "url": "/api/proficiencies/flute"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "lute",
                          "name": "Lute",
                          "url": "/api/proficiencies/lute"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "lyre",
                          "name": "Lyre",
                          "url": "/api/proficiencies/lyre"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "horn",
                          "name": "Horn",
                          "url": "/api/proficiencies/horn"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "pan-flute",
                          "name": "Pan flute",
                          "url": "/api/proficiencies/pan-flute"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "shawm",
                          "name": "Shawm",
                          "url": "/api/proficiencies/shawm"
                        }
                      },
                      {
                        "option_type": "reference",
                        "item": {
                          "index": "viol",
                          "name": "Viol",
                          "url": "/api/proficiencies/viol"
                        }
                      }
                    ]
                  }
                }
              }
            ]
          }
        }
      ],
      "proficiencies": [
        {
          "index": "simple-weapons",
          "name": "Simple Weapons",
          "url": "/api/proficiencies/simple-weapons"
        },
        {
          "index": "shortswords",
          "name": "Shortswords",
          "url": "/api/proficiencies/shortswords"
        },
        {
          "index": "saving-throw-dex",
          "name": "Saving Throw: DEX",
          "url": "/api/proficiencies/saving-throw-dex"
        },
        {
          "index": "saving-throw-str",
          "name": "Saving Throw: STR",
          "url": "/api/proficiencies/saving-throw-str"
        }
      ],
      "saving_throws": [
        {
          "index": "str",
          "name": "STR",
          "url": "/api/ability-scores/str"
        },
        {
          "index": "dex",
          "name": "DEX",
          "url": "/api/ability-scores/dex"
        }
      ],
      "starting_equipment": [
        {
          "equipment": {
            "index": "dart",
            "name": "Dart",
            "url": "/api/equipment/dart"
          },
          "quantity": 10
        }
      ],
      "starting_equipment_options": [
        {
          "desc": "(a) a shortsword or (b) any simple weapon",
          "choose": 1,
          "type": "equipment",
          "from": {
            "option_set_type": "options_array",
            "options": [
              {
                "option_type": "counted_reference",
                "count": 1,
                "of": {
                  "index": "shortsword",
                  "name": "Shortsword",
                  "url": "/api/equipment/shortsword"
                }
              },
              {
                "option_type": "choice",
                "choice": {
                  "desc": "any simple weapon",
                  "choose": 1,
                  "type": "equipment",
                  "from": {
                    "option_set_type": "equipment_category",
                    "equipment_category": {
                      "index": "simple-weapons",
                      "name": "Simple Weapons",
                      "url": "/api/equipment-categories/simple-weapons"
                    }
                  }
                }
              }
            ]
          }
        },
        {
          "desc": "(a) a dungeoneer’s pack or (b) an explorer’s pack",
          "choose": 1,
          "type": "equipment",
          "from": {
            "option_set_type": "options_array",
            "options": [
              {
                "option_type": "counted_reference",
                "count": 1,
                "of": {
                  "index": "dungeoneers-pack",
                  "name": "Dungeoneer's Pack",
                  "url": "/api/equipment/dungeoneers-pack"
                }
              },
              {
                "option_type": "counted_reference",
                "count": 1,
                "of": {
                  "index": "explorers-pack",
                  "name": "Explorer's Pack",
                  "url": "/api/equipment/explorers-pack"
                }
              }
            ]
          }
        }
      ],
      "class_levels": "/api/classes/monk/levels",
      "multi_classing": {
        "prerequisites": [
          {
            "ability_score": {
              "index": "dex",
              "name": "DEX",
              "url": "/api/ability-scores/dex"
            },
            "minimum_score": 13
          },
          {
            "ability_score": {
              "index": "wis",
              "name": "WIS",
              "url": "/api/ability-scores/wis"
            },
            "minimum_score": 13
          }
        ],
        "proficiencies": [
          {
            "index": "simple-weapons",
            "name": "Simple Weapons",
            "url": "/api/proficiencies/simple-weapons"
          },
          {
            "index": "shortswords",
            "name": "Shortswords",
            "url": "/api/proficiencies/shortswords"
          }
        ]
      },
      "subclasses": [
        {
          "index": "open-hand",
          "name": "Open Hand",
          "url": "/api/subclasses/open-hand"
        }
      ],
      "url": "/api/classes/monk"
    },
    "subclass": {
      "index": "open-hand",
      "name": "Open Hand",
      "url": "/api/subclasses/open-hand"
    },
    "spells": {
      "count": 0,
      "results": []
    },
    "proficiencies": [
      {
        "index": "simple-weapons",
        "name": "Simple Weapons",
        "url": "/api/proficiencies/simple-weapons"
      },
      {
        "index": "shortswords",
        "name": "Shortswords",
        "url": "/api/proficiencies/shortswords"
      },
      {
        "index": "saving-throw-dex",
        "name": "Saving Throw: DEX",
        "url": "/api/proficiencies/saving-throw-dex"
      },
      {
        "index": "saving-throw-str",
        "name": "Saving Throw: STR",
        "url": "/api/proficiencies/saving-throw-str"
      }
    ],
    "features": {
      "count": 1,
      "results": [
        {
          "index": "deflect-missiles",
          "name": "Deflect Missiles",
          "url": "/api/features/deflect-missiles"
        }
      ]
    }
  }
}
```

# getRandomSpells
![image](https://github.com/wachtelhund/dnd_api_helper/assets/85429142/4cab41f5-0985-439f-9e1c-141e59f6a743)
```js
{
  "count": 2,
  "results": [
    {
      "index": "guards-and-wards",
      "name": "Guards and Wards",
      "url": "/api/spells/guards-and-wards"
    },
    {
      "index": "true-seeing",
      "name": "True Seeing",
      "url": "/api/spells/true-seeing"
    }
  ]
}
```
# getRandomFeatures
![image](https://github.com/wachtelhund/dnd_api_helper/assets/85429142/6a5c2284-ca96-4304-b210-fb2baa6609c9)
```js
{
  "count": 2,
  "results": [
    {
      "index": "wizard-ability-score-improvement-5",
      "name": "Ability Score Improvement",
      "url": "/api/features/wizard-ability-score-improvement-5"
    },
    {
      "index": "sculpt-spells",
      "name": "Sculpt Spells",
      "url": "/api/features/sculpt-spells"
    }
  ]
}
```

# getClassFeatures
![image](https://github.com/wachtelhund/dnd_api_helper/assets/85429142/9798e7e0-bce7-4579-a21c-f05649ceeb90)
```js
{
  "count": 2,
  "results": [
    {
      "index": "wizard-ability-score-improvement-5",
      "name": "Ability Score Improvement",
      "url": "/api/features/wizard-ability-score-improvement-5"
    },
    {
      "index": "sculpt-spells",
      "name": "Sculpt Spells",
      "url": "/api/features/sculpt-spells"
    }
  ]
}
```

# isValidAmountSides
![image](https://github.com/wachtelhund/dnd_api_helper/assets/85429142/f5acc2a7-b457-4a91-a50e-be2bbf89dcb3)
```js
true
```

# roll
![image](https://github.com/wachtelhund/dnd_api_helper/assets/85429142/b7ecf740-dbcc-495e-aefa-6a560527e627)
```js
9
```

# rollMupltipleTimes
![image](https://github.com/wachtelhund/dnd_api_helper/assets/85429142/4e9799e6-a817-4a58-8c2d-ce49df299691)
```js
[
  15,
  10,
  8,
  10,
  5
]
```
# getRandomMonsters
![image](https://github.com/wachtelhund/dnd_api_helper/assets/85429142/30f73731-030c-4305-b37a-baf0db29416e)
```js
[
  {
    "index": "wereboar-hybrid",
    "name": "Wereboar, Hybrid Form",
    "size": "Medium",
    "type": "humanoid",
    "subtype": "human",
    "alignment": "neutral evil",
    "armor_class": [
      {
        "type": "natural",
        "value": 11
      }
    ],
    "hit_points": 78,
    "hit_dice": "12d8",
    "forms": [
      {
        "index": "wereboar-boar",
        "name": "Wereboar, Boar Form",
        "url": "/api/monsters/wereboar-boar"
      },
      {
        "index": "wereboar-human",
        "name": "Wereboar, Human Form",
        "url": "/api/monsters/wereboar-human"
      }
    ],
    "hit_points_roll": "12d8+24",
    "speed": {
      "walk": "30 ft."
    },
    "strength": 17,
    "dexterity": 10,
    "constitution": 15,
    "intelligence": 10,
    "wisdom": 11,
    "charisma": 8,
    "proficiencies": [
      {
        "value": 2,
        "proficiency": {
          "index": "skill-perception",
          "name": "Skill: Perception",
          "url": "/api/proficiencies/skill-perception"
        }
      }
    ],
    "damage_vulnerabilities": [],
    "damage_resistances": [],
    "damage_immunities": [
      "bludgeoning, piercing, and slashing damage from nonmagical weapons that aren't silvered"
    ],
    "condition_immunities": [],
    "senses": {
      "passive_perception": 12
    },
    "languages": "Common",
    "challenge_rating": 4,
    "xp": 1100,
    "special_abilities": [
      {
        "name": "Shapechanger",
        "desc": "The wereboar can use its action to polymorph into a boar-humanoid hybrid or into a boar, or back into its true form, which is humanoid. Its statistics, other than its AC, are the same in each form. Any equipment it is wearing or carrying isn't transformed. It reverts to its true form if it dies."
      },
      {
        "name": "Charge (Boar or Hybrid Form Only)",
        "desc": "If the wereboar moves at least 15 feet straight toward a target and then hits it with its tusks on the same turn, the target takes an extra 7 (2d6) slashing damage. If the target is a creature, it must succeed on a DC 13 Strength saving throw or be knocked prone."
      },
      {
        "name": "Relentless",
        "desc": "If the wereboar takes 14 damage or less that would reduce it to 0 hit points, it is reduced to 1 hit point instead.",
        "usage": {
          "type": "recharge after rest",
          "rest_types": [
            "short",
            "long"
          ]
        }
      }
    ],
    "actions": [
      {
        "name": "Multiattack",
        "multiattack_type": "action_options",
        "desc": "The wereboar makes two attacks, only one of which can be with its tusks.",
        "action_options": {
          "choose": 1,
          "type": "action",
          "from": {
            "option_set_type": "options_array",
            "options": [
              {
                "option_type": "action",
                "action_name": "Maul",
                "count": 2,
                "type": "melee"
              },
              {
                "option_type": "multiple",
                "items": [
                  {
                    "option_type": "action",
                    "action_name": "Maul",
                    "count": 1,
                    "type": "melee"
                  },
                  {
                    "option_type": "action",
                    "action_name": "Tusks",
                    "count": 1,
                    "type": "melee"
                  }
                ]
              }
            ]
          }
        },
        "actions": []
      },
      {
        "name": "Maul",
        "desc": "Melee Weapon Attack: +5 to hit, reach 5 ft., one target. Hit: 10 (2d6 + 3) bludgeoning damage.",
        "attack_bonus": 5,
        "damage": [
          {
            "damage_type": {
              "index": "bludgeoning",
              "name": "Bludgeoning",
              "url": "/api/damage-types/bludgeoning"
            },
            "damage_dice": "2d6+3"
          }
        ],
        "actions": []
      },
      {
        "name": "Tusks",
        "desc": "Melee Weapon Attack: +5 to hit, reach 5 ft., one target. Hit: 10 (2d6 + 3) slashing damage. If the target is a humanoid, it must succeed on a DC 12 Constitution saving throw or be cursed with wereboar lycanthropy.",
        "attack_bonus": 5,
        "damage": [
          {
            "damage_type": {
              "index": "slashing",
              "name": "Slashing",
              "url": "/api/damage-types/slashing"
            },
            "damage_dice": "2d6+3"
          }
        ],
        "actions": []
      }
    ],
    "url": "/api/monsters/wereboar-hybrid",
    "legendary_actions": []
  }
]
```
# getClassSpells
![image](https://github.com/wachtelhund/dnd_api_helper/assets/85429142/cb1f3254-9b82-4ec0-be08-8a4b16456312)
```js
{
  "count": 33,
  "results": [
    {
      "index": "bless",
      "name": "Bless",
      "url": "/api/spells/bless"
    },
    {
      "index": "command",
      "name": "Command",
      "url": "/api/spells/command"
    },
    {
      "index": "cure-wounds",
      "name": "Cure Wounds",
      "url": "/api/spells/cure-wounds"
    },
    {
      "index": "detect-evil-and-good",
      "name": "Detect Evil and Good",
      "url": "/api/spells/detect-evil-and-good"
    },
    {
      "index": "detect-magic",
      "name": "Detect Magic",
      "url": "/api/spells/detect-magic"
    },
    {
      "index": "detect-poison-and-disease",
      "name": "Detect Poison and Disease",
      "url": "/api/spells/detect-poison-and-disease"
    },
    {
      "index": "divine-favor",
      "name": "Divine Favor",
      "url": "/api/spells/divine-favor"
    },
    {
      "index": "heroism",
      "name": "Heroism",
      "url": "/api/spells/heroism"
    },
    {
      "index": "hunters-mark",
      "name": "Hunter's Mark",
      "url": "/api/spells/hunters-mark"
    },
    {
      "index": "protection-from-evil-and-good",
      "name": "Protection from Evil and Good",
      "url": "/api/spells/protection-from-evil-and-good"
    },
    {
      "index": "purify-food-and-drink",
      "name": "Purify Food and Drink",
      "url": "/api/spells/purify-food-and-drink"
    },
    {
      "index": "shield-of-faith",
      "name": "Shield of Faith",
      "url": "/api/spells/shield-of-faith"
    },
    {
      "index": "aid",
      "name": "Aid",
      "url": "/api/spells/aid"
    },
    {
      "index": "branding-smite",
      "name": "Branding Smite",
      "url": "/api/spells/branding-smite"
    },
    {
      "index": "find-steed",
      "name": "Find Steed",
      "url": "/api/spells/find-steed"
    },
    {
      "index": "lesser-restoration",
      "name": "Lesser Restoration",
      "url": "/api/spells/lesser-restoration"
    },
    {
      "index": "locate-object",
      "name": "Locate Object",
      "url": "/api/spells/locate-object"
    },
    {
      "index": "magic-weapon",
      "name": "Magic Weapon",
      "url": "/api/spells/magic-weapon"
    },
    {
      "index": "protection-from-poison",
      "name": "Protection from Poison",
      "url": "/api/spells/protection-from-poison"
    },
    {
      "index": "zone-of-truth",
      "name": "Zone of Truth",
      "url": "/api/spells/zone-of-truth"
    },
    {
      "index": "create-food-and-water",
      "name": "Create Food and Water",
      "url": "/api/spells/create-food-and-water"
    },
    {
      "index": "daylight",
      "name": "Daylight",
      "url": "/api/spells/daylight"
    },
    {
      "index": "dispel-magic",
      "name": "Dispel Magic",
      "url": "/api/spells/dispel-magic"
    },
    {
      "index": "magic-circle",
      "name": "Magic Circle",
      "url": "/api/spells/magic-circle"
    },
    {
      "index": "remove-curse",
      "name": "Remove Curse",
      "url": "/api/spells/remove-curse"
    },
    {
      "index": "revivify",
      "name": "Revivify",
      "url": "/api/spells/revivify"
    },
    {
      "index": "banishment",
      "name": "Banishment",
      "url": "/api/spells/banishment"
    },
    {
      "index": "death-ward",
      "name": "Death Ward",
      "url": "/api/spells/death-ward"
    },
    {
      "index": "guardian-of-faith",
      "name": "Guardian of Faith",
      "url": "/api/spells/guardian-of-faith"
    },
    {
      "index": "locate-creature",
      "name": "Locate Creature",
      "url": "/api/spells/locate-creature"
    },
    {
      "index": "dispel-evil-and-good",
      "name": "Dispel Evil and Good",
      "url": "/api/spells/dispel-evil-and-good"
    },
    {
      "index": "geas",
      "name": "Geas",
      "url": "/api/spells/geas"
    },
    {
      "index": "raise-dead",
      "name": "Raise Dead",
      "url": "/api/spells/raise-dead"
    }
  ]
}
```




