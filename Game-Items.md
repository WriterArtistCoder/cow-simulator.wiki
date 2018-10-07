# Game Items
Game items are all items that are possible to acquire multiple of in one session.
## Money and Bills
Money is an item acquirable by selling cows or milk. It is spent on cows or bills, a charge of $20 required to be paid every 2 minutes. The cows will not generate milk for the time that the charge is not paid.
## Cows, Meadows, and Milk
Cows are items acquirable for $100 each, by clicking the "Buy cows" button. Each herd of 10 cows needs 1 meadow, which are acquirable for $20 each, by clicking the "Buy meadows" button. Cows can also be sold for $50 each, by clicking the "Sell cows" button. A dairy farm with a single cow is 2% likely to produce a gallon of milk every decisecond, which can be sold using the "Sell all milk" button. Multiple cows produce this much milk every decisecond, x being the number of cows and y being a random number between 0 and 1 generated every decisecond: `y - 0.98^x`