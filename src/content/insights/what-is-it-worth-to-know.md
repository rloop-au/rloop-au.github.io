---
title: "What Is It Worth to Know?"
description: "Information is bought with time as well as money. Putting Hubbard's value of information together with cost of delay shows when it pays to learn before you commit, and when it doesn't."
pubDate: 2026-12-14
image: "/images/value-of-learning-first.svg"
showLeadImage: false
---

> Information is bought with time as well as money. Cost of delay tells you what the time costs.

[Did It Help?](/insights/did-it-help) ended on a question it left open. When a result is unclear, is more evidence worth buying? Another round of samples costs little. Keeping the arrangement running for another quarter costs the extra waiting it causes. "Weigh those, and choose" is good advice, but it doesn't say how.

Two ideas answer it, and they're usually taught separately.

Douglas Hubbard's is the **value of information**. Information is worth something only if it can change a decision, and what it's worth is the expected cost of being wrong that it removes.

Don Reinertsen's is the **cost of delay**. Time has a price, and it's usually the number that matters most in product development, so put a figure on it rather than leaving it as a feeling.

Put them together and you get a question every leader faces before a large commitment. Learning takes time, and time costs money. So is it worth waiting to know more?

## A worked example

The figures below are illustrative arithmetic, not a client result.

A build costs $3.0m. If it works, it returns $8.0m in present value. If it doesn't, it returns nothing. Your honest estimate is even odds. Every week of delay costs $100k of that return.

You have two options:

| Option | Expected value |
| --- | --- |
| Commit now | 0.5 × $8.0m − $3.0m = **$1.0m** |
| Spend four weeks learning whether it works, then build only if it does | 0.5 × ($8.0m − $0.4m − $3.0m) = **$2.3m** |

*Illustrative figures.*

Learning first is worth $1.3m more. A thin slice of working product that answers the question in four weeks for $150k is well worth buying.

## Where the $1.3m comes from

Break it into two parts, because each comes from one of the two ideas.

**The information is worth $1.5m.** If you commit now, in half the cases the build doesn't work and you lose $3.0m. That's an expected loss of $1.5m from being wrong. Knowing the answer first removes it. This is Hubbard's expected opportunity loss: the most any information about this question could be worth.

**The time costs $0.2m.** Four weeks of delay costs $0.4m, but you only pay it when the build works, because when it doesn't, you don't build. Half the time, $0.4m, is $0.2m.

$1.5m worth of information, less $0.2m of delay, gives $1.3m.

## Delay costs you when you're right

That split shows something easy to miss. The value of information comes from the cases where you'd have been wrong. The cost of delay falls on the cases where you'd have been right.

So the more confident you already are, the less the information is worth and the more the waiting costs. Hold everything else the same and change only your confidence that the build will work:

| Confidence it works | What the information is worth | What four weeks of delay costs | Learning first is worth |
| --- | --- | --- | --- |
| 50% | $1.5m | $0.2m | **$1.3m** |
| 80% | $0.6m | $0.32m | **$0.28m** |
| 90% | $0.3m | $0.36m | **−$0.06m** |

*Illustrative figures.*

![What learning first is worth (illustrative): with four weeks of learning and $100k a week of delay, the value of learning first falls from $1.3m at 50% confidence to zero at about 88%, and below zero beyond it.](/images/value-of-learning-first.svg)

At 90% confidence, waiting to learn loses money. In this example, the crossover sits at about 88%. Below that, learn first. Above it, commit and learn as you go.

That's a useful thing to know before a funding meeting. Confidence isn't only an opinion: it decides whether a test is worth its delay.

## Most tests aren't conclusive

A four-week slice rarely gives a clean yes or no. Suppose it points the right way 80% of the time.

A positive result lifts your confidence from 50% to 80%, and building is clearly worth it. A negative result drops it to 20%, and you don't build. Work it through with the four weeks of delay, and learning first is now worth about $0.54m rather than $1.3m.

That's less than half the value of a perfect answer, but still well above the $150k the slice costs. A less conclusive test is worth less. A test that can't change the decision is worth nothing.

## How long can learning take?

Time cuts the other way too. At even odds, every extra week of learning costs $50k in expectation. That's $100k a week, paid only in the half of cases where the build works. The information is worth $1.5m. So in this example, learning that takes longer than about 30 weeks costs more than it's worth, and you're better off committing now.

The question "how long should we spend on discovery?" has an answer. It depends on what you'd learn, how sure you already are, and what a week costs.

## Back to the unclear result

In *Did It Help?*, an unclear result left the team at about 60% confidence that the cyber arrangement was working. Whether another quarter of evidence is worth it is the same calculation with different nouns:

- **The value of information** is the expected cost of being wrong about the arrangement: keeping a change that isn't helping, or abandoning one that is.
- **The cost of delay** is what another quarter of extra waiting on other work costs, paid while you find out.

You don't need precise figures to see which way that leans. Rough ranges, honestly estimated, are usually enough to show whether learning more is worth it.

## Not every delay costs the same

The example assumed every week of delay costs the same $100k. That's one shape, and a common one, but decisions aren't all modelled the same way. The cost of delay is a curve over time, and its shape decides when a decision should be made. Black Swan Farming describes four common shapes:

| Shape | How delay costs you | What it means for learning first |
| --- | --- | --- |
| **Steady** | Benefits last a long time and delay doesn't reduce the peak, so each week late costs about the same | The trade in this post: learning costs a predictable amount each week |
| **Fixed date** | Almost nothing until the last date you can start, then the whole value is at risk | Learning before that date is nearly free. After it, waiting can cost everything |
| **Short window** | Benefits peak and fade quickly, so each week late eats into a peak you can't recover | Delay is expensive from the start. Learn fast, or not at all |
| **First-mover** | Benefits last, but being late lowers the peak permanently, for example when a competitor gets there first | A week late costs more than a week of benefits. You're weighing learning against a lasting loss |

Take the fixed date. Same $3.0m build, same even odds of $8.0m, but now the return depends on meeting a fixed date, such as a regulatory change. The build takes 20 weeks, and the date is 26 weeks away.

- **Commit now:** still $1.0m.
- **Learn for four weeks first:** you still make the date, so the delay costs nothing. 0.5 × ($8.0m − $3.0m) = **$2.5m**. Learning is worth the full $1.5m of information.
- **Learn for eight weeks first:** you miss the date. If the build works, it's now worth nothing, so you'd never build it. **$0**.

*Illustrative figures.*

Week six is the last responsible moment. Before it, waiting is almost free. After it, waiting costs everything.

Same build, same odds, same information, but a different shape of delay, and the right timing changes completely. So the first question about any decision isn't "what does a week cost?" It's "what shape is the cost of delay?"

## Where the numbers come from

Two inputs carry this calculation, and both need to be stated openly:

- **Cost of delay** comes from the value case, agreed with the business owner and finance. It's not a figure the delivery team invents.
- **Confidence** is a calibrated estimate, written down before the evidence arrives. As in [A Problem Well Put](/insights/a-problem-well-put), writing it down first is what stops it bending to fit the result.

An uncertain estimate stated openly is more useful to a decision than a precise number nobody can justify.

## Limits

The example has two outcomes: the build works or it doesn't. Real returns are ranges, and the fuller version simulates them rather than multiplying two numbers. Cost of delay isn't always steady, as the shapes above show, and real shapes are rarely as clean as these four. And the calculation doesn't know your appetite for risk. It's an aid to judgement, not a replacement for it.

We'll set out the full calculation, including inconclusive tests and ranges of outcomes, in a later post.

## References

Black Swan Farming. (n.d.). [Urgency profiles](https://blackswanfarming.com/urgency-profiles/).

Hubbard, D. W. (2014). *How to measure anything: Finding the value of intangibles in business* (3rd ed.). Wiley.

Reinertsen, D. G. (2009). *The principles of product development flow: Second generation lean product development*. Celeritas Publishing.
