# The 5-Minute Hack That Saved Me 2 Hours Daily

*Or: How I accidentally built a knowledge-sharing platform while trying to be lazy*

It was 3 AM on a Tuesday when I finally snapped. I'd just spent another five minutes explaining to Claude why our Rust project uses `thiserror` instead of `anyhow` for library code. The same explanation I'd typed out literally four times that day. My fingers were on autopilot, typing the same context, the same architectural decisions, the same "here's why we do things this way" manifesto.

You know that moment when you realize you've become the very thing you swore to destroy? As someone who automates their coffee maker to save 30 seconds each morning, here I was, manually copy-pasting the same walls of text like some kind of caveman.

## The Breaking Point

Picture this: I'm juggling three projects in one day. First, there's the Rust CLI tool where we're super strict about error handling. Then I switch to reviewing PRs on our Go microservice where everything's about clean interfaces and minimal dependencies. By evening, I'm experimenting with Zig, trying to wrap my head around comptime while explaining to my AI assistant that no, we don't have exceptions here, and yes, that's on purpose.

Each context switch wasn't just about changing syntax. It was about changing entire philosophies. In the Rust project, we worship at the altar of type safety. In the Go service, simplicity is our religion. And in Zig? Well, we're still figuring out what our religion is, but it definitely involves a lot of compile-time computation.

Every time I opened a new chat with Claude or Copilot, I had to set the stage all over again. "So in this project, we use this specific version of Ratatui for our TUI because..." or "Our error handling strategy is based on..." or my personal favorite, "Please don't suggest tokio, we're using async-std for reasons I'll now spend 5 minutes explaining."

It wasn't just about language syntax. It was about project philosophy, team conventions, architectural decisions made six months ago that still haunt us, and that one weird integration we built because Jerry from DevOps insisted it was the only way.

## The Numbers That Made Me Act

Being the data nerd I am, I decided to track this madness for a week. I kept a little tally on a sticky note (yes, physical paper, the irony wasn't lost on me) every time I had to re-explain context to an AI.

By Wednesday, the sticky note looked like a prison cell wall counting down days. By Friday, I'd run out of space and started a second one. The final count? Between 15 to 20 context explanations per day. Each one taking 2-3 minutes of typing, formatting, making sure I didn't forget that one crucial detail about our database connection pooling strategy.

Do the math. That's about 3.5 hours per week. Nearly half a workday spent playing "Previously on..." for my AI assistants. Time I could've spent actually coding, or debugging, or even just staring at the ceiling pretending to think about architecture (we all do it).

For someone who once spent a weekend automating their light switches to save literally 5 seconds per day, this was unacceptable. The hypocrisy was killing me.

## Building pmx: The 3 AM Solution

So there I was, 3 AM, hopped up on too much coffee and righteous indignation. I did what any self-respecting developer does in this situation: I opened a new terminal and typed `cargo new pmx`. 

Profile Manager X. Yeah, the name's not creative, but at 3 AM, you take what you can get.

The idea was stupidly simple. What if I could just write my context once, save it somewhere, and then tell my AI assistant "hey, use the Rust CLI context" instead of typing out a novel every time? Like git profiles, but for AI context. Or like those .env files, but for architectural decisions and coding conventions.

I hammered out the first version in about an hour. It was ugly, it was hacky, but it worked. By 4 AM, I had this:

```bash
# Install my 3 AM fever dream
cargo install pmx

# Create a profile for that Rust TUI project
pmx profile create tui-rust
```

And then I dumped everything into it. Every. Single. Thing. Our crate choices, why we picked Ratatui over Cursive, our error handling philosophy, that weird state management pattern we adopted because it made sense at the time, even the reason we have a `utils` module (spoiler: we don't know either, it just happened).

The beauty was in the simplicity. These profiles? They're just markdown files. Nothing fancy. No cloud sync, no subscription, no AI-powered intelligence. Just good old markdown files that I could edit in vim like nature intended.

## The Morning After

The next morning (okay, later that same morning), I woke up and immediately wanted to test my midnight creation. Would it actually work in the harsh light of day? Or was this another 3 AM idea that seemed brilliant at the time but was actually terrible?

I started my usual routine. Coffee, email, then diving into the Rust CLI project. But this time, instead of opening Claude and typing my usual novel, I just ran:

```bash
pmx set-claude-profile rust-cli
```

Boom. Done. Claude now knew everything about the project. Our weird preference for builder patterns everywhere, why we use `color-eyre` for errors (because the colors are pretty, fight me), and that one function we're all too scared to refactor.

An hour later, I switched to reviewing PRs on our Go microservice:

```bash
pmx set-claude-profile go-microservice
```

Just like that, Claude's entire personality changed. Gone were the suggestions for complex type gymnastics. In came the "just use an interface" recommendations. It knew our house rules: no generics (we're still on 1.17, don't ask), minimal dependencies, and yes, we know global variables are bad but that one is staying, Todd from backend insisted.

By evening, when I was tinkering with my Zig experiment:

```bash
pmx set-claude-profile zig-experimental
```

Claude transformed again. Now it was all about comptime, allocation strategies, and why we're trying to avoid heap allocations like they're radioactive. Each profile contained not just the what, but the why. The battle scars. The "we tried X and it was a disaster" stories.

## The Accidental Discovery

Here's where things got interesting. I showed pmx to my team during our Friday "show and tell" (we're that kind of team). I expected mild interest, maybe a "cool hack, bro" or two. 

What I didn't expect was Sarah from the frontend team to immediately ask, "Wait, can I version control these?"

Of course you can. They're just markdown files. And that's when the lightbulb went off for everyone.

Within a week, our Git repo had a new folder: `.pmx-profiles`. Sarah had created a profile for our React components that documented our styling decisions (CSS modules, don't @ us). Marcus added one for our database migrations that included every single "gotcha" we'd encountered with PostgreSQL. Even Jerry from DevOps (yes, the same Jerry responsible for that weird integration) contributed a profile about our deployment pipeline.

But the real magic happened when we started doing PR reviews. "Hey, you added a new error type, update the Rust profile" became as common as "you forgot to run fmt". Our AI context was evolving with our codebase. It was beautiful.

The profiles became living documentation. Better than documentation, actually, because they had a purpose beyond gathering dust in a wiki nobody reads. Every time someone used a profile, they were incentivized to keep it updated. Stale context meant worse AI suggestions meant angry developers meant updated profiles. The circle of life.

## The Unexpected Benefits

What started as a lazy developer's hack to save typing turned into something... more. 

First off, I accidentally created the best documentation we'd ever had. See, when you're writing a profile for an AI, you can't be vague. You can't say "we handle errors appropriately" because Claude will ask "what's appropriate?" So you write "we use Result types everywhere, ? operator for propagation, and custom error types with thiserror for libraries and anyhow for applications." Specific. Concrete. Useful.

I realized I'd been carrying around a ton of tribal knowledge in my head. Why do we use that specific version of tokio? Oh right, because version 1.22 had that bug with our specific use case. Now it's written down. Not in some dusty confluence page, but in a living document that gets used every day.

Then came the onboarding revolution. Remember the last time you onboarded someone to a project? The endless "oh, and one more thing" conversations? The mysterious build failures because they didn't know about that one environment variable?

Gone. 

New developer joins the team? Here's the profile. Run this command. Your AI assistant now knows everything I know about this project. It's like a mind meld, but with better error handling.

But my favorite unexpected benefit? The brain fog disappeared. You know that feeling when you've been deep in Rust's borrow checker hell, and then you need to switch to JavaScript and your brain keeps trying to add semicolons and think about ownership? That context switch overhead just... vanished. 

The profile handled the context switch. My brain could stay focused on the problem, not on remembering whether this language uses `null` or `nil` or `None` or pretends that null doesn't exist until it crashes in production.

## Going Public

Of course I open sourced it. What else was I going to do with a tool born from pure laziness and spite against repetitive typing? Keep it to myself? That's not the way.

I pushed it to GitHub with a README that was basically "I made this thing because I'm lazy, maybe you're lazy too?" I expected maybe a dozen stars from friends who felt obligated to support my random projects.

What happened next was... wild.

Within a week, someone had contributed a profile for Django projects that included every single "Why does Django do this?" explanation ever needed. Another person added a Node.js profile that explained the entire JavaScript ecosystem's chaos in a way that actually made sense (no small feat).

But then it got weird. And by weird, I mean awesome.

Someone created a profile for code reviews. Not for writing code, but for reviewing it. It contained every common issue, every "have you considered..." question, every security checklist item. Code reviews became consistent across the team, regardless of who was reviewing.

A professor reached out. They were using pmx profiles to teach programming languages. Each profile represented a different week of the course, building on the previous one. Students could literally load a mental model and start coding.

Database architects started sharing profiles for different migration strategies. "Here's how we moved from MongoDB to PostgreSQL" became a profile you could download and adapt. Security engineers created audit checklists as profiles. Performance optimization patterns, distributed system designs, even "how to debug production issues at 3 AM" became shared knowledge.

My stupid little hack to avoid typing had accidentally become a knowledge-sharing platform. The Internet had done that thing it does where it takes something simple and turns it into something nobody could have predicted.

## Try It Yourself

Look, I'm not going to pretend pmx is going to revolutionize your life. It's not going to make you 10x more productive or get you a promotion. But if you're tired of playing "Previously on..." with your AI assistant every time you switch projects, it might save you a few hours a week.

And honestly? Those hours add up. That's time you could spend actually building things, or learning that new language you've been putting off, or finally understanding what a monad is (just kidding, nobody understands monads).

Getting started is stupid simple:

```bash
cargo install pmx
pmx new your-first-profile
```

That's it. Start with one project. Document the weird stuff. The decisions that made sense at the time. The gotchas that cost you hours. The "we do it this way because..." explanations.

Or if you're really lazy (and I respect that), check out the [community profiles](https://github.com/pmx-profiles). Someone's probably already documented the exact stack you're using. Steal it. Modify it. Make it yours. That's the beauty of open source – we're all lazy together.

## The Plot Twist

Here's the meta part that'll either make you laugh or groan: I have a pmx profile for writing blog posts. 

Yeah, I'm that guy.

It reminds me to keep things conversational but technical. To include real examples that actually happened, not manufactured scenarios. To show the messy reality of development, not just the polished end result. To remember that the best tools come from scratching your own itch.

This entire post? Written with that profile active. Claude knew to keep it casual, to include the 3 AM coding session, to mention Jerry from DevOps (every team has a Jerry). It knew because I told it once, in a profile, instead of typing it out every single time I write.

Is that ironic? Probably. Do I care? Not even a little bit.

---

*I build developer tools because I'm too lazy to do things the hard way. If pmx saves you some time, [let me know](https://github.com/NishantJoshi00). If it doesn't, submit a PR and make it better. If you think it's stupid, that's cool too – but you still read this whole post, so who's the real winner here?*

*Find me automating things that don't need to be automated on [GitHub](https://github.com/NishantJoshi00) or explaining why Rust's borrow checker is actually your friend on whatever Twitter is called these days.*
