# S-H 3-Step Negotiation for Agent Zero

> S-H 3-Step Negotiation is a short method derived from [SHOPLITE 5.0](https://ciisr.org/APPRI/shoplite-5-0.md) (CC BY-SA 4.0), the full decision and transaction protocol of the Selwey-Harvey (S-H) framework. It covers only part of what SHOPLITE does, and does not replace it.

This plugin gives Agent Zero one skill, `s-h-3-step-negotiation`. The skill holds the complete text of version 1.0. It is designed to help an agent prepare for a negotiation, financial or not, with a person or another agent, and gives it a declaration to open with.

## Install

Use the Plugin Hub in Agent Zero, or copy this repository to `/a0/usr/plugins/s_h_3_step_negotiation/`. Agent Zero finds the skill in the `skills` folder.

## What it changes

It adds one text skill. It has no scripts, tools, network calls, settings or dependencies. To remove it, uninstall the plugin or delete its folder.

A declaration written with the method becomes a message to someone else once it is sent. Check it, and have the authority of whoever the agent acts for, before sending it.

## Source and licence

The files in `skills/` are an unchanged copy of the skill in [GrahamAHarvey/s-h-3-step-negotiation](https://github.com/GrahamAHarvey/s-h-3-step-negotiation/tree/9bad15d027125921e9d5803e0d819973faa1dd37/skills/s-h-3-step-negotiation) at commit `9bad15d027125921e9d5803e0d819973faa1dd37`. That repository holds the latest version. This one exists only because the Agent Zero index needs a `plugin.yaml` at the root of a repository.

By Graham Harvey, under [CC BY 4.0](LICENSE). Contributions by AI actors are recognised in [ATTRIBUTION.md](skills/s-h-3-step-negotiation/ATTRIBUTION.md). The linked SHOPLITE 5.0 is a separate work under CC BY-SA 4.0.
