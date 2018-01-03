![](https://www.prismcasino.com/wp-content/uploads/2013/04/cover5.jpg)
# Introduction
I recently became interested in casino games and wanted to see if there were ways to beat the system. One of the strategies I explored is something I call the "simple 6/8 system" for craps.

By the way, I don't advocate gambling, nor do I think my findings are completely accurate. I wrote the simulation code in about an hour, so take it with a grain of salt.

# "Simple 6/8" explained
The system works as follows:
* After the button is placed, if there are no bets on 6 and 8, place 1 unit ($6) on both numbers.
* If either 6 or 8 are rolled, collect your winnings and increase the bet on the winning number by $2.
* Repeat this until you lose your bets on 6 and 8.

# Rationalizing the system
It felt like the system would work because it capitalizes on winning streaks. At the same time, the amount of potential loss seems small.

# Results
House always wins, I suppose. I recorded 2 sets of data:
* Table 1 shows your bankroll after a thousand rolls. Each line is a single game of 1000 rolls, starting with 100 dollars. The simulation was ran 2000 times.
* Table 2 shows the distribution of how many rolls is takes until a starting bankroll of $100 comes to zero.

Table 1: 6/8 strategy after 1000 rolls, ran 2000 times.
![](https://github.com/aaroncvega123/GamblingSimulations/blob/master/MoneyAfter1000Rolls.png?raw=true)

Table 2: Distribution of how many rolls it takes to lose bankroll.
![](https://github.com/aaroncvega123/GamblingSimulations/blob/master/LossDistribution.png?raw=true)

# Conclusion
As we can see from Table 2, by playing 2000 games with a starting bankroll of $100, with each game consisting of 1000 rolls, we are likely to lose everything between 0 and 200 rolls. Although Table 1 is an almost unreadable mess, it illustrates how a player is more likely to lose their bankroll than make a profit. Altogether, this strategy doesn't work in the long run.

# Reference files
68StrategySimulation.py