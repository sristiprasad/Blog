# An Opportunity We Saw, and How We Used AI to Seize It

Imagine opening a business intelligence platform and seeing three different updates about the same company expansion.

One publication reports that a company is planning to enter a new market. Another says it is exploring expansion into the same market. A third reports additional details about the plan.

At first glance, these look like three separate developments. But they are all reporting different aspects of the same underlying happening.

This creates an interesting problem for any platform that collects and organises information from multiple sources: **How do you make sure that different reports about the same happening are presented as one organised story?**

## The problem was bigger than publishing an article

Let's look at two concepts involved in organising information on such a platform:

- **Articles:** Individual pieces of information published by different sources.
- **Events:** The actual real-world developments that those articles report.

For example, if five publications report that a company is expanding into a new market, ideally, users should see one development with all five articles grouped under it.

But maintaining this relationship manually was becoming increasingly difficult.

### 1. The same development was appearing multiple times

Information about a particular development rarely arrives all at once.

One publication might report it today, another might follow up tomorrow, and a third might add more details a few days later.

When each incoming article was handled independently, there was a possibility of creating a new event instead of associating it with an existing one.

Over time, this resulted in duplicate entries across the platform.

For users, this meant cluttered search results, repetitive updates, and a less organised experience.

### 2. Processing every article required manual effort

There was another bottleneck.

Before information could be published and organised, someone from the team had to read each article, understand its context, and prepare the information needed by the platform.

As the volume of incoming information grew, so did the repetitive work.

This also created an operational dependency. The speed and scale of publishing were closely tied to how much the team could manually process.

The larger problem was becoming clear: **We needed a system that could understand incoming information and organise it with significantly less manual intervention.**

## The Opportunity: Let the System Understand Information

The opportunity wasn't just to automate one repetitive task.

It was to rethink the entire workflow.

What if a team member could simply provide a source link, and the system could understand the content, prepare it for publishing, and organise it alongside related information already available on the platform?

This could reduce repetitive work, improve consistency, and allow the platform to handle a growing volume of information without increasing manual effort at the same pace.

## The Solution: Two Connected AI Capabilities

We approached this opportunity through two connected product initiatives.

**1. Event Creation: Organising related information**

The first initiative focused on a simple question:

Does this new article describe a development that the platform already knows about?

If it did, the article could be associated with the existing event. If it described something new, a separate event could be created.

The objective was to reduce duplicate entries and make information easier to discover.

**2. News Engine: Automating information processing**

The second initiative focused on everything that happened before information was ready to be organised.

Instead of depending on someone to manually read and prepare every article, we explored how AI could understand incoming content and prepare it for the platform.

Once processed, it could feed into the event organisation workflow.

Together, these initiatives moved us closer to a larger goal: **A workflow where a source link could initiate the processing and organisation of information, with the team stepping in when human judgment was needed.**

## What made experimenting with AI interesting in a business workflow?

One of the most interesting learnings was that the problem didn't require AI at every step.

Some parts of the workflow needed interpretation and judgment. Understanding what an article was about and determining whether two reports described the same development were examples of tasks where AI could help.

Other parts were predictable and could be handled through conventional software logic.

The opportunity was to combine both approaches rather than force AI into every part of the process.

**The key learning: AI doesn't need to replace the entire human workflow. It can take on repetitive and interpretation-heavy tasks while people remain involved where

## TLDR - Visual flow diagram (<i> Conceptual illustration, not the actual technical architecture </i>)

<p>
  <img src="https://raw.githubusercontent.com/sristiprasad/Blog/main/Artifacts/IMG_7831.PNG" width="350">
</p>