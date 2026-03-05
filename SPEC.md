# Reasoning Model — Project Specification

## Goal

Build and experiment with a reasoning model using open source pre-trained models, with the aim of understanding how reasoning models work from the ground up.

## What is a Reasoning Model?

A reasoning model is a language model trained (or fine-tuned) to produce explicit, step-by-step thinking before arriving at a final answer. Examples include DeepSeek-R1, Qwen QwQ, and OpenAI o1/o3.

The key idea: rather than predicting an answer directly, the model generates a chain-of-thought (CoT) trace — visible reasoning steps — which improves accuracy on complex tasks like math, coding, and logic.

## Hardware

- **Machine:** Apple Silicon M4
- **RAM:** 64GB unified memory
- Can comfortably run and fine-tune models up to ~32B parameters

## Tech Stack

- **Framework:** MLX + mlx-lm (optimised for Apple Silicon, ~2-4x faster than PyTorch+MPS)
- **Models:**
  - Qwen3 0.6B — starting point for fast iteration
  - Qwen3 4B / 8B — step up for meaningfully better reasoning
  - DeepSeek-R1-Distill-Qwen-7B — reference reasoning model to benchmark against

## Step-by-Step Plan

### Step 1 — Inference baseline
- Set up MLX and mlx-lm
- Run Qwen3 0.6B locally
- Compare outputs with thinking mode on vs off
- Understand what chain-of-thought traces look like

### Step 2 — Fine-tuning basics
- Fine-tune Qwen3 0.6B on a chain-of-thought dataset using LoRA
- Understand the SFT (supervised fine-tuning) pipeline
- Evaluate the effect of CoT training on reasoning quality

### Step 3 — Benchmark against a reasoning model
- Run DeepSeek-R1-Distill-Qwen-7B
- Compare its reasoning traces against fine-tuned Qwen3 0.6B
- Identify gaps and understand what makes R1-style training effective

### Step 4 — Scale up
- Repeat fine-tuning with Qwen3 4B or 8B
- Experiment with reinforcement learning techniques (RLVR, GRPO)
- Evaluate on reasoning benchmarks (math, logic, coding)

## Scope

- Use open source, locally runnable models
- Focus on learning and experimentation, not production deployment
- Prioritise understanding over optimisation
