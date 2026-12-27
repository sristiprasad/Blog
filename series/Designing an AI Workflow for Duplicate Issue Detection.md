# Series: Building an AI Engine: From URLs to Organised Events

One of our popular product modules on platform - call it Lambda deals with a constant stream of information. Every day, we source new bulletins on acquisitions, funding rounds, partnerships, leadership changes, product launches, and much more.

But publishing these bulletins on Lambda, at scale is not just about collecting them. It is about understanding what each bulletin is reporting, identifying the companies involved, and recognising when multiple bulletins are actually talking about the same happening.

This was a challenge in Lambda's workflow.

Our business teams had to manually read these sources, fill in their details, publish them, and group related bulletins under the right events. As their volume increased, we saw two problems. Publishing depended heavily on manual effort, and the same real-world happening could appear as multiple separate events.

The opportunity was to build a workflow that could take a source URL, understand its contents, identify the bulletin type, publish it, and connect it to an existing event or create a new one. Thats when we leveraged AI to solve this bottleneck.

Instead of manually executing every step, the idea was to let AI handle the work that required understanding and let backend systems handle the predictable operations.

This series documents how this workflow was designed, the role of different LLMs, the decisions behind the automation, and the limitations that in hindsight needed attention.

## Posts in This Series

1. <u>[The Problem, Opportunity, and Initial Concept](https://github.com/sristiprasad/Blog/blob/main/series/The%20Problem%2C%20Opportunity%2C%20and%20Initial%20Concept.md)</u> Why manual bulletin publishing and duplicate events became a problem, and the opportunity to automate the entire journey from a URL to an organised events.

2. <u>[Designing the Lambda Engine: Workflow, AI Decisions, and Automation](https://github.com/sristiprasad/Blog/blob/main/series/Designing%20the%20Lambda%20Engine%3A%20Workflow%2C%20AI%20Decisions%2C%20and%20Automation.md)</u> How the two engines work, where different Gemini models come in, how bulletins are understood, and how the system decides whether to create a new event or append a bulletin to an existing one.

3. <u>[What We Built, parts that worked, and hindsight improvements](https://github.com/sristiprasad/Blog/blob/main/series/What%20We%20Built%2C%20parts%20that%20worked%2C%20and%20hindsight%20improvements.md)</u> Understanding the completed workflow, its safeguards, the problems it addresses, and the gaps that need attention before relying on it at scale.


   