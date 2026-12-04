+++
title = "Sheep Herd RL"
description = "Does clustering emerge from individual foraging pressure alone, with no reward for staying together?"
date = 2026-07-08
weight = 8

[extra]
thumbnail = "food_N10_F10.mp4"
tags = ["Python", "Reinforcement Learning", "Gymnasium", "Stable-Baselines3", "Collective Behavior"]
+++

*This project is supported by the [Hanna Neumann Fellowship](https://mathplus.de/news/mathplus-hanna-neumann-fellow-2024-zahra-mokhtari/) (2024, MATH+ Berlin Mathematics Research Center) and is still ongoing.*

## Problem

Do foraging agents cluster together only because clustering is rewarded, or can spatial clustering emerge from individual foraging pressure alone? I test this with no cohesion or social reward term at all: agents are trained only to eat.

## Approach

A single shared reinforcement-learning policy (DQN: MLP policy network, experience replay, target network) drives many independent agents foraging on a shared, depletable one-dimensional resource with periodic boundaries. Agents can occupy the same cell freely, with no collision or crowding penalty. The policy is trained on a compressed single-agent proxy, then deployed to control every agent independently at rollout, sweeping population size to see how the emergent spatial pattern changes.

## Key Finding

Inter-agent distance at the point of food scarcity is non-monotonic in population size. Agents collapse onto a single cell only in an intermediate density band, not at low or high density. One explanation is that the last remaining food patch becomes contested by the whole population as it forms, but the fixed scarcity threshold may trigger before higher-density groups have had time to aggregate, so part of the drop-off could be a threshold artifact rather than a true absence of clustering.

<video controls width="100%">
  <source src="food_N10_F10.mp4" type="video/mp4">
</video>

## Code

[github.com/zmokhtari89/sheep_herd_rl](https://github.com/zmokhtari89/sheep_herd_rl)
