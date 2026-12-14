---
title: "Shockwaves"
description: "How a delay travels through a network of teams, why the teams it reaches rarely know where it started, and where shockwaves grow."
pubDate: 2026-12-14
image: "/images/delay_ripple.gif"
showLeadImage: true
---

> How a delay travels through a network, and why the teams it reaches rarely know where it started.

Most leaders have seen it. A team misses a date, and nobody in the team can quite say why. They didn't slip. They were waiting. And the team they were waiting on was waiting too.

In [The Company Behind the Chart](/insights/the-company-behind-the-chart), we drew the dependency network behind a quarterly plan and introduced the idea of a shockwave: a delay that travels through the network to teams that look unrelated on the org chart. This chapter looks at how shockwaves move, why they're hard to see, and where they grow.

## Against the arrows

On a dependency map, each arrow points from the team that needs something to the team that has to deliver it. That's the direction a request travels.

A delay travels the other way. When the team that has to deliver slips, the team that needed its work now waits. If another team was waiting on that team, it waits too. The delay moves back along the arrows, one step at a time.

- **One step away:** the teams that depend directly on the team that slipped.
- **Two steps away:** the teams that depend on those teams.

In the illustrative network from *The Company Behind the Chart*, a simulated slip at the cyber architecture platform reached 11 of the 16 teams within two steps. Most of those teams never raised a dependency on cyber architecture at all. They felt it second-hand.

## Why nobody sees it coming

Every team reports on its own work. Each one can honestly report that it's on track, because its own tasks are moving. The delay shows up only at the joins, as "waiting on" notes that point somewhere else.

That's how a programme ends up with every workstream green while the delivery date is at risk. No report is wrong. The network just isn't in any of them.

A team two steps away experiences the shockwave as something like bad luck. It can see what it's waiting on, but not what that team is waiting on. Without the map, the cause stays out of sight, and the conversation turns to the nearest team rather than the real source.

## Exposure, not a forecast

A shockwave shows where a delay *could* reach, not where it *will*. Whether a team two steps away actually loses time depends on things the map doesn't show:

- **Timing.** Is the dependent work needed now, or in six weeks?
- **Slack.** Does the waiting team have other work it can usefully pick up?
- **The critical path.** Is the dependency on the route to the date that matters, or off to one side?

So a shockwave map is a map of exposure. It tells you where to ask questions. The teams in it tell you which of those exposures are real.

## Where shockwaves grow

Not every team passes a delay on at the same strength. Some absorb it. Some make it bigger.

Queueing theory explains the difference. As a team gets closer to fully busy, the time work waits in its queue doesn't rise in a straight line. It rises steeply, and it heads towards infinity as the team approaches 100%. Kingman showed this for a single queue in 1961, and Reinertsen made it central to thinking about product development flow.

Now put that next to the map. The teams that receive the most dependencies, such as the four platform teams carrying more than a third of them in our example, are usually the busiest teams in the organisation. They're where a small slip turns into a long wait, and they're also where the most arrows lead back from. A team that's both highly connected and fully loaded is the source of the largest shockwaves.

A team with spare capacity works the other way. A delay arrives, and the team absorbs it rather than passing it on.

## What to do with it

Seeing shockwaves suggests a handful of practical moves.

1. **Find the teams whose delays reach furthest.** Count how many teams each one reaches within two steps. That's a different list from the teams with the most incoming arrows, and it's often more useful.
2. **Check how busy those teams are.** Reach multiplied by load is where a slip costs the most. Those teams need spare capacity most, and they're usually the first to have it taken away.
3. **Protect them on purpose.** Limit how much work starts at once, hold some capacity in reserve, or put people where the most important work waits, as the cyber team did in [When the Network Talks Back](/insights/when-the-network-talks-back).
4. **Tell the teams downstream.** A team that knows it's two steps from a busy platform can plan for it: sequence its work differently, or raise the risk early instead of discovering it late.
5. **Plan the joins, not just the teams.** When several initiatives need the same team in the same weeks, a quarterly plan can schedule a shockwave before the quarter starts.

## Try it yourself

You don't need special tools for a first look. Take your dependency board and:

1. Pick the team with the most dependencies landing on it.
2. List every team waiting directly on it. That's step one.
3. List every team waiting on *those* teams. That's step two.
4. Ask the teams on your list one question: "If this team slipped by two weeks, what would happen to your work?"

The arithmetic tells you who might be exposed. The answers tell you who actually is. That's the ethnographic sandwich again: the map sits between two conversations with the people doing the work.

We'll set out the calculation behind the simulation, which reverses the arrows and counts the teams reached within a given number of steps, in a later post.

## Limits

A shockwave map assumes every dependency matters equally unless you weight it. We weight dependencies by the priority of the initiative behind them, but that's still a judgement. The map doesn't know about timing, slack or workarounds, and it can't tell you how many days anyone will lose. It shows where to look.

## References

Kingman, J. F. C. (1961). The single server queue in heavy traffic. *Mathematical Proceedings of the Cambridge Philosophical Society*, 57(4), 902–904.

Krackhardt, D., & Hanson, J. R. (1993). [Informal networks: The company behind the chart](https://hbr.org/1993/07/informal-networks-the-company-behind-the-chart). *Harvard Business Review*, 71(4), 104–111.

Ofem, B., Floyd, T. M., & Borgatti, S. P. (2012). [Social networks and organizations](https://doi.org/10.1002/9781118325513.ch6). In D. D. Caulkins & A. T. Jordan (Eds.), *A companion to organizational anthropology* (pp. 147–166). Wiley-Blackwell.

Reinertsen, D. G. (2009). *The principles of product development flow: Second generation lean product development*. Celeritas Publishing.
