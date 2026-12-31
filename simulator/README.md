# Jamo's Season Simulator

Jamo's Ski & Board Repair is a one-person ski and snowboard tuning business in Boulder, Colorado ([jamoskiandboard.com](https://jamoskiandboard.com/)). This simulator runs a whole season (November to April) one day at a time, with customers showing up at random. It shows how each business choice changes orders, profit, and whether gear still comes back on time.

**Main question:** How can Jamo's grow demand to the sweet spot: as busy and profitable as possible, while getting at least 95% of gear back on time?

The simulator was built as a class project (MBAX 6410, Project 2). It lives in this folder so it doesn't affect the business website.

## How to open it
- **Online:** [jamoskiandboard.com/simulator/Jamos_Season_Simulator.html](https://jamoskiandboard.com/simulator/Jamos_Season_Simulator.html)
- **Offline:** download `Jamos_Season_Simulator.html` and double-click it. It runs in any browser with no installs and no internet.

## Settings (they start at today's values)
1. Marketing spend ($0 today, capped at $100 a month)
2. Weekend rush fee, Friday to Sunday ($0 today)
3. Repeat customer discount (0% today)
4. Season Pass price ($100 today)
5. Hours Jameson can tune per week (25 today)
6. Snowstorms this winter (typical: about 18 storm days)
7. Turnaround promise (3 days today)

The Pricing page also sets the price of each service (tune $30, P-Tex $20, epoxy $20, pickup $15 in the 2025-26 season). Reset all puts every setting and price back to today's values.

## Pages
Start here, then:
1. **Run a season:** watch one season play out, with a ski rack of waiting gear
2. **300 seasons:** typical, bad and good years, plus a side-by-side compare
3. **Sweet spot:** sweep marketing spend or weekly hours to find the best tested point
4. **What-if tests:** each setting at three values, with the others at today's values or at our plan
5. **Pricing:** change the price of each service and test it
6. **Check the app:** the defaults match the real 2025-26 season, plus extreme tests
7. **Our recommendation:** the plan, run live, with its trade-off
8. **Defaults & evidence:** where every number comes from
9. **Your tries:** every run in one table, which can be saved as a .csv for Excel

Extras: falling snow (can be turned off), one-click scenarios, and Present mode (bigger text, arrow keys change pages, Esc exits).

## Our recommendation
Spend $100 a month on marketing, add a $10 weekend rush fee, raise the tune to $35 and plan on 10 hours a week, with no repeat discount and the 3-day promise kept. The Our recommendation page runs this plan live against today's settings and shows the profit, orders and on-time rate for each.

**Trade-off:** six months of marketing costs $600, and the rush fee and higher price turn some customers away. In a heavy-snow winter with only a few hours a week, on-time drops below 95%; pausing ads in that case brings it back up at the cost of some profit.

## Check against real data
With the default settings, 500 simulated seasons average about 53 orders and $2,540 of revenue, close to the real 2025-26 ledger: 53 orders, $2,535 revenue, $650 expenses and $1,885 net income. About 70% of orders (37 of 53) came from customers who had used Jamo's before, so the model uses 70% returning customers.

## Scope and limits
- The baseline uses the 2025-26 service mix. Current packages (The Ultra and Season Opener), referral and influencer discounts, wax upgrades and tips are left out.
- A Season Pass is simplified to a first tune plus 1-3 tune-only return visits.
- Profit doesn't count pay for Jameson's time. "Lost customers" means lost orders, not unique people.
- Marketing response, fee and price response, storm effects, discount and pass response, and the chance a customer leaves over a long wait are estimates, not measured data.

## Note on versions
This is the copy from the project folder. The team's final corrected version (with a queue fix) is kept in the class group's repository, so some numbers may differ slightly from the final presentation.
