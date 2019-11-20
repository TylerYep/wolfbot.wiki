# File Dependency Tree
Simplified version (some cycles exist)

#### src/
```
main.py         (const, algorithms, one_night, stats)
const.py        ()
|-- statements.py   (const)
|-- util.py         (const)
|   |-- algorithms.py   (const, statements)
|   |-- roles/          (const, statements, util)
|   |   |-- stats.py          (const, roles, statements)
|   |   |   |-- predictions.py    (const, algorithms)
|   |   |   |-- generate.py       (const, algorithms, one_night, encoder)
|   |   |   |-- encoder.py        (const, roles, statements, stats)
|   |   |   |   |-- one_night.py        (const, util, roles, encoder, voting)
|   |   |   |   |-- replay.py           (const, algorithms, encoder, prediction, stats, voting)
|   |   |   |   |-- train.py            (encoder, main)
|   |   |   |   |-- voting.py           (const, roles, statements, stats)
```
### roles/
```
player.py
```
#### roles/villager/        (player)
```
|-- drunk.py
|-- insmoniac.py (imports wolf in get_statements)
|-- mason.py
|-- robber.py (imports wolf in get_statements)
|-- seer.py
|-- troublemaker.py
|-- villager.py
```
#### roles/werewolf/         (player, villager)
```
|-- minion.py
|-- wolf.py (imports wolf in get_statements)
|   |-- center_wolf.py
|   |-- expectimax_wolf.py
|   |-- random_wolf.py
|   |-- reg_wolf.py
|   |-- rl_wolf.py
```