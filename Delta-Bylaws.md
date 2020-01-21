This page documents the policies, bylaws, etc of [[Delta]].

= Tax code =

Delta needs to earn enough in tax to pay for the daily upkeep of its plots.

The options for this are a liquidity tax (or "demurrage charge"), which can be a percent or a lump-sum, and a plot tax.

== Types and floors ==

Citizens are removed from town if they fail to pay the liquidity tax, so we should set that to a percentage so that no-one will ever be kicked due to inability to pay.  Even if we decide not to use a liquidity tax, we should never let this be 0%, since we'd be missing out on a major source of revenue that would have very little impact on the citizenry.  Additionally, liquidity taxes are known to increase monetary velocity and encourage investment.  So, the floor for the liquidity tax must be 1%.

Plot taxes should be at least $1, in order to cover the cost of their upkeep.  This works well for privately-owned plots, but publicly-owned plots cannot benefit from a plot-tax, and must instead come out of the town bank.

== Shared upkeep ==

The cost of public plots should obviously be spread evenly among the citizenry.

We could simply take the town's daily upkeep and divide it by the number of citizens, and then set a lump-sum liquidity tax,  This would guarantee that the bills are paid, but it has the downside of kicking bankrupt town members.

We could also just increase the percentage liquidity tax to cover expenses, but the problem there is we would have no idea how much money we'd be making, since liquidity can vary dramatically from day-to-day, and there are ways to completely avoid a liquidity tax by offshoring your assets.  The lack of penalties for inability to pay just increase the risk of this.

Another option, is to divide the town upkeep by the number of privately-owned plots, and use that number for a lump-sum plot tax.  This ensures the bills are paid, and it doesn't have the main disadvantage of the lump-sum liquidity tax.  It incentivizes people to own less land and to do as much as they can in as little space as possible.  This ultimately means less plots need to be bought for the town.  Additionally, if someone is unable to pay their plot tax, they are automatically evicted from their land so that someone else may move in.  This all seems good.  Performing taxes in this way is functionally [https://en.wikipedia.org/wiki/Georgism Georgist], albeit not necessarily ideologically so.

== Plot types ==

Okay, so we set the liquidity tax is set to `1%`, and the plot-tax to `(town_plots * plot_upkeep) / private_plots`.  Problem solved, right?

Well, almost.  [[Towny]] makes us set three different kinds of plot taxes:  normal, shop, and embassy.  The latter two refer to plots that have been set to `shop` or `embassy` with the `/plot set TYPE` command.

So, the question becomes:  Should `shop` and `embassy` plots pay what normal plots do?

=== Shops ===

If we set the shop plot tax higher than the default plot tax, then we will discourage the creation of shops, which is something we don't want to do.

Likewise, if we set the shop plot tax lower than the default tax, then people will be incentivized to declare *every* plot they own to be a `shop` plot, regardless of whether it will be used like one.

Given these two scenarios, the only option is to set the `shop` plot tax to be the same as the normal plot tax.

=== Embassies ===

Having an embassy tax at all discourages people from other towns from building in Delta, which is something we don't want.  However, not having one would mean that people who want to live in Delta but don't want to pay tax, can be an official resident of some other town, and just live full-time in the embassy they built in Delta, essentially for free.  This incentive exists for as long as the `embassy` tax is lower than the normal plot tax;  so the best option is to have it be the same as the normal plot tax.

== Formulae ==

* Liquidity tax: 1%
* Plot tax: `ceil(town_plots * plot_upkeep) / private_plots`
* `shop` plot tax: (same as normal plot tax)
* `embassy` plot tax: (same as normal plot tax)
