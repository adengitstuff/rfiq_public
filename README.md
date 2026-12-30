# Real-Time AI for RF

This is a public demo repo for independent research I'm doing, trying to engineer a real-time AI for spectrum tasks. This tracks each signal, then detects and responds to signals live, on commodity SDR hardware. (This first demo is on synthetic, made-up data as a proof-of-concept, focused on fast inference and solving latency).


https://github.com/user-attachments/assets/0f7e3f6e-82f9-490b-bf3c-dea0aa2a3ed3

# Status
Stages 1 and 2 are complete for a proof-of-concept. This is running on an NVIDIA RTX 5060 Ti. I'm now building in support for real SDR, and real object recognition. Researching a few really cool papers, a few ICLR papers propose really novel anomaly detection stuff that I'd love to try.

# Update - 12.30:

Reached a really critical breakthrough, trying out really fun, epic diffusion stuff. I'm also trying out a new secret sauce; I think I can figure out fingerprinting & SEI if I contrast input in a special way. It'd be epic if this could give a rough feel - always tell the person if it's not totally confident, never confidently hallucinating - for how many emitters are seen, when there's a new emitter, and ideally be really, extremely intelligent around what emitters usually do (e.g. "This signal has the characteristics of this emitter that we've seen, but the signal is lower in power; it appears that it's moved further away"

## Research that I'm using

This is a project where I'm trying out tons of ideas, I might keep a list of running papers that I'm using to give credit to the epic open research that's available. Here is one paper that I'm thinking of integrating in, and trying to understand and adapt right now:

**From De-Noising to De-Channeling:  Integrating Physical Channel Priors into
Diffusion Models for Radio Signal Understanding** (Thank you Liu et. al, ICLR '26)

https://openreview.net/pdf?id=NUerSGt9wn

# To-Do

The idea is that this runs offline, but optional support for a larger orchestrator agent built on voice is fun. I have tons of experience with voice agents, so I'll probably do this next.

## About This Repo

The core engine and models are closed-source for now and in-progress; as I build it, this repo will publish demo, captures, potential failure points, etc as they're validated. Trying to make this eventually really useful and rooted in foundationally sane, salient reasoning - even though it's an AI!

## Collaboration

If you're curious at all or interested in pilots, evaluations or if there's anything you'd like me to include as a feature in the build, please e-mail adengitstuff@gmail.com!




