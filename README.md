# Two brothers in Dwarahat

This is an open problem. There is no specification, no ticket, and no correct answer waiting at the end.

We are going to work out whether a business is worth building — before anyone writes a line of code to build it.

## The situation

Based on a real business we work with. The details have been changed and anonymised.

Two brothers in Dwarahat. Their family has run a restaurant here for years. Both of them train.

They have started noticing something around them. There are people who work long hours, people who train regularly, and people who care about what they eat — and eating well consistently is hard for all of them. The brothers already know food, and they know this town. They think some of those people would pay for meals that are healthy, tasty, and matched to what they are training for.

So they want to know two things. **Is this a business, and what should they do first?**

Nobody knows. Not them, and not us. That is where we stop and where you start.

## Your first contribution

Not a solution. Not a plan. This:

> **Open an [Issue](../../issues) with one question you think we need to answer before we can decide whether this business makes sense.**

One question. It takes two minutes and it is a real contribution — the question list for this problem does not exist yet, and it will be built by whoever turns up.

That is the whole of the first step, and it is the whole of what is being asked of you. Everything below is for after you have done it.

## Five ways in

Five briefs sit in [`problems/`](problems). Each comes at the same undecided business from a different direction, and each names something nobody has worked out yet.

| Problem | For | Reads primarily |
|---|---|---|
| [`problems/product-engineering.md`](problems/product-engineering.md) — a working kitchen, and no idea what would have to exist first | Engineering | whether they know what not to build |
| [`problems/product-design.md`](problems/product-design.md) — nobody has described what a real person goes through to want this food, get it, eat it, and decide whether to do it again | Design | whether they can see |
| [`problems/data-and-business-value.md`](problems/data-and-business-value.md) — the decision needs numbers, and nothing has been measured | Data / business value | whether they build for the business or for the data |
| [`problems/project-management.md`](problems/project-management.md) — two people, no money for a third pair of hands; what happens first and what must not happen yet | PM / ops | whether they can sequence under a real constraint, and know when to stop |
| [`problems/quality.md`](problems/quality.md) — what breaks first, and how long before the two of them find out | Quality | whether they can say what their own work does not cover |

Read them as five whole questions about the same business, not as five parts of one job. Nobody is dividing the work between you. Two people can take the same brief and reach opposite conclusions, and that is a useful thing to happen rather than a clash to sort out.

**Every one of them can end in *don't do this*.** That is a real answer, not a failed attempt at the other one. A brief that could only conclude yes would not have been worth writing, and none of these were written that way.

You do not have to pick one. If none of them sounds like you, the first contribution above stands on its own, and much of the work here will happen in Issues among people who never chose a brief. If you do pick one, pick the one you cannot stop thinking about rather than the one that matches what you think you are. A brief is a direction to attack from, not a job title.

## Two rules

**No code.** Not an app, not a prototype, not a technology choice. If a pull request contains code, it gets closed. We build after we have agreed what is worth building and why — that is not a rule invented for this exercise, it is how we work.

**No fieldwork required.** Nothing here asks you to go anywhere or interview anyone. Reasoning, arithmetic, things you can look up, and what you already know from living in Dwarahat are enough to do real work on this. If you happen to be able to ask somebody, that is a bonus and never a requirement.

## How the work moves

Not *think, write your final answer, submit*. This, repeatedly:

**Notice.** Something catches your attention. *"I'm not sure there are enough people in Dwarahat who'd want this."* Don't solve it. Turn it into a question.

**Look into it.** Do something that makes you less unsure than you were.

**Say it out loud.** As a comment on an issue, or as a change to the problem statement. Then let someone argue with you.

**Change your mind.** *"I argued the opposite of this last week. Here is what shifted it."* That is a good outcome, not a failure, and it will be treated as one of the better things that happens here.

**Merge it.** When the group agrees something genuinely improves our understanding, it goes into [`PROBLEM.md`](PROBLEM.md) by pull request. So that file stays the group's current best understanding, not a log of everything anyone ever thought.

Underneath all of it: **say what your thinking rests on.** A guess labelled as a guess is a genuine contribution. A guess presented as a fact is not. That is the only real standard here.

## How to actually contribute

**Questions and discussion → [Issues](../../issues).** Nothing to install, works on a phone. Most of the work happens here.

**Changes to the problem statement → a Pull Request.** Two ways, pick whichever you are comfortable with.

*From the browser, if you have never used Git:*

> Open the file → click the pencil icon → make your change → "Create a new branch and start a pull request" → describe it → done.

GitHub handles everything else. You do not need to know what a fork is.

*From the command line, if you already know Git:*

> Fork → branch → commit → push → open a Pull Request.

Every pull request answers four questions. The template will prompt you.

```
What did I add?
Why does it matter?
Where does this come from?
What am I unsure about?
```

That last question is not a formality. Saying what might be wrong with your own contribution is worth more here than sounding certain.

Pick up an issue by saying so in a comment, and reference it in your pull request (`Closes #13`) so the chain from question to reasoning to decision stays traceable.

## Where things live

Three places, and the difference between them matters.

**[Issues](../../issues)** — every open question, and all the discussion around it. Almost all of your contributions will live here.

**[`problems/`](problems)** — the five briefs. They set directions and they do not change.

**[`PROBLEM.md`](PROBLEM.md)** — the one file that does change. It holds the situation as we currently understand it, the assumptions we are carrying, and what we have worked out that we did not know at the start. It moves by pull request, whichever direction the work came from.

## Work with each other

This should not become a one-person exercise where somebody writes a long answer and everyone else reads it.

Build on someone else's thinking. Try to break an idea before trying to improve it.

**One rule that helps: before you open a new question, comment on somebody else's.**

There is no daily quota and nobody is expected to show up every day. Contribute when you have something that moves the problem forward.

## The shape of it

About three weeks.

**Week one — understand.** Who is this for, and what is actually broken? Not "people want healthy food." Who specifically, what do they do instead today, and what does that cost them in money or time or both. Don't try to solve anything yet.

**Week two — go deeper.** What would make this hard, here specifically? You know Dwarahat better than almost anyone who might look at this problem — the weather, the roads, what is available and what is not, what people around you actually eat, what things cost. That is real information, and most people analysing this would not have it. Use it.

**Week three — challenge, then decide.** Try to break your own current understanding. Then work out whether the numbers can work, and what the first move should be.

Food has far more moving parts than it looks like from the outside, and some of them have killed real companies. Those are not listed anywhere in this repo. Working out what they are is a large part of the exercise.

## Then we present

Deepak will be at KEC in person at the end of it. Whoever has been working on this presents what we have got — to him, and to each other.

Not a project presentation. The ask is: **convince me.** Which means answering:

1. What did we think at the start?
2. What did we work out?
3. What changed our minds?
4. What do we still not know?
5. What would we actually do?
6. What would we test before spending real money?
7. What would we deliberately **not** build yet?

That last one is the hard one.

## What good looks like here

- You said what your thinking rested on, including when it was a guess
- You changed your mind when someone made a better case
- You built on someone else's work instead of restating it
- You found a problem nobody had noticed yet
- You were still here in week three

Nothing here is graded and there is no answer key.

There is a view on this from our side, and it is being held back until you have done yours. Hearing it first would only give you something to agree with.

**What is being read is not who is cleverest. It is how you think when nobody has given you the answer first.**

## Why it's built this way

```
                 A REAL SITUATION
                        |
                "What is the problem?"
                        |
                    QUESTIONS
                        |
                     THINKING
                        |
                     REASONS
                        |
                    DISCUSSION
                        |
               ASSUMPTIONS CHANGE
                        |
                    DECISIONS
                        |
                   EXPERIMENTS
                        |
                 RECOMMENDATION
                        |
                    ONLY THEN
                        |
                   TECHNOLOGY
```

Technology is the consequence of understanding the problem, not the starting point.

## Getting help

If you are new to GitHub, opening an issue takes two minutes and needs nothing installed.

If you are stuck, walk into the ColoredCow office on campus in the T&P building. Abhishek is there and will get you set up.

And if GitHub is genuinely blocking you, email instead. Don't let the tool be the reason you didn't contribute.
