---
title: Revisiting the Lisp Curse
# subtitle: When things are too easy...
has_children: false
layout: post
parent: Research
date: 2026-11-05
modified: 2026-11-15
---


This paper was presented in a very preliminary form on November 5th, 2026 at the Missouri Valley Econ Association Conference.
[Here are the slides from this presentation.](pdf/lisp-curse-mvea-2026.pdf)



## The Lisp Curse

There's an old story that's been stuck in my head lately.

As a computer science undergrad, they had us do little projects in all sorts of languages, and one of these language families was Lisp. It's an astoundingly powerful programming paradigm. Programming a symbolic differentiation engine felt as natural as printing "Hello, World." It was an almost revelatory experience, and then I never used it again. That's strange.

I don't think I'm the only one who had this experience.


[![xkcd 224: Lisp](https://imgs.xkcd.com/comics/lisp.jpg)](https://xkcd.com/224/)

*[xkcd: Lisp](https://xkcd.com/224/) by Randall Munroe, [CC BY-NC 2.5](https://creativecommons.org/licenses/by-nc/2.5/).*

Well, back around that time, I came across an essay with a very interesting explanation of why Lisp isn't more widely used. 
Rudolf Winestock's essay, "[The Lisp Curse](https://www.winestockwebdesign.com/Essays/Lisp_Curse.html)," argues that Lisp, despite its power, its flexibility, its elegance, isn't more widely used *because* it's just *too good*.

In C++, you need some tool, you go figure out what other people are using. If it's not quite right, you contribute to it. Easy peasy. Lisp, you need a tool, spin it up, good enough. Move on with your day.
But then without that friction, we never build up a stock of common shared systems.

Lisp is so powerful, the essay argues, that problems which are technical issues in other languages are instead social issues in Lisp.

> Lisp is so powerful that problems which are technical issues in other programming languages are social issues in Lisp.
>
> -Rudolf Winestock, *The Lisp Curse*.


Now, it's worth pointing out that for Lisp in particular, it's maybe not actually true. After this essay was written, Lisp did become quite popular again. It's widely used by all sorts of companies. We'll come back to that later.

<!-- [^lispcurseoutdated]: In fact, Winestock has added a notice to the top of the essay asking people to stop reposting it, since it no longer accurately describes the LISP community. -->

But this story popped back into my head earlier this year. 
Doesn't this sound familiar? 
This idea that things being too easy - our tools being too powerful - might actually make us lose out on something?

Indeed, we have this new technology, AI agents, which make it a lot easier to do a lot of things. They make it cheaper to build and cheaper to learn. It's most obvious with computer code, of course, but a lot of professions have a lot of knowledge work which AI agents are capable of accelerating and automating.

So, could this prevent us from developing shared systems and shared knowledge?
Could it become so easy to do things *good enough* on our own that we don't end up with anything really *good*?




## A Model of Tacit Knowledge

The starting point is that we've got to assume AI can learn things. It can expand. It can automate knowledge tasks. 
But at the same time, I don't just want to say, well, it's going to instantly be able to do things. 
So here's a simple model of learning by doing and failing.[^fuchs2015] 
I think this is how people learn, 
and I think this is how systems learn as well.

[^fuchs2015]: There are many papers on learning by doing, but the primary inspiration for the model in this essay is actually [Fuchs, Garicano, and Rayo (2015), *Optimal Contracting and the Organization of Knowledge*](https://doi.org/10.1093/restud/rdu043). 

A protocol has capability $z$,
and tasks have difficulty $x$, drawn uniformly from $[0,1]$.
If $x \le z$, the task succeeds and produces one unit of value.
If $z < x \le z + \Delta$, capability increases by $x-z$.

![Diagramatic illustration of the learning window described in the above paragraph. Very hard tasks are too difficult to learn from, easy tasks are already solved, and there's a narrow window in which you can learn from your failures.](img/lisp-task-difficulty.png)

The "protocol" here could be literal code, some sort of protocol in a business, or just an individual person's workflow.

You learn when a task is just a *little bit* beyond your capability.
Capital $\Delta$ is the learning window,
representing how broad a range of experiences you can learn from.
If a task is harder than $z + \Delta$, you just fail and, eh, what can you do about it?

If you create a new protocol,
there's some amount of explicit knowledge $b$
that you can learn without doing,
simply by paying fixed cost $F$ to start at
$z=b$.

Alternatively, you could defer a task to an existing protocol, 
a "specialist".
If you do so, then you'll benefit from their presumably higher capability, but there's some real cost of service $c$, 
and the specialist learns from your failures instead of you. 
(Being able to make your own mistakes is valuable if you want to be more capable in the future.)

Finally, tacit knowledge becomes obsolete at rate $\delta$, 
and cases arrive at some rate $n$ 
($n=1$ for your own bespoke system and $n=N$ for a specialist with $N$ users).


For this functional form, things get a bit messier at very high levels of capability, but 
if $z \le 1-\Delta$, the net learning rate is:

$$
\dot z=
\underbrace{\frac{n\Delta^2}{2}}_{\text{learning from failures}}
-
\underbrace{\delta(z-b)}_{\text{obsolescence}}.
$$

and the steady state is:

$$
z^*=b+\frac{n\Delta^2}{2\delta}.
$$





![Graph illustrating the capability over time for systems with different numbers of users. The "specialist" starts at the same place as everyone else, but can grow faster and to a higher level because they see more cases.](img/lisp-capability-paths.png)

Specialists here, instead of being born with higher skill, see more cases
and so they can sustain a higher capability in the long run.


### Efficient Shared Systems


The first question is when do we want people to share a system?
When is it efficient?

Starting from scratch with $N$ potential users,
the shared knowledge protocol specialist will be more efficient than individual bespoke solutions
as long as the higher, faster path of growth is enough to justify the real service cost.

$$
F \geq F_{\mathrm{eff}} \equiv \frac{c}{r}-\frac{N\Delta^2}{2r(r+\delta)},
$$

This happens when the cost $F$ of building a new system with baseline capability 
is greater than or equal to $F_{eff}$, 
which I call the efficient threshold.
