---
date: 2026-12-03 01:00:00 +0800
title: "What a CTO in Asia Should Do About AGI"
description: "Nobody knows when AGI arrives, but a CTO still has to plan. Six things I would do on Monday, from building for next year's model to measuring results, not pilots."
categories:
  - Strategy
tags:
  - AI
  - AGI
  - AI Strategy
  - Enterprise AI
  - Asia
  - Engineering Leadership
schema:
  - Article
  - Person
---
Some smart people think AI will do the work of an AI researcher before 2030. Some think that is hype. I do not know who is right. Nobody does.

But I still have to plan. It is part of my job, and technology is my passion. I have built and run engineering teams for many years. I co-founded a few companies, including ShopBack. I was a solutions architect at AWS and a CTO for digital natives at Microsoft Singapore. Today I run engineering globally for the cloud and AI services business of a Chinese-listed company.

So here is my question. If you work in Asia, and you cannot know when AGI arrives, what should you do on Monday?

![A CTO on a Singapore rooftop at dusk, looking at a rising sun made of circuits](/assets/images/agi-cto-hero.jpg)

## First, look at what is already true

You do not need to believe in AGI to see three things.

**Models get much better every two to six months.** Two years ago, most AI products were chat windows. Now models reason before they answer. Coding agents open files, run tests and fix their own mistakes. Models can use a computer. The jump did not come only from bigger models. It came from giving models tools, context, a harness and time to work.

![A staircase from a simple chat bubble up to an AI agent using a computer, with tools, a harness, time and documents around it](/assets/images/agi-model-pace.jpg)

**Power is now the limit, not chips.** Every serious AI infrastructure talk I am in now starts with megawatts. Singapore has very little land and power for data centres. So capacity moves to Johor, Batam, Thailand and Indonesia. Our region is part of the AI supply chain, whether we planned it or not.

![Power cables cross the strait from a crowded city to data centres and a substation on the other side](/assets/images/agi-power-limit.jpg)

**Companies are far behind the models.** Most enterprises I meet are still in pilots. They have one or two use cases in production, if any. Many are still building (or vibe-coding) an AI gateway, or piloting one, for small internal uses. The model is rarely the problem. The problem is data quality, AI literacy, access rights, process owners, procurement and trust in AI. A model that passes a PhD-level exam still cannot fix five years of bad data in a CRM.

![A rocket ready to launch on one cliff, an office buried in files, locks and queues on the other, joined by a fragile rope bridge](/assets/images/agi-companies-behind.jpg)

## Asia's role is not to build the biggest model

Almost no one in Southeast Asia will train a frontier model. That is fine. The labs in the US and China will fight that race.

Our job is different. We take these models and make them do real work. We do it in our languages, under our regulators, inside business processes the big labs do not understand.

We also live between the US and China. A company here may use a US cloud and a Chinese model in the same week. Export controls, data residency and "sovereign AI" rules are not theory for us. They decide which model a bank in Jakarta or a telco in Bangkok is allowed to use.

![Light beams from two far continents meet over Southeast Asia, where people weave them into a port, a bank, a hospital and a telco tower](/assets/images/agi-asia-between.jpg)

So the question for a CTO in Asia is not "will AGI come?" It is "when better models come, will my company be ready to use them?"

## What I would do on Monday

**1. Build for the model you will have next year.** Do not build big workarounds for the weak points of today's model. They will be gone in six months. Build the parts that last: clean data, good evaluations, context engineering (such as GoPomelo Brain), guardrails and logs. Then swap in the better model when it comes.

![A crane lifts a new AI core onto a building whose foundations are data, evaluations, context, guardrails and logs, while the old core is wheeled away](/assets/images/agi-build-foundations.jpg)

**2. Invest in the boring work.** Integration, data clean-up, access control and change management. This is where the value is stuck today. It is hard, slow work. That is why it is a moat. A team that is good at it stays useful no matter which lab wins.

**3. Keep your model choice open.** Do not tie your company to one lab or one cloud. In Asia, the rules can change faster than the models. Design so that you can move between providers, and between public and private deployment, without a rewrite. This is why I have put a lot of effort into both an AI gateway and context engineering. With them, I can switch the model and the context later.

**4. Teach people to work with agents.** The key skill now is not prompting. It is knowing how to split work into pieces, give an agent the right context, check what it gives back, and decide what stays human. Start with your engineers. Then go to sales, finance and operations. That is also why I run an AI Weekly for the whole company, not just engineers. Anyone can join online and share how they use AI, whether it worked or failed. Both are hard-earned lessons.

**5. Plan for power and place.** If you run infrastructure, ask where your compute will come from in three years, and on what power. If you buy it, ask your providers the same question. Data residency and energy are going to shape AI in this region more than benchmarks.

**6. Measure results, not pilots.** A pilot that never reaches production is a cost, not progress. Many leaders show how much their teams are doing on AI projects. Few can yet show the results of AI. Pick a few use cases with a clear business owner and a number that should move. Ship them. Then do the next ones.

## If AGI comes early, or late

If AGI arrives by 2027, the companies that did this work will be the first ones able to use it. If it arrives in 2040, or never, the same work still pays. Better data, faster delivery and people who know how to work with AI are good for any business.

That is why I think it is the right bet. You do not have to predict the future. You only have to be ready to use it.

If you work on the same problem in this region, I would like to hear from you.

---

*This post started when I re-read Leopold Aschenbrenner's [Situational Awareness: The Decade Ahead](https://situational-awareness.ai/) (June 2024). His essay makes the strongest case I know for AGI by 2027. I recommend it, even if you end up disagreeing with it.*
