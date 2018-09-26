# Game Items
Game items are all items that are possible to acquire multiple of in one session.
## Money and Bills
Money is an item acquirable by selling cows or milk. It is spent on cows or bills, a charge of $20 required to be paid every 2 minutes. The cows will not generate milk for the time that the charge is not paid.
## Cows and Milk
Cows are items acquirable for $100 each, by clicking the "Buy cows" button. Cows can also be sold for $50 each, by clicking the "Sell cows" button. A dairy farm with a single cow is 2% likely to produce a gallon of milk every decisecond, which can be sold using the "Sell milk" or "Sell all milk" button. (These descriptions will appear when you hover over the buttons.) Multiple cows produce this much milk every decisecond, x being the number of cows and y being a random number between 0 and 1 generated every decisecond: `y - 0.98^x`
### Farm Points and Farm Levels
Farm points are experience points acquired by buying cows (+20pts per cow) or selling milk (+2pts per sell, no matter the amount sold). There are 250pts in a farm level.
### Farmers
Farmers for hire is a feature that unlocks at Farm Level 2. It can be purchased for $50 and when purchased automates milk selling and bill paying. Farmers are not a game item since they can only be hired or unemployed, not incremented.