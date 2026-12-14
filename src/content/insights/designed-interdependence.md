---
title: "Designed Interdependence"
description: "Some dependencies should be removed. Others should be designed in. Using Covey's maturity continuum to tell dependence from interdependence, and the design moves that turn one into the other."
pubDate: 2026-12-15
image: "/images/designed-interdependence.svg"
showLeadImage: true
---

> Some dependencies should be removed. Others should be designed in. The skill is telling them apart.

In [Did It Help?](/insights/did-it-help), we drew the network again after the cyber team put dedicated people with the priority initiatives. The arrows from those teams to cyber had thinned. It looked as if the dependency had gone.

It hadn't. The priority teams still needed cyber expertise. What changed was how they got it. Instead of joining a queue, they worked alongside people who sat with them. The dependency hadn't been removed. It had been designed in.

This chapter is about that difference, and how to choose between the two.

## Dependence, independence, interdependence

In *The 7 Habits of Highly Effective People*, Stephen Covey describes a maturity continuum with three stages:

- **Dependence:** *you* take care of it. I need you to act before I can get what I want, and if you don't, I wait.
- **Independence:** *I* can do it. I get what I want through my own effort.
- **Interdependence:** *we* can do it. Capable people choose to combine their efforts and achieve more together than either could alone.

Covey wrote about people, but the continuum fits teams well, and it's the definition we use in this book. **Interdependence is capable teams choosing to combine their efforts.** It isn't one team waiting on another.

Two of Covey's points matter here.

First, interdependence is a step beyond independence, not a step back towards dependence. Covey argued that modern culture overvalues independence, and organisations do the same. Once a dependency map is on the wall, the reflex is to reduce dependencies, as if every team should be able to deliver alone. That would mean putting a full copy of cyber architecture, finance, integration and infrastructure in every team. It's neither possible nor sensible. Some specialisation is worth having.

Second, only the independent can choose interdependence. A team that can't do its own part isn't collaborating. It's dependent, however the relationship is labelled. Interdependence works when each side brings something real and chooses to work with the other.

## Reading the map with Covey

Seen this way, the arrows on a dependency map aren't all the same thing.

Most arrows on a quarterly board are **dependence**: one team raises a request, then waits in another team's queue. Coordination by default.

**Designed interdependence** is a dependency that capable teams have chosen to meet together, in a way they planned. The cyber team's change was exactly that. The priority teams knew what they needed, and the cyber people knew how to provide it. They chose to work alongside each other rather than pass tickets between them.

So the aim isn't to remove every arrow. It's to turn dependence into either independence or interdependence, whichever suits the work, so that needing another team no longer means waiting for it.

## Why dependence waits

Malone and Crowston define coordination as managing dependencies between activities. Every dependency gets coordinated somehow. The choice is whether that's done by design or by default.

James Thompson's *Organizations in Action* (1967) explains why the default so often fails. He distinguished three kinds of interdependence, each harder to coordinate than the last:

- **Pooled:** teams draw on a shared resource, such as the same platform or the same specialists' time. It can be coordinated through **standards**.
- **Sequential:** one team's output is another's input, such as an integration that has to be finished before a release. It needs a **plan**.
- **Reciprocal:** work goes back and forth, such as a product team and a cyber architect shaping a design together. It needs **mutual adjustment**: people talking as the work unfolds.

A ticket queue is coordination designed for sequential work. But a security design review is rarely one handoff. Questions go one way, answers come back, the design changes, more questions follow. Run reciprocal work through a queue, and each round waits in the queue again. Work that needs four rounds waits four times.

That's our reading of the pattern, not a measured result. In Covey's terms, it's reciprocal work forced into dependence. Embedding the cyber people turned it into interdependence: coordination that matched the work.

## The design moves

Jay Galbraith, writing in 1974, gave organisations two broad responses to uncertain work. **Reduce the need to coordinate**, through slack resources or self-contained tasks. Or **increase the capacity to coordinate**, through information systems or lateral relations, such as people working directly across boundaries.

Put Covey, Thompson and Galbraith together, and each design move becomes a step along the continuum. As in [Options Have Value](/insights/options-have-value), each has a premium.

| Move | Where it takes you | Suits | What it costs |
| --- | --- | --- | --- |
| **Remove:** bring the capability into the team | Dependence → independence | Needs that come up often, with skills a team can reasonably learn | Time to build skills or hire. Some depth may be lost |
| **Enable:** specialists teach the team | Dependence → independence | Building a team's own capability, the precondition for interdependence | The specialists' time, for a period |
| **Embed:** people work together for a period | Dependence → interdependence | Reciprocal work that is high priority and uncertain | The specialists are unavailable to everyone else |
| **Standardise:** a service teams use themselves | Dependence → interdependence through an agreed interface | Pooled needs that are common and predictable | Building and running the service |
| **Plan:** schedule the handoff in advance | Dependence, made predictable | Sequential needs whose timing is known | Planning effort. Brittle if timing slips |
| **Buffer:** spare capacity at the busy team | Dependence, made less costly | Needs you can't predict | Capacity that looks idle on a normal day |

The two teams in [When the Network Talks Back](/insights/when-the-network-talks-back) were moving along the continuum from opposite ends. The cyber team chose **embedding**: interdependence for reciprocal, high-priority work. The dependent team looked at **removing** its reliance on others through upskilling, cross-skilling and hiring: a step from dependence towards independence. That step is also what makes future interdependence possible, because a capable team is a better partner than a waiting one.

Matthew Skelton and Manuel Pais's *Team Topologies* describes three of these as ways teams interact: **collaboration** (embed), **X-as-a-Service** (standardise) and **facilitating** (enable). It adds that collaboration should be temporary, and that teams move between modes as the work changes.

## Designs change over time

Covey's continuum is a path, and so is good design.

Embedding cyber people with the priority teams is expensive to keep up. Remember the side effect in *Did It Help?*: everyone else waited longer. But it can lead somewhere. While they're embedded, the cyber people learn which checks come up again and again. Those can become a standard service. They can teach what can be taught, so the priority teams become more capable themselves. What remains is genuinely reciprocal design work, where two capable teams working together is worth the cost.

Enable, embed, then standardise. Each step moves teams away from dependence, and frees specialists for the work only they can do.

## What the map should show

Designed interdependence usually thins the arrows on the map. That's a side effect, not the goal. In *Did It Help?*, fewer arrows only meant something because the wait on priority work also fell.

There's a further reason to care. Melvin Conway observed in 1968 that the systems an organisation builds tend to mirror how its people communicate. How teams depend on one another shapes what they build, not just the schedule.

## Try it yourself

Take the 20 most important dependencies on your planning board. For each one, note:

1. **Where is it on the continuum?** Dependence (a team waits), independence (a team could do it itself), or interdependence (capable teams work together by design).
2. **What kind of work is it?** Pooled, sequential or reciprocal.
3. **How often does the need come up?** Once a quarter, or every week?
4. **Does the coordination match the work?** Look for reciprocal work handled as a handoff, and frequent needs handled as one-off requests.

The mismatches are where to start. Take them back to the teams on both ends of each arrow: interdependence is a choice, and both teams have to make it. Then frame the change as a test, as in [A Problem Well Put](/insights/a-problem-well-put).

## Limits

Covey's continuum describes personal effectiveness. Applying it to teams is our extension, and it works as a way of seeing, not as a measurement. Classifying a dependency is a judgement, and the same dependency can be sequential for one piece of work and reciprocal for another. Every design move takes time to set up, and some, like hiring, take longer than a quarter.

## References

Conway, M. E. (1968). How do committees invent? *Datamation*, 14(4), 28–31.

Covey, S. R. (1989). *The 7 habits of highly effective people: Restoring the character ethic*. Simon & Schuster.

Galbraith, J. R. (1974). [Organization design: An information processing view](https://doi.org/10.1287/inte.4.3.28). *Interfaces*, 4(3), 28–36.

Malone, T. W., & Crowston, K. (1994). [The interdisciplinary study of coordination](https://doi.org/10.1145/174666.174668). *ACM Computing Surveys*, 26(1), 87–119.

Skelton, M., & Pais, M. (2019). *Team topologies: Organizing business and technology teams for fast flow*. IT Revolution.

Thompson, J. D. (1967). *Organizations in action: Social science bases of administrative theory*. McGraw-Hill.
