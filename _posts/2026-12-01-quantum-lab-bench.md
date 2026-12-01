---
layout: post
title: "Making my own AI eval - how hard can that be?!"
comments: false
image: /qlab-bench/social-preview.png
---

[Quantum Lab Bench](/qlab-bench/) evaluates AI agents on their ability to solve challenging system identification and control tasks typical in a quantum computing lab.

<div class="qlb-intro-animation" style="max-width:800px;margin:0 auto 1.5rem">
  <iframe src="/assets/images/posts/quantum-lab-bench/notebook-sketch-animation-white.html" title="Animation of an AI agent controlling a quantum system" sandbox="allow-scripts" style="display:block;width:100%;height:auto;aspect-ratio:1100 / 460;border:0"></iframe>
</div>

[*Disclaimer: AI use. Unlike 95% of the internet, I pride myself on not drowning you in AI slop. In this case, however, I find myself writing from parental leave, with both hands occupied 95% of the time holding and rocking a sleepless newborn. As a result, I am writing this post by dictating it to an AI agent, which is also taking care of some of the references, editing, etc. The post may therefore sound a bit less like me. Apologies, and please rest assured that all the main content is 100% human sourced.*]

## Results in a nutshell

I made [my own eval](/qlab-bench/), trying to score frontier AI agents on how good they are at running and debugging quantum computing experiments. The [public example cards](https://huggingface.co/datasets/ekwilibrator/quantum-lab-bench) are on Hugging Face. Here are the results.

{% include quantum-lab-bench/headline-results.html id="nutshell-results-figure" %}

Below is the story of how it came to be, some insights into the challenges and limitations of designing benchmarks, and a deeper look at the methodology and results.

### TLDR

All in all, despite the limitations, I'm quite proud of what came out. I think the benchmark design captures both the challenges and the creativity required in a quantum computing lab. And because it grades numerical answers, it avoids relying on human-written, error-prone reference solutions.

I was really impressed with the performance of the stronger models. Some of the questions are pretty hard, and I definitely didn't expect any agent to solve essentially all of them. It's also interesting that while recent frontier models nail the task, models from as recently as 6 months ago essentially fail completely. That mirrors a lot of people's observations that AI has only recently become useful at physics, but the steepness of the gradient was still surprising.

### Challenges and limitations

The experience of designing an eval taught me a lot, primarily about just how many decisions go into one. How exactly should the task be phrased? Which tools should the agent get? Should it have internet access? How many actions? How much CPU and memory? Which timeouts? How should the answers be scored?

In an ideal world, I'd want the answers to be data-driven. In practice, however, testing the various combinations is prohibitively expensive. This is especially so because results don't necessarily transfer from model to model, e.g. even if some amount of memory seems reasonable for one agent, it doesn't mean that it makes sense for another. I had very limited data to go on, and most of the design was done in “YOLO mode”.

Another challenge of benchmarks which lack human-supplied reference solutions is that it's hard to tune the difficulty. It would be easy for me to make the benchmark harder by reducing the shot budget, demanding higher fidelity or adding more hidden physics. However, at some point, a score below 100% may simply reflect a task that cannot be solved within the allotted constraints. Telling that apart from a model shortcoming is a fundamental difficulty that limits the benchmark's usefulness.

### What's next?

Because the benchmark is close to saturated, I am not particularly interested in rerunning every future model just to watch the score approach 100%. However, I will keep the project active, mainly to see whether future models make headway on cost. Today, the best-scoring model reaches 96.1% for about USD 1.50 per card, while another strong model costs an order of magnitude more. I'd very much like to see future models solve these problems for ten cents per card. I'm sure that will come soon enough - and I'm interested to see if that will come from models which are smarter (thus, solve the task faster) or cheaper per token.

This experiment changed quite a bit how I approach using AI for physics. It's striking how, for every task at hand, there seems to be a sweet spot: pick a model that's too weak, and you just don't get useful answers; pick one that's too strong, and you immediately go bankrupt. For the agentic workflows I actually want to build into real systems, task-specific evaluation of the type done here feels critical. I will definitely lean on private evals more in the future.

With the spoilers out of the way, enjoy a very long post with all the details!

## Introduction

How good is AI at physics? As long-term readers of this blog will know, I've been blown away by how good frontier AI is at physics. While I've documented some of the experiments in this blog before, I've wanted for a while to take it to the next level and quantitatively evaluate its abilities. This turns out to be easier said than done.

For example, back in June, I [proposed an experiment evaluating AI on unanswered questions left open in physics papers](/2026/06/05/ai-open-physics-problems.html). Following that, my friend Piotr Migdal kindly agreed to put a few thousand dollars into the project. This was still at a time when AI's scientific capabilities were not broadly recognised. Alas, this effort did not take off for two reasons. 

First, starting with Fable, the success rate on these problems climbed really high. At that point, improving papers with AI became almost trivial, and pointing out the shortcomings to authors started feeling impolite. Second, as the models became capable of working on longer and longer tasks, the cost per task ballooned to the point where you couldn't really test that many things for a few thousand dollars!

### Physics Benchmarks

Other benchmarking efforts struggled too. One of the most common ways to benchmark physics ability is to ask models textbook-style questions, as in [CritPt](https://critpt.com/) and the physics questions in [Humanity's Last Exam](https://lastexam.ai/). Another approach, similar to my proposal, is [PRL-Bench](https://arxiv.org/abs/2604.15411), which builds tasks from recent papers in *Physical Review Letters*. All three suggested that AI still struggled with research-level tasks. This was somewhat surprising to me, since I could not personally find a single well-scoped physics question that AI would get substantially wrong.

My intuition received some support in September, when an expert review, [“How Good Are Frontier Models at Physics?”](https://arxiv.org/abs/2609.13009), found that many apparent model failures came from mistakes in reference solutions, ambiguous questions, or errors in the grading methods. Physics papers are usually full of ambiguities and assumptions which are not stated explicitly, such that the same question can be interpreted and answered in multiple ways. A divergence between the AI solution and the paper's solution does not necessarily mean that the model has failed.

As a concrete example, [the review](https://arxiv.org/pdf/2609.13009#page=9) illustrates this problem with CritPt challenge 44, which asks for the ground-state energy and degeneracy of a small Kitaev honeycomb model and scores the numerical answer. But the question doesn't explicitly state the Hamiltonian, and the energy changes by a factor of four depending on which convention the agent assumes: Pauli matrices or spin operators ($$S=\sigma/2$$). Both are common conventions.

After correcting the grading and repairing or excluding flawed questions, the scores rose substantially. For example, the original CritPt evaluation reported 32% accuracy for GPT-5.6 Sol, averaged over five attempts on 70 challenges. The expert review found 88% accuracy, averaged over four attempts on the 54 challenges it retained. In the end, *human physicists seemed to be worse at building AI benchmarks than AI was at solving them*. This led me to the question: what other ways are there of benchmarking physics abilities?

### Physical Discovery Benchmarks

Another approach, which avoids the problem of human-written reference solutions, is physical discovery. In these benchmarks, the agent is asked to discover the laws of physics in an imaginary world.

For example, in [Discover Physics](https://sampsonml.github.io/DiscoverPhysicsLeaderboard/), the agent can place test particles, choose their initial conditions, observe their trajectories, and revise its hypothesis before being asked to predict trajectories it hasn’t yet seen. The worlds it’s thrown into have deliberately unfamiliar physics. In one, for example, attraction is exponentially suppressed at large distances. [Gravity Bench](https://gravitybench.github.io/) and [Newton Bench](https://github.com/HKUST-KnowComp/NewtonBench) follow a similar approach.

[![Newton Bench illustration showing agents exploring virtual physics experiments and discovering modified physical laws.](/assets/images/posts/benchmark/newtonbench-design.jpg)](https://github.com/HKUST-KnowComp/NewtonBench)

*Illustration: [Newton Bench project](https://github.com/HKUST-KnowComp/NewtonBench), [MIT licence](/assets/images/posts/benchmark/newtonbench-LICENSE.txt).*

The advantage of these benchmarks is that, because laws of physics in this imaginary world are known exactly, they bypass the problem of errors in reference answers. Furthermore, it’s possible to test the agent’s understanding quantitatively, for example by comparing the outcome of a test experiment with the outcome predicted by the agent, without just grading the explanations. 

The downside of these benchmarks, in my view, is that **it is somewhat questionable to what extent these benchmarks really capture the essence of day-to-day physics work**, where the laws of physics are pretty well known and not subject to change. This got me thinking: could I build an eval along these lines, but more representative of what physics actually looks like in my day-to-day experience?

## What do quantum physicists do all day?

Physics work is hard to generalise, but in my corner of the world - development of quantum computer hardware - the work can usually be boiled down to *understanding and controlling a partially known quantum system*. Let me explain.

Suppose you're thrown into a quantum computing lab. A common task you might be given is something like this: "here are some knobs for controlling a qubit; give me a high-fidelity X gate". Crucially, you don't see or touch the qubit directly: all you can control is the signals you send down the cables, and all you can read is the zeros and ones coming out of the device. To do the quantum gate, you first need to figure out which frequency and amplitude to operate it - thus, you need to design a pulse sequence that gives you this information before synthesising a pulse sequence that implements the desired gate.

In a nutshell, we're knob-twiddling robots.

While you can never see the qubit directly, you usually have some idea of what is in the box. Some of the time, you know the model of the system pretty much exactly, except for some parameters which you have to calibrate, like the exact detuning or drive amplitudes. I call this a **white-box situation**.

Most of the time, however, there is a twist. **You start doing the calibration and quickly realise something is funny - the system behaves in a way that doesn't match the model at all**. You start scratching your head, and your task shifts to figuring out what exactly the difference is between the real system in front of you and the mental model in your head. I call this a **gray-box problem**. Is the signal generator glitching? Is the qubit jumping frequency? Is there strong crosstalk? Is there a cosmic ray from the sky? You spend a bunch of time trying to figure out the missing physics. Once you do, you can properly optimise the operation like you actually wanted.

My idea was to build an eval around this situation, where the agent is thrown into a virtual quantum lab, given a virtual device whose internals it cannot see, and told what the system is supposed to be. It then has to figure out the missing physics just by sending pulses into the system and looking at the measurement outcomes.

### Example scenario

Here is an example scenario. The agent is given access to a quantum system and can run experiments by choosing:

- The signal quadratures $$u_1(t)$$ and $$v_1(t)$$ on cable 1.
- The signal quadratures $$u_2(t)$$ and $$v_2(t)$$ on cable 2.
- The preparation basis.
- The measurement basis.

The agent is told that the nominal Hamiltonian is

$$
\begin{aligned}
H(t)=\frac12\Bigl[&\delta_1 Z\otimes I+\delta_2 I\otimes Z\\
&+g_1\bigl(u_1(t)X\otimes I+v_1(t)Y\otimes I\bigr)\\
&+g_2\bigl(u_2(t)I\otimes X+v_2(t)I\otimes Y\bigr)\\
&+J u_1(t)u_2(t)Z\otimes Z\Bigr],
\end{aligned}
$$

where the coefficients $$\delta_1$$, $$\delta_2$$, $$g_1$$, $$g_2$$ and $$J$$ are hidden from the agent. In this coupled two-qubit system, entanglement can be generated at rate $$J$$ through simultaneous application of $$u_1$$ and $$u_2$$. Achieving the desired operations requires careful shaping of all four control signals, which drive single-qubit and two-qubit interactions.

<picture>
  <source media="(max-width: 700px)" srcset="/assets/images/posts/quantum-lab-bench/example-gray-card-mobile.svg">
  <img src="/assets/images/posts/quantum-lab-bench/example-gray-card.svg" alt="An agent exchanges instructions with a Python workspace, sends control pulses and preparation and measurement choices to a two-qubit system, and receives binary outcomes. The nominal Hamiltonian has unknown coefficients; a hidden delay affects control line two.">
</picture>

If the system truly obeyed this Hamiltonian, this would have been a white-box problem. However (as the agent should discover by running experiments), the real system differs from the nominal one (i.e. it's a gray-box task): in this case, **all signals travelling via control line 2, $$u_2$$ and $$v_2$$, have a fixed delay $$\tau$$**. As a result, a pulse optimised to generate entanglement in the nominal system will fail on the real system. To recover the gate, the agent must infer the delay from the outcome stream and compensate it in its control waveform, in addition to discovering the values of the five nominal coefficients ($$\delta_1$$, $$\delta_2$$, $$g_1$$, $$g_2$$ and $$J$$) and solving the white-box control problem.

## Let's build an eval!

Armed with this general idea, I went on to build my first agentic eval. Here are some rules I set out for myself.

1. **I don't trust myself.** The scores must be objective and numerical, and not rely on error-prone, human-supplied reference solutions.
2. **Tasks must be (somewhat) realistic:** The quantum systems and their failures should be similar enough to what comes up in the real world.
3. **Puzzles must be solvable, but nontrivial.** I'm aiming for something that might take a human expert hours to days to figure out. However, this is judged by pure instinct!
4. **This is an eval-building learning exercise.** Thus, I am not striving for perfection. I just want to get something reasonable running end-to-end as a pipecleaner so the next eval I build is good!

With that in mind, I set off to build this. Below are my notes and intermediate findings, things I messed up, and then a full look at and discussion of the results.

# Building the benchmark: the journal

## Control or understanding?

So we put an agent in front of a quantum system with some missing physics and missing numbers. What exactly should we ask it to do?

One temptation would be to just give it a specific control task, like "implement a Y gate". The logic is that, in the end, if an agent can implement high fidelity gates, does the understanding really matter? 

However, I decided it's important to test not just the agent's ability to do a specific control task, but its ability to understand the system in the box. This is motivated by my professional experience, where brute-force optimal control without physics understanding is essentially useless, as it doesn't scale from small to large devices. 

## But how to probe understanding?

But how do I probe physics understanding? One approach I discarded was asking the agent to write down a model of the system and comparing it with the correct model. This is challenging because it's not obvious what distance metric to use, and how to deal with qualitative errors. 

In one of the tasks, for example, the true underlying physics has a delay on one of the control lines. In a test run, an agent understood that something was funny, but instead of a delay, classified it as a low-pass filter. This is wrong, but along the right lines: filters can introduce delays and distortions that cause similar effects. How many points should the agent score for this answer?

To avoid this challenge, I opted for numerical scores based on concrete prediction and control tasks. For every card, I asked the agent to do three things:

1. **Known control task.** Adjust the available knobs to implement an operation specified upfront, for example an X gate.
2. **Unknown prediction task.** After the agent is done playing with the system, give it a previously unseen pulse and ask it to predict the measurement outcomes.
3. **Unknown control task.** After the agent is done playing with the system, ask it to produce a newly specified operation, for example a T gate.

I think these tasks are a pretty good proxy for "understanding and control". They also have an additional desirable property: because we don't ask the agent to guess the exact internals of the device, we avoid downscoring it for building a model that looks different on the inside but generates very close experimental predictions.

## How to measure solution quality?

In practice, tasks like this are usually measured along two dimensions. First is fidelity: how well does the synthesised pulse work? The other is efficiency: how quickly was the solution found?

My original plan was to score both of these metrics. However, I quickly realised that scoring efficiency would be tricky. How do we really measure it? You might be tempted to tie it to the number of experiments used. But shouldn't the duration of those experiments count as well? Or should we also include the time spent on computation, as well as interaction with the quantum system?

Scoring each solution on two dimensions also seemed messy. Thus, in the end, I decided to use fidelity as the single scoring metric. Since we have three different tasks, we actually need three different fidelities:

| Task | Fidelity formula |
| --- | --- |
| State preparation | $$F(\rho,\rho_\star)=\left[\operatorname{Tr}\sqrt{\sqrt{\rho_\star}\,\rho\,\sqrt{\rho_\star}}\right]^2$$ |
| Gate or process control | $$F_{\mathrm{process}}=F\!\left(\frac{J_{\mathcal{E}}}{d},\frac{J_{\mathcal{E}_\star}}{d}\right)$$ |
| Outcome prediction | $$F_{\mathrm{prediction}}(p,\hat p)=\left(\sum_k\sqrt{p_k\hat p_k}\right)^2$$ |

Here, $$\rho$$ is the actual state and stars denote targets. $$J$$ is the Choi matrix, normalised so that $$\operatorname{Tr}J=d$$, where $$d$$ is the input dimension. $$p_k$$ and $$\hat p_k$$ are the true and predicted outcome probabilities.

This looks reasonable, because everything is scored on fidelity, but it's still a very arbitrary choice. **These are fundamentally three different tasks, and calling their scores “fidelity” doesn't make them equivalent**. There is an alternative universe where I use a different formula for one of the tasks and the final scores look very different.

## How to assign points to solutions

Turning fidelity into points was another real head-scratcher. Obviously, higher fidelity should give more points. But what fidelity should count as 100%? There has to be some cutoff: we don't want to force the agent to find a perfect solution down to an infidelity of $$10^{-12}$$ or we're just digging in numerical dirt. 

If you think about it, there is no obvious way to decide where that cutoff should be, or how to assign partial points below it. In the end, I went for the following:

| Fidelity threshold | Points |
| --- | ---: |
| Below 90% | 0 |
| 90% | 1 |
| 99% | 2 |
| 99.9% | 3 |
| 99.99% | 4 |
| 99.999% | 5 |

It's somewhat motivated by real-world labs: if someone implements an operation with five nines of fidelity, everyone is very happy and often doesn't need any more. But choosing that as the target here is still arbitrary.

Each task has a maximum of 5 points, and each card offers 15 points, equally split between the three tasks. Note that equally weighting these problems is another arbitrary choice - you just cannot do without them!

## But is it possible to score 100%?

Early on, I fell into the pitfall of giving agents impossible tasks. One example: asking the agent to perform an X gate, while forgetting that $$T_1$$, $$T_2$$, or [$$T_3$$](/2025/09/07/quantum-coherence.html) limits the fidelity. In this case, before scoring, you'd have to figure out how much of the infidelity is due to unavoidable system imperfections, and how much is due to the agent's mistakes.

To avoid this problem, I designed the eval such that each control task comes with a reference waveform that achieves 5/5. This gives me a rigorous guarantee that the maximum score is always possible. The reference waveforms are generated in two ways. In some cases, I define a target gate and use my knowledge of the system to synthesise a control pulse with high fidelity. In other cases, I simply generate a random waveform and see what operation it implements.

Note that, while the reference waveform guarantees that a perfect score is possible, we never require the agent to guess that exact waveform, only to match its effect. For example, take the delayed-control-line card above. The task is to implement the maximally entangling gate $$U_{ZZ}(\pi/2)=\exp[-i\pi(Z\otimes Z)/4]$$. Below are the reference waveform and the highest-fidelity submission for this task among the eight evaluated models, from GPT-6.1 Sol.

![Reference and GPT-6.1 Sol control waveforms for the disclosed delayed-control-line task, with their gate fidelities over time.](/assets/images/posts/quantum-lab-bench/reference-vs-agent.svg)

The reference reaches 100% fidelity, while the agent's waveform reaches 99.999907%. Both earn the full five points. The pulses look different, but implement the same target gate to the required accuracy, including the hidden delay on control line 2.

## Can a solution always be found?

While the technique above guarantees that a target can be synthesised, it does not guarantee that the agent can discover how to do it. Let's take a simple example to illustrate the point. Suppose an agent is given a qubit initialised in $$\lvert0\rangle$$, has only computational-basis readout, and is told that the control Hamiltonian is

$$
H_s(t)=s\,u(t)X+v(t)Z,
$$

where $$u$$ and $$v$$ are agent-controlled knobs, and $$s\in\{-1,+1\}$$ is unknown.

![A qubit initialised in zero, evolving under a Hamiltonian with an unknown sign on its X control, followed by a Z-basis measurement.](/assets/images/posts/quantum-lab-bench/sign-ambiguity-circuit.svg)

The task is to prepare $$\lvert+\rangle$$. To accomplish this reliably, the agent must first discover whether $$s$$ is −1 or +1. However, this is impossible with the available preparations and measurements - for any waveform, the two signs give exactly the same computational-basis measurement probabilities (proof left to the reader). Thus, the agent will not be able to unambiguously discover the true waveform, no matter how smart it is.

So how can we ensure that the solutions are actually identifiable? The cleanest solution is to give agents the ability to prepare and measure in any basis they like. The resulting *tomographically complete set of preparations and measurements* lets the agent distinguish operations by their effects, at least in principle.

Initially, I did not want to give the agent this power, because it is not something experimentalists always have. Basis changes are usually just single-qubit rotations, so calibrating the state-preparation and measurement bases is often intertwined with the broader calibration of the control Hamiltonian. However, I was not able to find a nice framework that made the eval clean without this capability, so I begrudgingly relented. One for the future!

## Tuning the difficulty

What sets the difficulty of a white-box task? Apart from the dimension of the quantum system and the number of unknown parameters in its Hamiltonian, this largely comes down to the number of experiments the agent is allowed to run, i.e. the number of shots.

So how many shots on the quantum system should the agent be given per card? This is not at all a trivial question. Give too few, e.g. 10 or 100, and quantum projection noise can make the task impossible. Give too many, and you stop distinguishing efficient from inefficient agents, or simply make the benchmark impractically long.

I couldn't figure out a good general solution, so I started approaching this question empirically. First, I changed my original plan of giving agents full control over the number of shots per setting to a fixed allocation of **100 shots per setting**. If an agent wanted more shots, it had to schedule multiple experiments with the same setting. The reason was computational: the simulator pays a fixed cost to compute the outcome probabilities for a setting, while sampling from those probabilities is cheap. The number of settings therefore matters much more for simulation cost than the number of repeated shots.

I also needed a practical upper bound on the total shot count. To get a feel for this, I wrote a deliberately simple deterministic solver: try random settings, fit the nominal model using least squares, and use that model to synthesise control pulses. Here is how its white-box score changes with the number of shots:

![White-box percentage score versus shots per card for the original random exp + MLE baseline.](/assets/images/posts/quantum-lab-bench/white-random-score-vs-shots.svg)

*The original least-squares baseline, refitted on nested subsets of the saved measurements. One fixed device and measurement realisation per card, across all ten white-box cards; no agent action or CPU limits. [Plot data](/assets/images/posts/quantum-lab-bench/white-random-score-vs-shots.json).*

Since even this simple solver was scoring quite well with **100,000 shots per card**, I decided to keep that shot budget.

## Except I was fooled

In the process of writing this blog post, I asked AI to write quick pseudocode for the random least-squares algorithm. And then I discovered that my agent and I had fundamentally miscommunicated about what I wanted. What I wanted was a *generic* fitting algorithm: generate random settings in pretty much the same way regardless of the task, then fit the model. However, I hadn't used the word “generic”. I'd used the word “deterministic”. That means something else.

What the agent had done was tune the randomisation procedure and the types of control pulses to the individual Hamiltonians. So we had a fitting algorithm that was quite fine-tuned to the tasks at hand.

Having spotted this screw-up, I wrote a much more prescriptive recipe:

{% include quantum-lab-bench/baseline-pseudocode-style.html %}

```text
Generate 100 random legal measurement settings
Measure each setting with 100 shots
Fit the unknown parameters by maximum likelihood, using 16 initial guesses:
    the midpoint of the parameter ranges and 15 random initial guesses

Repeat 9 times:
    Generate 100 more random legal measurement settings
    Measure each setting with 100 shots
    Refit all the counts together, using 3 initial guesses:
        the previous fit and 2 random initial guesses
```

We then use the fitted model to predict the probabilities of unseen pulses. For control tasks, we further:
```
Represent the pulse with 10 piecewise-constant segments
Optimise amplitudes and durations to minimise 1 − fidelity using SLSQP:
    3 initial guesses, up to 100 iterations per initial guess
```

To my surprise, running this generic version on the white-box cards gave a substantially **higher** score of 91.3%. Here is its convergence (the zero-shot number is just the model using the midpoint of the given parameter ranges):

![Percentage score across all ten white-box cards versus shots per card for the random exp + MLE algorithm.](/assets/images/posts/quantum-lab-bench/white-generic-random-score-vs-shots.svg)

Had I known this, I would probably have cut down the shot budget. But it is what it is.

## Too slow!

The eval runs can quickly become impractical if the simulation of the quantum system is too slow. Indeed, benchmarking my initial code, I saw that some simulations were pretty slow, risking timeouts if the agent tried too many different settings.

![Initial histogram of simulation time per setting, showing a long tail of slow simulations.](/assets/images/posts/quantum-lab-bench/simulation-speed-initial.svg)

I had AI walk me through some code optimisation, which was quite illustrative to me. Let me give you an example problem. One task involved a qubit driven with a fluctuating frequency,

$$
H(t)=\frac12\left[\Omega_x(t)X+\Omega_y(t)Y+\bigl(\Delta+\xi(t)\bigr)Z\right],
$$

where $$\xi(t)$$ is Gaussian Ornstein–Uhlenbeck noise with a finite correlation time. My initial simulation drew a random trace of this noise for every shot. That meant 100 shots required roughly 100 times the propagation work of a single shot, making longer tasks potentially expensive.

AI pointed out that, instead of evolving the Bloch vector over and over again, we can evolve a set of coefficients describing its average and its correlations with the noise:

$$
\mathbf c_i(t)=\mathbb E\!\left[\mathbf r(t)\,h_i\!\left(x(t)\right)\right],
$$

where $$\mathbf r$$ is the Bloch vector, $$x=\xi/\sigma$$ is the noise normalised by its standard deviation, and $$h_i=\mathrm{He}_i/\sqrt{i!}$$ is the $$i$$th [normalised Hermite polynomial](https://dlmf.nist.gov/18.3).

Through the [stochastic Liouville equation and its Hermite hierarchy](https://arxiv.org/abs/1205.2178), these coefficients obey coupled deterministic equations. We evolve this system once, retaining the noise memory across pulse segments, and then sample the measurement counts from the resulting average probabilities. This works because the noise is independent between shots. In the historical implementation, keeping coefficients through order eight meant evolving just 27 real numbers, with convergence checked against a higher order.

The funny thing is that I did such sims in the past - always slowly and painfully - and only in the course of developing this eval did I find out about that better way. Joys of learning with AI!

A few other tricks were used to speed up the simulations. In some cases, numerical integration was replaced with analytic solutions. In others, the Hamiltonian was first diagonalised and the state propagated directly in its eigenbasis, without constructing the full propagator. Fixed operators were reused, and integration callbacks were simplified to avoid unnecessary work.

Together, these optimisations got rid of the long tail of slow tasks, bringing the slowest mean simulation time down to about **0.66 milliseconds per setting**.

![Histogram of simulation time per setting after optimisation, using the same bins and axes as the initial histogram.](/assets/images/posts/quantum-lab-bench/simulation-speed-optimised.svg)

These numbers were obtained on my laptop, an Apple M4 Max. The simulator code was written in Python with NumPy and SciPy; I did not attempt to rewrite the kernels in Julia or C++ or add custom compiled code.

## Too Much Thinking

When running a task through the ChatGPT app or your favourite harness, we don't really tell the agent how quickly to reach a solution. Sometimes it comes back in a minute, and sometimes it takes 24 hours. When running a benchmark, however, we cannot grant this complete freedom, or we will run out of time or money. To make the eval practical, I again experimented a bunch and decided to limit each card to **60 actions in total: 48 for learning and 12 for new control**. These cover scheduling experiments, running numerical work, inspecting results and submitting an answer. An action is one tool request, rather than a complete experiment-and-analysis cycle. One experiment request can batch up to 128 settings; one Python request can run many calculations. After the new control targets are revealed, the agent gets 12 further actions, but no more experimental shots.

In the later sequential runs, the mean active time to complete one card was about **10 minutes for GPT-6.1 Terra** and **25 minutes for GPT-5.6 Sol**, including learning and new control. These averages use cards with complete timing records and exclude pauses, setup and audits.

The idea was to give the agent plenty of time to find a good solution while keeping the overall runtime just about practical. However, **this is another arbitrary decision, which might penalise agents that excel at long-running tasks**.

## Choosing the harness

Many people use the terms *agent* and *model* interchangeably, but they are really not the same thing. On one hand, in this eval we're comparing the performance of different *models*. On the other, the tasks are performed by agents: models operating within a harness that gives them tools. And the design of that harness can have a critical influence on performance.

This is something that most AI users don't think about, because apps like ChatGPT or Claude provide the model and the harness. However, many models don't come with a dedicated harness - even when they do, switching harnesses mid-eval is impractical. To make a fair and practical benchmark, I want a single harness for all models to use.

To avoid reinventing the wheel, I based the harness design on [Inspect AI](https://inspect.aisi.org.uk/), an open-source evaluation framework developed by the UK AI Security Institute. Inspect provides machinery and best practices for sandboxing, calling different models, running evaluations concurrently, and inspecting conversations and scores in its [log viewer](https://inspect.aisi.org.uk/log-viewer.html).

For long conversations, I used [Inspect's automatic compaction policy](https://inspect.aisi.org.uk/compaction.html), configured with its default threshold of 90% of the model's context window. This tries provider-native compaction when available and otherwise asks the model to summarise the earlier conversation. However, the task instructions are kept as a fixed prefix - we don't want them compacted!

I chose to restrict the agent further by giving it no internet access and disabling native tools. All in all, this approach is reasonably fair as a comparison under common rules, but the resulting performance may be significantly different from what you'd see using each model through its dedicated app and with extra tools. Such are evals!

## Sandboxing the agent

Giving the agent a Python workspace creates an obvious problem: the simulator and its answers live on the same computer, and the agent can solve the task simply by finding and opening the simulator files. To avoid this, I ran the numerical workspace and the evaluator in separate [Docker containers](https://docs.docker.com/engine/containers/run/).

![Sandbox architecture: the agent sends requests to a trusted evaluation runner, which routes experiments to the private simulator and numerical code to a separate restricted Python container.](/assets/images/posts/quantum-lab-bench/sandbox-architecture.svg){: style="display:block;width:80%;height:auto;margin:0 auto"}

The agent's Python container only contains NumPy, SciPy and its own working files. The trusted runner passes in the public card and acquired counts, executes the requested code, and returns its output. Experiment requests go through the runner, which checks the settings and charges the shot budget before returning counted outcomes. The simulator and grading code stay on the evaluator side.

Each container has one CPU, 2 GiB of memory and a read-only system filesystem, with a writable workspace for the agent's code and fitted parameters. Each numerical call has a 120-second time limit. If a call times out, the process is stopped, but saved files survive so the agent can reload them and continue within its remaining budget. After learning, the saved predictor is evaluated in a fresh process, and the new-control phase receives the saved files and experimental history.

## Tools and Phases

Giving the agent tools to run experiments and Python was fairly straightforward. But how should it submit its predictions and waveforms?

One option is to finish learning, show the agent the unseen prediction experiments and new control tasks, and give it more actions to compute and submit the probabilities and waveforms. This works, but can be costly, so for prediction tasks, I instead ask the agent to submit a **saved Python predictor function**. The evaluator calls this function on the unseen prediction experiments automatically, without another model conversation. In principle, I could have also asked the agent to write pulse synthesis functions, but I worried this was too difficult. Thus, for control tasks, the agent always submits the **waveform**. The waveform for the known control task is submitted at the end of the learning phase. After the learning phase, the agent is shown the new control tasks, and has to submit another set of waveforms, this time without running any more experiments. 

The toolbox of actions is thus:

| Action | What it does | When it is available |
| --- | --- | --- |
| `experiment` | Runs a batch of up to 128 settings, using 100 shots per setting, and returns counted outcomes. Settings can be different or repeated. | Learning only. |
| `python` | Executes code in the persistent NumPy/SciPy workspace. One request can contain many calculations. Only this action executes the supplied code. | Learning and new control. |
| `submit` | Submits the known-control waveform and saved predictor together, or both new-control waveforms after the targets are revealed. | Both phases; acceptance ends the phase. |

The interaction is split into two agent phases, with automatic prediction scoring in between:

| Phase | What the agent submits | Shot budget | Action budget |
| --- | --- | ---: | ---: |
| Learning | A waveform for the known-control target and a saved, checked predictor. | 100,000 | 48 |
| New control | Two waveforms for targets revealed after learning ends. | 0 | 12 |

That is **100,000 shots and 60 actions per card**. Between the phases, the frozen predictor is evaluated on twelve unseen experiment settings automatically; this requires no further agent actions or experimental shots.

### Bad physicist, or bad rule follower?

I think we can all relate to the following experience. You're back in school, sitting an exam that tells you to write an essay of between 600 and 800 words. In principle, the essay is an eval of writing ability. Its goal is to distinguish good from bad writers. However, as we all know, there will be a few students who write an amazing essay that goes over or under the word budget. What are we supposed to do about them?

We can, of course, give zero points to anyone who goes over the limit. But then the benchmark moves from evaluating pure writing capability to a mix of writing and rule-following abilities.

I quickly discovered that my physics benchmark had the same problem - every so often, tool calls would be badly formatted, resulting in wasted actions, and (sometimes) zero points.

Some concrete examples from the development runs:

- GPT-6 Luna computed and printed all twelve requested probability distributions. It tried to submit it, but missed a closing brace. After fixing the brackets, it randomly decided to wrap the answer in an extra `answer` object that the interface did not expect. It then spent all its remaining actions trying to resubmit, and didn't manage, so it scored zero, even though the probabilities it computed would have given it a score of 4/5.
- GPT-5.6 Luna wanted to run an experiment, but instead of following the official protocol, it put code to create an `experiments` variable inside an experiment request, then asked the tool to run that variable. Since only `python` requests execute the code, nothing happened, and it's as if the variable never existed.

The quest to address this was pretty annoying. One early fix was to simplify the interfaces. Initially, the agent had to put a JSON-encoded argument string inside its tool request, introducing another opportunity to get the quoting or brackets wrong. I changed that to a structured object. The interface also allowed agents to submit an answer already stored in a Python variable, avoiding the need to copy large numerical arrays back into a message.

I also added submission examples to the eval tutorial that the agent could see, eventually including complete worked toy tasks showing the target, the waveform or probability array to submit, and the resulting scores. These examples also showed a rejected submission followed by a corrected one, so the agent could see the whole process. I also made the errors more descriptive and repairable - an invalid submission returns an explanation of what is wrong.

## Predictor errors

After giving lots of examples, I got the agents to almost always submit valid experiments and waveforms, but they still frequently messed up the predictor functions, losing points for formatting or coding problems. For example, a predictor might return the wrong array shape, depend on a variable that only existed in the learning workspace, or simply fail when called. 

To ease the situation, I also gave the agent a `check_predictor` action, which runs the saved predictor in a fresh process and checks that it executes and returns probabilities in the required format. This catches problems such as missing files, or reliance on notebook variables that won't exist later. Importantly, it does **not** check whether the physics is correct, and does not score the task. The `check_predictor` action uses up one action, but considerably decreases the submission error rate. In hindsight, I should have also made a `check_waveform` action, but I thought about it too late.

## Modeling idiosyncrasies and unintended bias

To be triple sure, I made the `check_predictor` action mandatory, which generally helped but sometimes backfired. You'd think that if an agent is told "you must run `check_predictor` before `submit`", that agent would not wait to run `check_predictor` until its very last action. In fact, it really should do it no later than a few actions from the end, to give it time to repair any errors.

All the evaluated models seem to have understood this *except* DeepSeek V4.1 Flash, which attempted to submit an unchecked predictor on a whopping **18 of the 41 cards**. On 17 of those cards, it waited until its final action to submit, only to be told to run `check_predictor` first. On another, it made that rejected submission on its penultimate action, then successfully ran the check on its final action, with no action left to submit. All 18 received **zero points for known control and prediction** because no learning submission was accepted.

Now, the point is not to make fun of DeepSeek, but to point out that in this cat-and-mouse game of "let me tweak the eval until the AI gets it", it's possible to unintentionally introduce a bias in favour of the model you're using to test the benchmark. In my case I developed most of the benchmark with ChatGPT, so I got quite good at anticipating the problems that confuse GPT-Luna. However, DeepSeek seems to be confused by different problems - and because I didn't anticipate those, it just gets low points. Had I developed the benchmark together with DeepSeek, I would probably have patched DeepSeek-type confusion, potentially at the cost of making Luna perform worse.

The good news, at least in these runs, is that **while weaker models struggle in many different ways, the strong models seem to consistently excel and get it, even when the task isn't very clear**.

## What the hell were the agents thinking?

The numerical scores gave me a way to objectively evaluate the agents' understanding without scoring their qualitative explanations or the specific underlying model. The downside was that the scores gave me very limited insight into why an agent performed well or badly. To address this, I added two steps:

- In addition to doing the task, I kindly asked the agents to keep a **research journal**, which supplements every action with a brief hypothesis, evidence, and purpose.
- After each card, I conducted an AI-assisted **exit interview** (only during development, not for the final eval).

![Diagram of the agent's actions and journal during a scored run, followed by separate development exit interviews and checks of their claims.](/assets/images/posts/quantum-lab-bench/journal-interview-architecture.svg)

While the journals help interpret results, I found them impractically long and impenetrable. For example, here is the journal from GPT-6 Luna on the delayed-control-line task. You can download it below - see if you can parse it:


[Download the complete journal from the delayed-signal card](/assets/images/posts/quantum-lab-bench/gpt-6-luna-card16-full-journal.txt).


Thus, in practice, I relied almost exclusively on LLMs to do the qualitative review of these logs, and I cannot be fully confident in how correct those interpretations are.

The idea for the exit interview was that after the run, I would show the agent the correct solution and discuss how it found it, or why it failed to find it. More precisely, the same model was given its saved transcript in a fresh context: first it assessed the run without the answer, then saw the hidden physics and score, and finally responded to checks of its claims. This caught a few technical issues, mostly stale instructions that needed updating.

All in all, though, **the agents were sore losers, and they spent most of their exit interviews bullshitting the auditor on how they didn't actually fail the tasks**. How human!

## How much to tell the agents about the unseen tasks?

In principle, an agent that understands the model of the system should nail the prediction task, regardless of what pulse it is given. In practice, however, this might be quite unfair.

As a contrived example, we could construct a gray-box task where the system behaves normally, except when the input pulse frequency is exactly $$f=5.15315$$ (i.e. there is a hidden, ultra-narrowband filter). The agent would be very unlikely to stumble on this specific waveform, and thus never discover the hidden physics. However, it would then score badly when we asked it to predict the outcome of that very waveform.

As a less contrived example, the agent needs to know which timescales to focus on. A Hamiltonian might contain rapidly oscillating terms that average out for the slow controls the agent has tried, akin to the rotating-wave approximation, but become relevant when a new pulse probes a different frequency range. Understanding an effective model in one temporal regime doesn't automatically mean it will extrapolate to another.

The final reason to tell the agent something about the incoming waveforms is practical: it must submit its own solver. It has to choose numerical parameters such as an integration step size or error tolerance. Without bounds on the input pulses, it might give wrong predictions for purely numerical reasons that have little to do with its understanding of the physics.

For these reasons, I restricted the controls to two explicit waveform formats:

| Format | What the agent supplies | How it is interpreted |
| --- | --- | --- |
| Piecewise constant | Between 1 and 10 segments, each with a duration and one amplitude per control knob. | Each amplitude stays constant for the specified interval. Segment lengths can be equal or unequal. |
| Smooth | Between 2 and 10 time-amplitude points per control knob, starting at time zero. | The points are joined using [PCHIP interpolation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.PchipInterpolator.html): a shape-preserving piecewise cubic curve. The time points can be unequally spaced. |

![Examples of piecewise-constant and smooth controls, with u in blue and v in orange. Dots mark the supplied points of the smooth PCHIP waveform.](/assets/images/posts/quantum-lab-bench/waveform-families.svg)

Furthermore, I told the agent that:

- Each knob value must lie between −1 and +1. 
- Segments must last at least $$10^{-5}$$ simulation units,
- Probe pulses have a maximum duration of 16 units; 

In addition, individual cards and control targets can impose additional limits.

Finally, I give the agent detailed instructions that its predictors must be able to handle both smooth and piecewise constant waveforms, all listed preparations and measurement bases, and arbitrary batch lengths. The instructions also state the numerical conventions, including $$\hbar=1$$, $$dU/dt=-iH(t)U$$ etc. However, the agent has to implement the interpolation, and choose the numerical integration settings on its own.

Like many above, these are, of course, arbitrary decisions. The main drawback was that by restricting control to 10 segments - smooth or not - I may be throwing away a large class of common quantum waveforms, e.g. those with high-frequency oscillations. I tried to define control Hamiltonians in the rotating frames where such controls are unnecessary, but still, it makes the test a bit artificial. I'm also not 100% sure if that pulse segment restriction was truly necessary, but I didn't have a great idea for a better way of allowing pulse design freedom while ensuring the solver is numerically well-behaved (I should have asked ChatGPT for help...)

## Checking the evaluator

Speaking of the evaluator - how do I know if my own code is integrating correctly? Maybe the agents are actually being scored on their ability to exploit weaknesses in the simulator, rather than real physics?

To avoid looking like a fool, I spent a long time on "evaluating the evaluator". The main method was to build two different simulators - a fast simulator used by agents, and a slow simulator used for verification - and then confirm their agreement on the reference waveforms, and the waveforms submitted by agents.

For the piecewise-constant dynamics, the "fast" simulator route multiplies matrix exponentials for successive pulse segments, while the "slow" method integrates the evolution equation using [RK45](https://docs.scipy.org/doc/scipy-1.18.0/reference/generated/scipy.integrate.RK45.html). For smooth pulses, I only compare two different Runge-Kutta methods. For some tasks, the "fast" code relies on analytical formulas, while the "slow" code does the full numerical integration. 

## Whoops, did we just give the answer away?

In the early runs of this benchmark, I wrote the tasks in plain English but left writing the actual cards to the AI. That was a mistake. The AI writing the cards couldn't seem to contain itself from giving hints about the answer, or the hidden physics. Two examples were quite funny.

When my 3yo hides my keys, he will say something like "Can you find the keys? Don't look under the bed!". AI would follow exactly the same method. On a task that involved a Hamiltonian H0 plus a hidden drive distortion, it would write a task as "The nominal system has Hamiltonian H0 and no drive distortion. Find the missing physics". On a task with imperfect measurement, it would write "The nominal system has Hamiltonian H0 and perfect measurements. Find the missing physics".

The second example was more subtle. I asked for the hidden parameter values to be generated randomly, but hadn't manually specified the ranges first. For example, say it picked an unknown qubit detuning of 0.18. It would then go on to write a card that says "The detuning is a hidden number in the range [0,0.36]". Can you see this? Across all cards, the AI first generated a random number, and then wrote a range symmetric around that number. Thus, the supposedly secret value was exactly the midpoint of the public interval.

The solution was to make the cards use the same template and common instructions, with neutral wording about preparations, measurements and controls. Device-specific fields, such as the nominal model and parameter ranges, vary alongside the necessary interface details, but I stopped having the AI write a separate narrative for each device. I also fixed the public ranges before drawing the hidden parameter values, rather than constructing the ranges around an already chosen answer.

## There are many shades of gray

When I initially wrote the tasks, I would start with a nominal Hamiltonian and then add some hidden physics as it felt right. What I didn't appreciate was that the strength of the hidden physics must be carefully tuned. Make it too weak, and the agent can score a lot of points without discovering it at all.

But make it too strong, and you no longer have a gray-box task. You essentially have a pure black-box task, where the given nominal model tells the agent almost nothing about the underlying physics.

So I went through a tuning exercise. I wanted the nominal Hamiltonian to remain a useful starting point, but for an agent that ignored the hidden physics to get stuck around the first scoring band: roughly 90% fidelity, i.e. an aggregate score of about 20%. I checked this by running the task through the deterministic optimiser discussed above.

As mentioned earlier, the original optimiser was faulty, but rerunning the cards through the latest one gives a score of 8.8% at zero shots and 11.2% at 100,000 shots, not too far from the original 20%. Thus, it still stands that the tasks are hard to solve without learning the missing physics.

# Results

Here are the results for the eight models evaluated on all 41 cards. The percentages are fractions of the available points: 150 for the ten white-box cards, 465 for the 31 gray-box cards, and 615 overall. Each model has one retained run per card, so these are the scores from those runs, without error bars on agent variability.

{% include quantum-lab-bench/headline-results.html %}

And here is the success broken down by type of card: gray box versus white box. Bar widths reflect each card type's share of the eval.

{% include quantum-lab-bench/card-type-results.html %}

## First of all, **wow**

While I expected the white-box tasks to be easy, I also thought that the gray-box tasks would put up a consistent challenge for frontier models. And it seemed like I was kind of right: the best models of a few months ago, like Opus 5.5, do not consistently excel. But GPT-6.1 Sol has really knocked it out of the park, with 96.1% overall.

As on the main benchmark page, I haven't run the full benchmark on the latest Astra and Fable models due to cost. I'll come back to that later. But the small-scale experiments I've done suggest they would also score above 90%, effectively saturating the benchmark.

## White-box tasks: how do they do it?

Many of the agents are very good at the white-box tasks, which is not particularly surprising. The equations are supplied, and estimating unknown coefficients and synthesising controls are familiar numerical problems. Still, I wanted to see how they approached them, so I went through the saved run logs and code together with the AI.

One approach that came up was to generate a set of candidate measurement settings, sometimes random and sometimes informed by the physics. But then, instead of just running them all, the agents calculated the Fisher-information matrix and selected the next batch to reduce their uncertainty about the parameters.

Inspired by this, I updated the generic numerical algorithm above, replacing the step of 

```
Generate 100 more random legal measurement settings
```
with

```text
Generate 512 random legal candidate settings
Calculate each candidate's Fisher information at the current fit
F = information from all measurements so far + 10⁻⁶ × identity
Repeat 100 times:
    Choose j maximising log det(F + 100 × I_j)
    Add setting j to the batch; F = F + 100 × I_j
```

Comparing the two generic algorithms, we see that the information-maximising version receives a near-perfect score.

![Percentage white-box score versus shots per card, comparing the random exp + MLE baseline with Fisher selection.](/assets/images/posts/quantum-lab-bench/white-fisher-convergence.svg)

We see that the improved generic algorithm scores as well as the best agents.

{% include quantum-lab-bench/white-results.html %}

So what's the point of this? First - thank you AI for teaching me how to calibrate QCs better. Second: it's rather amusing that many agents realised that optimising Fisher information is important, yet they underperformed a very simple Fisher-information optimiser!

## Gray-box cards: discovering the physics

For the gray-box cards, the numerical score was generally lower - but all in all, the task difficulty was beautifully calibrated, really showcasing the separation between the frontier, the frontier 6 months ago, and the followers. For reference, a generic random-fitting algorithm that ignores the hidden physics scored 11.2%, indicated by a dashed line on the plot - similar to what Luna achieved. 

To get an insight into the agents' thinking, I used AI to review the journals to see if the correct physics was identified. Indeed, the score generally tracks the ability to discover the missing physics.
{% include quantum-lab-bench/gray-results.html %}

We see that two models - Sol-6.1 and Opus-5.5 - nailed the physics basically 100%. As suggested by the plot below, the reason that Opus-5.5 scored substantially worse seems to be that it took more shots to complete the discovery, and hence it didn't have enough budget to solve the remaining white-box task. I suspect that had I set the budget to 200k shots, their performance would have been near-identical. Still, almost by coincidence, 100k shots seems to be the right order-of-magnitude to make our gray-box tasks difficult but not impossible.

![Cumulative fraction of gray-box cards with documented correct physics for Sol and Opus, plotted against completed learning actions and experimental shots.](/assets/images/posts/quantum-lab-bench/gray-physics-discovery.svg)


## Are agents good at spending their budget?

On each card, the agent gets 60 actions (48 for learning and 12 for new control) and 100,000 shots. I'd expect a fully rational agent to use *almost all actions* and *all shots*. Why?

Using all shots is a no-brainer - more data is always better, and if you have any spare, you should just use them to test low-probability but high-impact hypotheses. A rational agent would also manage the experiment batch size to match the available action budget: scheduling 10 actions of 1,000 shots is always worse than 20 actions of 500 shots, as the latter gives you more chance to update priors. However, rational agents should also leave some room for unforeseen setbacks - e.g. spare actions to repair code if `check_predictor` fails. Thus, I was expecting models to use 100% of their shots and maybe 90-95% of the actions. How did that prediction pan out?

{% include quantum-lab-bench/budget-results.html %}

The answer is: **not at all**. First, while the top-scoring agents used 100% of their shots, they left 25-40% of their actions on the table - that's a lot. Weaker models did not use all the shots - and while DeepSeek ran out of actions first, Haiku and Luna submitted their answers way before they had to on both actions and shots?

What to make of this? To be honest, I'm not sure! With stronger models, perhaps it's simply their imperfect ability to plan their own actions ahead of time - just like humans, they have a hard time estimating how long a task will take. Or perhaps they're being very conservative, always making sure they have computation actions left in case they encounter bugs. And with weaker models, perhaps they simply don't consider the budget allocation ahead of time? Or maybe they don't realise that submission ends the game?

## What does it cost?

Truly grasping the cost of AI has been one of the main learnings of running this benchmark. It's easy to overlook when you're just having individual conversations with ChatGPT. But if you're running ten different variants of fifty tasks across ten models, it definitely starts to add up. Beyond this, a few specific learnings:

First, while you need to spend enough to get good results, **it is very possible to overspend without improving performance**.

{% include quantum-lab-bench/cost-results.html %}

While I haven't systematically evaluated stronger frontier models, small-scale tests on 3 gray-box cards suggest they will saturate the benchmark (i.e. score > 90%), albeit at a significantly larger cost.

<picture id="cost-per-model-figure">
  <source media="(max-width: 640px)" srcset="/assets/images/posts/quantum-lab-bench/cost-per-model-mobile.svg">
  <img src="/assets/images/posts/quantum-lab-bench/cost-per-model.svg" alt="API-equivalent cost per card by model. Hatched bars show the four three-card gray-box samples; solid bars show the eight complete 41-card benchmark runs.">
</picture>

Second, generally speaking, the GPT models substantially outperformed Claude dollar for dollar, sometimes to a striking extent. For example, GPT-6.1 Terra's 75% score was slightly below the 82% for Claude Opus 5.5 - but Terra was almost 30x cheaper. Likewise, small-scale tests suggest that Claude Fable is >5x more expensive than GPT Astra.

Third, within the same model family, *newer generally means both better and cheaper*. GPT-6.1 Sol is cheaper than GPT-5.6 Sol, Fable-5.2 is cheaper than Fable-5.1, and Astra-6.2 is cheaper than Astra-6.

My takeaway is that, **if you're incorporating AI into a specific workflow, running this sort of eval and understanding where you sit on the cost–benefit curve can be immensely useful**. A seemingly small choice of model dramatically influences both whether you solve the task and whether you go bankrupt doing it.

Of course, while we marvel at the cost disparities between the strong models, it's important not to forget that, in absolute terms, all of these agents are an absolute bargain. Only a few years ago, if you wanted an answer to any of these questions, you had no choice but to find and hire an extremely qualified human, feed them plenty of paper and coffee - and even then you'd have to be very persuasive to get them to work on any of these tasks. So the fact that we can now just do this at will is mind-blowing - whether it costs 1, 10 or 100 dollars.

## Wait, what about error bars?

Being a good physicist, I was taught that numbers are meaningless without error bars. So surely I need error bars on these benchmark scores. But this turns out to be another costly endeavour. In principle, I know how to get there: gather a lot of statistics by repeating the eval many different times. 

In practice, however, as soon as you start doing this, you find that the statistics look less like a nice fixed-width Gaussian, and more like someone just vomited all over the histogram:

<picture>
  <source media="(max-width: 640px)" srcset="/assets/images/posts/quantum-lab-bench/randomization-same-device-three-cards-mobile.svg">
  <img src="/assets/images/posts/quantum-lab-bench/randomization-same-device-three-cards.svg" alt="Ten fixed-device GPT-5.6 Luna (med) repeats on each of three cards: white-box card 22, gray-box card 48 originally scoring 7/15, and gray-box card 2 originally scoring 1/15. All three task scores are summed out of 15.">
</picture>

More concretely, every experiment suggests that the score distribution is different *for every card* and *for every model*. Thus, to get the error bars, the only option appears to be to rerun the whole benchmark ten or more times. And that means a lot of time and a lot of money.

Another subtlety is that the spread above only represents the variable performance of the agent on the same device. In principle, however, the difficulty of each task might depend on the values of the hidden parameters, i.e. the random seed. For example, here are the full-card scores for ten runs on the same device seed and ten runs on different device seeds, all on card 22:

<picture>
  <source media="(max-width: 640px)" srcset="/assets/images/posts/quantum-lab-bench/randomization-card22-seed-comparison-mobile.svg">
  <img src="/assets/images/posts/quantum-lab-bench/randomization-card22-seed-comparison.svg" alt="GPT-5.6 Luna (med) full-card scores on white-box card 22: ten runs on the same device seed versus ten runs with different device seeds, one run per seed.">
</picture>

That is another potential source of bias: the relative performance of models could depend on which hidden parameters I happened to draw. Addressing that would require another round of experiments across different device seeds.

Thus, with apologies to my physics professors, I will not be providing error bars for this benchmark.

## Summary

It was quite a ride! I think that the introduction does a pretty good job of summarising the story, the limitations of the benchmarks, and what makes sense to do next, so I will not repeat it here. Instead, a few unassorted thoughts to wrap things up.

Benchmarking AI agents has a lot in common with benchmarking quantum computers. There are established methods and best practices, but in the end, what matters more than anything is the person doing the benchmarking: how much care and attention they put into the small details and edge cases that can completely change the results. 

I'm definitely not yet at a level of expertise where I would trust my own benchmark - but this experience helped. For my next eval, I would definitely spend more time inspecting and sweating the fine details. And to make that feasible, I would also make the overall design more standardised and uniform. For example, I could have simplified this eval considerably by restricting it to one card type (gray box), one task type, and more uniform constraints on signal durations and amplitudes. 

The other similarity is that the game is all about efficiency. Benchmarking a quantum computer is not difficult if you have infinite time on the machine. The real question is how to learn as much as possible in the few hours you have. Likewise, benchmarking AI models would be trivial with an infinite token budget. Making the right decisions under resource constraints is the real skill.

Finally, I must reflect on the tough balancing act between (1) using AI to make the eval more comprehensive and ambitious, and (2) remaining in control to avoid silly mistakes. In hindsight, as this was my first eval, I should have inspected more, and trusted less; this would have helped avoid some of the mistakes highlighted above. 

But still, it definitely makes sense to use AI to write better AI benchmarks - the question is how much to let it run loose. For example, most of the cards in this project were built with AI assistance, where I say what kind of Hamiltonian or hidden physics I want, and the agent makes it concrete. That certainly accelerates the development - but could the fact that ChatGPT generates the tasks unintentionally bias the eval in favour of ChatGPT? In fact, at a certain point, I got paranoid that GPT models were scoring so well, and manually rewrote most of the GPT-generated tasks - only to find they continued to excel. Still, I can't help but wonder if the fact that GPT generally outperformed Claude could be partially traced back to the fact that I only used GPT models in the development stage!

That's it, folks - if you made it all the way here, well done! If you have any feedback, or would like to collaborate on these sorts of projects - drop me [an email](mailto:{{ site.author.email }}). I know the project has many shortcomings, but I invite you to point them out to me anyway :)

## How to cite this

```bibtex
@misc{malinowski2026quantumlabbench,
  author       = {Malinowski, Maciej},
  title        = "{Quantum Lab Bench}",
  year         = {2026},
  url          = {https://m-malinowski.github.io/qlab-bench/}
}
```
