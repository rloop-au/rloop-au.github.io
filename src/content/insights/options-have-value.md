---
title: "Options Have Value"
description: "Some decisions are best made later. Keeping a choice open costs something, like carrying a hedge, and it is often worth paying. Real options for leaders, from Commitment to the dependency network."
pubDate: 2026-12-14
image: "/images/carrying-a-hedge.svg"
showLeadImage: false
---

> Some decisions are best made later. Keeping a choice open costs something, like carrying a hedge, and it's often worth paying.

In [What Is It Worth to Know?](/insights/what-is-it-worth-to-know), learning first was worth $1.3m more than committing to a $3.0m build straight away. We described it as buying information. There's another way to see the same number, and it leads somewhere useful.

Spending four weeks learning before you build gives you the **right, but not the obligation**, to build. If the slice shows the build will work, you go ahead. If it shows it won't, you walk away and lose only what the slice cost. That right is an option, and in that example it was worth $1.3m.

## Real options

Financial options are contracts. You pay a small fee now for the right to buy or sell something later at an agreed price. If the price moves your way, you use the right. If not, you let it lapse and lose only the fee.

Economists noticed that much of what organisations do works the same way. A pilot, a prototype, a design that can switch suppliers, a team member who has learned a second skill: each one keeps a choice open. Stewart Myers described a firm's future investment opportunities as options in 1977. Dixit and Pindyck later showed why waiting can be valuable whenever an investment is hard to reverse and the future is uncertain.

Chris Matts and Olav Maassen brought the idea into software delivery and agile practice. In their graphic novel *Commitment*, written with the artist Chris Geary, they boil it down to three rules:

1. **Options have value.**
2. **Options expire.**
3. **Never commit early unless you know why.**

## Options have value

An option is worth most when two things are true: you're genuinely uncertain, and the decision is hard to undo. If you already know the answer, keeping the choice open adds nothing. If the decision is easy to reverse, it's already an option, so commit and change your mind later if you need to.

The $3.0m build met both conditions. Even odds is real uncertainty, and you can't get $3.0m back once it's spent. That's why the option was worth so much.

Matts and Maassen make a further point. Many commitments in organisations are emotional rather than real. A plan feels fixed because it was announced, not because it can't be changed. Part of the work is helping people see that they have more options than they think.

## Options expire

Financial options expire on a date written in the contract. Real options expire when circumstances change. The supplier fills its order book. The market window closes. The person who could have learned the skill is now fully committed elsewhere.

So the question isn't only "when must we decide?" It's "which options are we about to lose, and is any of them worth keeping?"

## The last responsible moment

Agile and lean teams have a name for the timing question: the last responsible moment. Mary and Tom Poppendieck describe it as the point at which failing to decide removes an important alternative. Before it, deciding throws away information you'd have had for nothing. After it, not deciding is itself a decision.

The idea has drawn fair criticism. Matts and Maassen point out that there isn't one last responsible moment but many. Each option has its own expiry, and the choices fall away one at a time. Wait for the very last one, and you've only one route left, with no room if it fails. Rebecca Wirfs-Brock prefers to aim for the *most* responsible moment, because the last one is hard to see coming.

Reinertsen puts the same idea in economic terms: every decision has its best economic timing. What sets that timing is how the cost of delay behaves over time, and [that isn't the same for every decision](/insights/what-is-it-worth-to-know#not-every-delay-costs-the-same).

## Carry them like a hedge

Keeping an option open costs something, which Matts and Maassen call its premium. In finance, a hedge is the same idea: you pay to limit the damage if things go wrong, and you accept that most of the time you won't need it.

Go back to the dependency network. In [Shockwaves](/insights/shockwaves), a delay at a busy platform team travelled to most of the teams around it. A priority initiative waiting on that platform carries that exposure.

Here's an illustrative hedge. The initiative depends on an integration from a busy platform team. You judge a 30% chance that the platform slips by six weeks. Delay costs the initiative $100k a week.

- **Without a hedge:** a 30% chance of six weeks' delay, which is 0.3 × $600k = **$180k** in expected cost.
- **With a hedge:** you spend $40k designing a fallback that the team can build itself. If the platform slips, the fallback limits the delay to one week. Expected cost: $40k + 0.3 × $100k = **$70k**.

![Carrying a hedge (illustrative): without a hedge, a 30% chance of a six-week slip at $100k a week is an expected cost of $180k. With a $40k fallback that limits any slip to one week, the expected cost is $70k.](/images/carrying-a-hedge.svg)

The hedge is worth $110k, even though 70% of the time you never use it.

That last point is where organisations go wrong. An unused fallback looks like waste. The design work was done, and nothing was built from it. But a hedge isn't judged by whether you used it. It's judged by whether it was worth carrying, given what you knew when you bought it. Fire insurance isn't wasted in a year when the house doesn't burn.

The hedge expires too. If the fallback needs four weeks of design before the work is due, and you haven't started by then, the option is gone. Write that date down.

## Options in the network

Seen this way, the teams in [When the Network Talks Back](/insights/when-the-network-talks-back) were buying options.

The dependent team's upskilling and cross-skilling were options against its exposure to other teams' queues. Each new skill costs time to build, and it pays off only when the team that usually helps is busy. Most weeks you might not need it. In the weeks you do, it keeps the work moving.

A busy platform team keeping some capacity in reserve is carrying a hedge for everyone two steps away. That reserve is the first thing a tight budget cuts, because on a normal day it looks idle.

## Never commit early unless you know why

Sometimes committing early is right. There are good reasons:

- **The option costs more to keep than it's worth.** In *What Is It Worth to Know?*, waiting stopped paying above about 88% confidence. Past that point, commit.
- **Committing unlocks something.** Other teams may need a firm decision before they can start, and that has value too.
- **The option is about to expire,** and the choice still on the table is the one you'd pick anyway.

The rule doesn't say never commit. It says know why you're committing. "We need to look decisive" isn't a reason. Matts and Maassen observe that people often prefer a wrong answer to an uncertain one, and that preference is what makes early commitment so tempting.

## Try it yourself

Before your next large commitment, take each option still open and ask:

1. **What's it worth?** How uncertain are we, and how hard is this decision to undo?
2. **What does it cost to keep?** The premium: time, money, people.
3. **When does it expire?** The date, or the condition, after which it's gone.
4. **Why commit now?** If you can't answer, keep the option.

## Limits

Real options aren't priced like financial ones. There's no market for them, and the numbers are estimates. The calculation here uses two or three outcomes. Real ones are ranges. Keeping too many options open has a cost of its own: attention split across too many choices, and decisions that never get made. The point isn't to keep every option. It's to choose which ones to carry, and why.

## References

Dixit, A. K., & Pindyck, R. S. (1994). *Investment under uncertainty*. Princeton University Press.

Hastie, S. (2012, April 5). [Commitment: Writing a graphic novel explaining real options](https://www.infoq.com/articles/commitment-matts-maassen-interview/) [Interview with Chris Matts and Olav Maassen]. InfoQ.

Maassen, O., Matts, C., & Geary, C. (2013). *Commitment: Novel about managing project risk*. Hathaway te Brake Publications.

Matts, C., & Maassen, O. (2007). ["Real options" underlie agile practices](https://www.infoq.com/articles/real-options-enhance-agility). InfoQ.

Myers, S. C. (1977). Determinants of corporate borrowing. *Journal of Financial Economics*, 5(2), 147–175.

Poppendieck, M., & Poppendieck, T. (2003). *Lean software development: An agile toolkit*. Addison-Wesley.

Reinertsen, D. G. (2009). *The principles of product development flow: Second generation lean product development*. Celeritas Publishing.

Wirfs-Brock, R. (2011, January 18). [Agile architecture myths #2: Architecture decisions should be made at the last responsible moment](https://wirfs-brock.com/blog/2011/01/18/agile-architecture-myths-2-architecture-decisions-should-be-made-at-the-last-responsible-moment). *The Responsible Designer*.
