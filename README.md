# Coffee Machine ☕

A command-line coffee machine simulator written in Python. Order a drink, insert coins, and the machine checks its ingredients, takes payment and gives change.

## Features

- Three drinks: espresso, latte and cappuccino
- Checks for enough ingredients before taking payment
- Accepts quarters, dimes, nickels and pennies
- Calculates change
- Reports remaining ingredients and money earned

## Menu

| Drink | Water | Milk | Coffee | Price |
|---|---|---|---|---|
| Espresso | 50 ml | – | 18 g | $2.50 |
| Latte | 100 ml | 150 ml | 21 g | $3.00 |
| Cappuccino | 150 ml | 100 ml | 25 g | $3.50 |

The machine starts with 400 ml of water, 300 ml of milk and 200 g of coffee.

## How to run

You need Python 3.8 or newer. There is nothing else to install.

```bash
git clone https://github.com/beyzabegum/coffee_machine.git
cd coffee_machine
python3 coffe_project.py
```

## Commands

| Type | What it does |
|---|---|
| `espresso`, `latte` or `cappuccino` | Orders a drink |
| `report` | Shows ingredients and money |
| `off` or `exit` | Stops the program |

## Example

```text
What would you like? (espresso/latte/cappuccino) latte
Please insert coins.
How many quarters? (0.25 each) 14
How many dimes? (0.10 each) 0
How many nickels? (0.05 each)0
How many pennies? (0.01 each)0
Total money inserted: $ 3.5
Here is $0.5 dollars in change.
Preparing your latte...
Your latte is ready. Enjoy!
```

## What I practiced

Functions, loops, dictionaries, conditionals and user input.
