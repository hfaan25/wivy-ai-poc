# wivy ai proof of concept: how long it takes, whether you need to code, and what one test session costs (MCP checklist + pass/fail criteria)

A Wivy proof of concept can be one MCP connection and a handful of generations. There's no code to write, no subscription to sign, and no minimum spend: Wivy charges per generation from a single credit balance, and the same model rates apply in the web app, over MCP and through the API. Connect a restricted API key once, ask Claude or ChatGPT for a product shot in plain words, and you're running the test inside half an hour.

What follows is the version of that test I would actually run: a 30 to 60 minute script, a pass/fail line for each step, and the parts of the setup that the product pages don't put in front of you.

> **Short version:** run the POC on pay as you go. Wivy also sells subscription plans that come with bonus credits, but none of that is needed to answer "does this work for my product?" A single credit balance covers the app, MCP and the API at identical rates.
>
> 👉 [Create a pay-as-you-go Wivy account](https://wivy.ai/sign-up?ref=likk)

## Three routes in, and how each one is billed

| Route | What you use it for | Billing unit | Subscription required | Where to start |
| --- | --- | --- | --- | --- |
| Web app | Briefing the built-in agent, generating product shots, clips, voiceovers and 3D in one project | Per generation, from one credit balance; each model has a per-second or per-image rate | No, pay as you go works | [Sign up and open a workspace](https://wivy.ai/sign-up?ref=likk) |
| MCP | Generating from Claude, ChatGPT, Cursor or any MCP-capable client without leaving the chat | Same credits and model rates as the API | No | [Set up the MCP connection](https://wivy.ai/mcp?ref=likk) |
| API | Calling image, video, audio and 3D models from your own code with one key | Same rates again, one key and one bill across providers | No | [Create an account, then issue a key](https://wivy.ai/sign-up?ref=likk) |

Two honest caveats about this table. Plan names, monthly prices and credit allowances live in the pricing table on the site, and those are exactly the numbers that change without notice, so I'm not restating figures I can't stand behind today. Per-model rates are the other moving part: Wivy publishes them per second or per image, model by model, and they climb with settings like resolution. Check the row for the settings you'll actually export at before you top up, not the headline starting rate.

## MCP or direct API: which one to test first

Pick MCP if the person running the POC is a marketer, a founder or a designer. Pick the API if the goal is generation inside your own product or an internal tool. That's the whole decision. Everything else is the same account and the same balance.

The MCP connection is four steps, and the wording below is condensed from Wivy's own setup instructions:

1. Open the MCP setup panel in your Wivy dashboard.
2. Copy the remote URL it displays.
3. Paste that URL into your client's connector settings and add a restricted Wivy API key in the client's secure credential store. Cursor works the same way, with a scoped key rather than a full-access one.
4. Ask the agent to confirm the connection before you send a real job.

Client support covers Claude, ChatGPT, Cursor "and any other app that supports MCP," per Wivy's FAQ. Inside ChatGPT or Claude you sign in to Wivy and choose a workspace; inside a coding client you use the scoped key. You do need an API key. You do not need to write code: connect once, then describe what you want in plain words.

One thing worth doing before step 4: generate something trivial and check where it lands. Outputs appear in the chat and are also saved to your Wivy dashboard, so nothing is lost when a conversation scrolls away. That matters more than it sounds during a POC, because the person who needs to approve the test usually wants a link, not a screenshot of a chat window.

👉 [Walk through the MCP setup steps](https://wivy.ai/mcp?ref=likk)

## A POC script that produces a decision, not a folder of clips

Wivy's own framing for the workflow is short: drop in your product (a link, a photo or a two-line brief is enough), pick your formats, then test hooks and angles before scaling the winners. I'd add one rule to that. Cap the first session at two or three assets per format, because the point is to find the failure modes cheaply.

**Step 1, feed it something real.** Use an actual product page URL or a clean product photo from your catalogue, plus one sentence of direction ("UGC-style for our ski collection, real creators, phone shot, on the mountain, keep it natural"). The agent can cast AI actors, set up scenes and write the script from that alone, and you can mix in your own footage later.

**Step 2, force it through every format you actually buy.** Statics at the placement sizes you run, one or two short video clips from a prompt or a single frame, and a voiceover in the language of your market. If 3D is on your roadmap, ask for one object from a product photo and see whether the turnaround is worth it. Video assembly happens on a timeline where hooks, captions and end cards sit together, so check whether you can build a complete ad without exporting to an editor.

**Step 3, judge against pass/fail, not vibes.** Five checks, in the order they usually fail:

- **Product fidelity.** Does the item in the generated frame match the photo or link you supplied: logo legible, colour right, proportions not stretched? This is the check that kills most POCs in physical-product categories.
- **Voiceover usability.** Is the delivery and accent something you'd put in front of a customer in your market, or does it need a re-record? Audio covers voiceovers, music and sound effects in any language, so test the one you actually need rather than English by default.
- **Size coverage.** Do the statics come out in the placements you buy, or are you cropping by hand afterwards?
- **Distinct hooks.** Can you get three genuinely different openings from one brief without re-briefing the agent each time?
- **Iteration cost.** How long does one round trip take, and how many drafts did you throw away to get one keeper? That ratio is your real unit cost, whatever the per-second rate says.

If two of the five pass and three fail, you have a clear answer for your boss: useful for X, not yet for Y. That is a better outcome than ten beautiful clips and no conclusion.

## Where the money goes, and how not to overspend

Billing is per generation from one credit balance. Every model carries a per-second or per-image price, and the same prices apply in the app, over MCP and through the API. Pay as you go carries no subscription, and if you later move to a plan, the plan adds bonus credits on top of the same model rates.

The practical consequence for a POC is that there's no floor to clear. You are not buying a seat or a month. You are buying seconds and images.

Cost control, in the order that saves the most:

Run structural tests on the cheapest model that can answer the question. You're checking framing, product fidelity and whether the brief survives translation into a prompt, and a cheap model tells you that as well as an expensive one.

Switch to the heavy models only for the one or two clips you'd actually show someone. Seedance, Kling, Veo, GPT Image, Nano Banana and ElevenLabs are all reachable from the same balance, and new models get added to the same pool as they launch, so the model you pick for the final pass may not be the one you started with.

Keep one workspace. The agent can move from actors to product shots to voiceovers inside a single project, and re-briefing from scratch in a new project is where test budgets quietly double.

On the price claim itself: Wivy attributes its pricing to buying compute at volume and passing the savings on, with the same models at full settings and resolution and no compressed outputs or lighter substitutes. That's a statement about how they source capacity, which you can't audit from outside. The part you can check is the output: pull a frame at full resolution and look at it, rather than trusting the phrase.

👉 [Start with a pay-as-you-go balance](https://wivy.ai/sign-up?ref=likk)

## Who owns the output, and where it lives afterwards

You do. Wivy's answer to "who owns what I create" is that everything you generate is yours to use, including for commercial projects. For a POC this is not a footnote, because pilot assets usually get shown to a client, a retailer or a boss, and "can we run this?" needs an answer before the meeting rather than after.

Delivery is equally unglamorous but useful: generations show up in the chat and are saved to your dashboard, downloadable whenever. Nothing depends on keeping a browser tab alive.

## Who should hold off

A few things simply aren't on the public pages, and a POC shouldn't be built on the assumption that they are. If your procurement needs a fixed monthly figure before anyone can test anything, you can get close by topping up a small pay-as-you-go balance and treating it as the whole test budget, but you won't get a quote-shaped document out of the site. If you need an SLA, a compliance certification, regional data residency, on-premise deployment or human support in your language, none of that is documented where I could verify it. Teams with those requirements should settle them with the vendor first and run the creative test second.

The same goes for trial and refund terms. I couldn't verify a free trial or a refund window from the product pages, so size your first top-up as money you're prepared to spend on the test itself.

## FAQ

**Do I need to know how to code?** No. Wivy's own answer is "connect Wivy once, then just ask for what you want in plain words." Coding only enters the picture if you choose the API route for your own product.

**Do I need an API key?** Yes, even for MCP. You add a Wivy API key when you connect, and it should be a restricted one stored in the client's secure credential settings rather than pasted into a prompt.

**Which models can the assistant use?** All of them: every image, video, audio and 3D model on the platform, plus new ones as soon as they launch. You can let the agent choose or pick a model and its settings yourself.

**Are app, MCP and API prices the same?** Per Wivy's pricing FAQ, yes. MCP uses the same credits and model rates as the API, and the app quotes from the same balance.

**Can I use the output commercially?** Yes. The generated material is yours, including for commercial projects.

## What I'd do in your position

Three situations, three answers.

You want to know whether AI-generated product ads are good enough for your catalogue, and nobody on the team writes code. Use pay as you go plus the MCP connection. One setup, plain-language briefs, and the first session costs whatever two or three generations cost.

You want generation inside your own tooling, or you're wiring it into an internal dashboard. Go straight to the API with a scoped key. Same balance, same models, one endpoint and one bill instead of five provider accounts.

You already ran a round and the output is going into weekly production. That's when a subscription plan starts to make sense, purely for the bonus credits stacked on the same rates. Testing first and subscribing second is the cheaper order.

Two things to confirm right before you spend anything: the per-second or per-image rate for the model *and* resolution you'll actually export at, and whether the durations and placement sizes you need are supported. Both are listed model by model on the site, and both change the maths far more than the starting rate does.

👉 [Connect Wivy to your assistant and run the first test](https://wivy.ai/mcp?ref=likk)
