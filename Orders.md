Obedbot understands orders from Jedlo Pod Nos, Veglife, Spaghetti Leviathan and Billa.
To order a meal mention `@obedbot` in a public message in channel `#obedy` on Slack using codes explained in this document.

To edit an order, edit the Slack message. To delete an order, delete the Slack message.

#### Table of Contents
* [Jedlo Pod Nos](#jedlo-pod-nos)
* [Veglife](#veglife)
* [Spaghetti Leviathan](#spaghetti-leviathan)
* [Billa](#billa)

# Jedlo Pod Nos
See daily menu at http://jedlopodnos.sk/

Orders close at 9:20.

Format your order in the following way: `[MEAL]+[ADDITIONAL_OPTION]`

Where `[MEAL]` is a number 1-8 designating which menu you want.
Following table displays codes for all additional options assuming the user chose the 1st meal.

| Additional option | 📝  |
| --- | --- |
| Sou**p** of the day (**p**olievka) | `1+p` |
| Chocolate bar (**k**eksík) | `1+k` |
| Cabbage **s**alad (**š**alát) | `1+s` |

Example order `@obedbot 2+k`

# Veglife
See daily menu at http://www.veglife.sk/sk/menu-2/

Orders close at 9:50.

The orders are formatted like this: `veg[MEAL][ADDITIONAL_OPTION?]`

Again, `[MEAL]` identifies the daily menu. Additional option is optional.

| Additional option | 📝  |
| --- | --- |
| Sou**p** of the day (**p**olievka) | `veg2p` |
| **S**alad of the day (**š**alát) | `veg2s` |

Example order `@obedbot veg3p`

# Spaghetti Leviathan
See menu at http://leviathan.sk/bratislava/menu.html

This menu does not change day-to-day.

Orders close at 10:50.

We order meals in following format: `[TOPPING][WEIGHT][PASTA_TYPE?]+[SNACK?]`

Weight is either `300`, `400`, `450`, `600` or `800` grams. Note that not all meals are available in all grammages.

| Pasta types | 📝  |
| --- | --- |
| **S**paghetti | `s` |
| **P**enne | `p` |
| Wholemeal spaghetti (**c**elozrnné)| `c` |
| Gluten-free spaghetti (**b**ezlepkové)| `b` |

When you don't specify pasta type, it defaults to `spaghetti`.

| Snacks | 📝  |
| --- | --- |
| Sou**p** of the day (**p**olievka) | `p` |
| **T**iramisu | `t` |

Following table shows orders assuming the user chose 600g of spaghetti without tiramisu/soup. This is the canonical master list which should unambiguously map Vacuum abbreviations to Leviathan menu.

| 🍝  | 📝  |
| --- | --- |
| Pasta of the day<sup>1</sup> (**d**ennej **p**onuky) | `dp600` |
| **B**olognese | `b600` |
| **L**eviathan | `l600` |
| **C**arbonara | `c600` |
| **A**rrabiata | `a600` |
| **V**egetariana | `v600` |
| **R**icotta | `r600` |
| Pesto **s**iciliana | `s600` |
| **P**apavero | `p600` |
| **A**glio, **o**lio e peperoncino | `ao600` |
| di **N**oce | `n600` |
| **P**esto **R**osso | `pr600` |
| **F**rutti di Bosco<sup>2</sup> | `f600` |
| dalla **G**enovese | `g600` |

<sup>1</sup> usually broccoli

<sup>2</sup> instant diabetes

Example orders `@obedbot l600+t`, `@obedbot a600p+t`

# Billa

Last but not least, you can always order some food from Billa. Write `nakup` (buy) following your order.

Orders close shortly before lunch time.

Billa usually offers a small selection of cooked meat, but it differs from day to day. You may, however, order whatever you wish.

| 🍗  | 📝  |
| --- | --- |
| Chicken legs | `kura` |
| Sausage | `klobása` |
| Meatloaf | `sekaná` |

Example orders `@obedbot nakup kura salat balkansky syr`, `@obedbot nakup kuracie maso + ryza alebo zemiaky + zeleninovy salat bez syra + nejake ovocie`