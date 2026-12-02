---
layout: page
title: Real-time Human-AI Improvisation on the Yamaha Disklavier
description: Master's thesis at the Chair for AI Methodology, RWTH Aachen
img: assets/img/disklavier_improv_thumb.jpg
importance: 0
category: Master's
permalink: /projects/real-time-human-ai-improvisation-on-the-yamaha-disklavier/
---

<i class="fa-brands fa-github"></i> [View on GitHub](https://github.com/ikunabel/realchords-pytorch)

I am currently pursuing my master's thesis under Prof. Holger Hoos, exploring real-time human-AI musical interaction on a Yamaha Disklavier MIDI keyboard. The goal is to fine-tune a chord accompaniment agent with reinforcement learning (RL) to generate musically sensible chords in response to a melody played by a human performer. My project proposes methodological extensions to the lineage of work consisting of [ReaLchords](https://arxiv.org/abs/2506.14723) (Wu et al., 2024), [ReaLJam](https://arxiv.org/abs/2502.21267) (Scarlatos et al., 2025) and [Generative Adversarial Post-Training](https://arxiv.org/abs/2511.17879) (Wu et al., 2025).

<div class="row justify-content-center">
    <div class="col-12 mt-3 mt-md-0" style="flex: 0 0 70%; max-width: 70%;">
        {% include video.liquid path="assets/videos/disklavier_improv_small.mp4" class="img-fluid rounded z-depth-1" controls=true caption="The agent accompanies my melody in auto mode on the Disklavier" %}
    </div>
</div>

## User study

We are planning a user study in January 2027, where we invite professional and amateur musicians to play with the agentic Disklavier and share their experience. We hope to gather valuable insights into how interaction with the agentic piano shapes the players' creative process, and whether players experience agency across the three modes: auto mode (automatic chord accompaniment), chord trigger mode (triggering a chord at any time) and complete mode (also using the left hand to guide the chords).

## Adaptive Accompaniment with ReaLchords

After pre-training a small decoder on about 350 hours of songs, the model can generate sensible chord progressions for a given melody. However, it quickly drifts into out-of-distribution states whenever the user plays an unexpected melody, for example by transposing it mid-song or simply by making a mistake. To teach the model to recover from these out-of-distribution states, we let it generate chord accompaniments to ground-truth melodies, so that these on-policy rollouts naturally contain mistakes that the model itself makes. Then, the on-policy rollouts are scored by a reward ensemble, which is the training objective for PPO.

**Harmonic rewards.** A contrastive model encodes melody and chords separately and is trained InfoNCE-style to match each melody to its own chords against the other songs' chords in the batch. Because it only compares two summaries, it judges the global harmonic coherence between melody and harmony. A discriminative model reads melody and chords jointly and is trained as a real/fake classifier on real pairs versus shuffled melodies. Because it attends across both lanes, it can judge local coherence, comparing each melody note with the chord under it.

**Rhythmic rewards.** They judge the rollouts similarly to the harmonic rewards, but they only see the rhythm, not the actual pitches and chord labels.

**Adversarial critic.** Fixed reward models can be gamed with patterns that score well but sound poor. Generative Adversarial Post-Training (GAPT) therefore adds a discriminator, trained alongside the online model, that learns to tell the model's latest output from real music, so any such pattern soon stops paying off. An entropy bonus keeps the choices varied.

**Knowledge distillation from a teacher model.** An encoder–decoder is trained on the same data as the decoder, but due to its architecture, it can see the whole future melody at each chord prediction step. Via knowledge distillation, at each step the online model is penalised for diverging from the teacher's output distribution, which teaches it to anticipate the melody.

## My contributions

**Multi-scale rewards.** I extended the harmonic rewards to sliding windows down to a single bar, to give RL a more local signal. Even one bar still separates matching from mismatched chords. Without the adversarial critic, however, these rewards push the model into a rigid pattern of one chord per bar or per beat.

**Rewards are hackable.** By probing the reward models with controlled changes, such as extra chord changes and shifted timing, I noticed certain failure modes. After RL fine-tuning, the more notes the user plays, the more often the model changes chords, whereas in real music, mostly one or two chords occur per bar. This is caused by the discriminative rhythm model rewarding extra chord changes on the beat as a side effect. Removing this reward restores a realistic number of chord changes, but then the model's rhythm becomes very rigid and unnatural, playing only chords that last a whole bar. I am currently testing reward variants that keep a realistic harmony while also not collapsing the rhythmic diversity of the accompaniment.

**More data, more styles.** The original work trained on four corpora (Hooktheory, POP909, Nottingham and Wikifonia). I added three more: the Chord Melody Dataset, JAZZMUS (popular tunes and jazz standards) and EMOPIA+ (emotion-labelled pop piano), all converted to one shared chord vocabulary. Every corpus turns out to matter. Leaving one out of training makes the model worse on that style of music, above all in its choice of chords.

<div class="row justify-content-center">
    <div class="col-12 mt-3 mt-md-0" style="flex: 0 0 60%; max-width: 60%;">
        {% include figure.liquid loading="eager" path="assets/img/tsne_by_dataset.png" title="t-SNE by dataset" caption="Different datasets cover different areas (musical styles) in the t-SNE space" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>

**Increasing human agency.** ReaLJam's original auto mode leaves every decision to the AI: it listens to the melody and decides both when the chord changes and which chord it plays. I added two modes that hand part of this control back to the player.

- In chord trigger mode, the player decides when the chord changes by pressing the Disklavier's left pedal, and the AI decides which chord fits the melody at that moment.
- In complete mode, the player also shapes the harmony. While playing the melody with the right hand, the player presses a few notes of a chord with the left hand, such as a bass note or a partial chord. The agent then chooses among the chords that contain those notes and completes the chord with a full voicing around them. With the left pedal, the player decides whether the AI joins in on its own. While the pedal is up, the AI stays silent but keeps following the player's progression, so it can continue it seamlessly once it is let in.

**Real voicings.** The original system plays every chord as a block in one octave. I built a pipeline that mines the chords pianists actually played from large MIDI collections (Aria-MIDI and Jazzvar) and maps them back to chord symbols. The live system now draws its piano voicings from this lookup table.

In a side study, I also look at jazz walking bass, with the Weimar Jazz Database and FiloBass.
