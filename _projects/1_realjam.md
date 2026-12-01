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

I am currently pursuing my master's thesis under Prof. Holger Hoos, exploring real-time human-AI musical interaction on a Yamaha Disklavier MIDI keyboard. The goal is to fine-tune a chord accompaniment agent with reinforcement learning (RL) to generate musically sensible chords in response to a melody played by a human performer. My project proposes methodological extensions to the lineage of work:

- [Adaptive Accompaniment with ReaLchords](https://arxiv.org/abs/2506.14723) (Wu et al., 2024)
- [ReaLJam: Real-Time Human-AI Music Jamming with Reinforcement Learning-Tuned Transformers](https://arxiv.org/abs/2502.21267) (Scarlatos et al., 2025)
- [Generative Adversarial Post-Training Mitigates Reward Hacking in Live Human-AI Music Interaction](https://arxiv.org/abs/2511.17879) (Wu et al., 2025)

<div class="row justify-content-center">
    <div class="col-12 mt-3 mt-md-0">
        {% include video.liquid path="assets/videos/disklavier_improv_small.mp4" class="img-fluid rounded z-depth-1" controls=true caption="Me playing a melody; the AI accompanies on the Disklavier, live." %}
    </div>
</div>

## The problem

A chord model trained only to predict the next chord of real songs works as long as the music looks like its training data. In a live jam it does not: the player does something unexpected, the model plays a chord that does not fit, and from then on it is continuing its own mistakes, a situation it never saw in training. Errors compound and it does not recover.

## Approach

After the usual pre-training, the model is fine-tuned with RL: it plays thousands of practice jams against melodies from the data, and each attempt is scored. The scores come from:

- **Reward models** that judge the accompaniment. These are separate neural networks trained on real songs:
    - a contrastive harmony reward embeds a melody and a chord sequence and scores how well they belong together, compared with chords from other songs;
    - a discriminative harmony reward is a classifier that tells a real melody–chord pair from a mismatched one;
    - two rhythm rewards do the same on timing only, i.e. when notes and chords start.
- **A teacher** that can see the future. A second model sees the whole melody, including what comes next. The live model is pulled towards its judgement (knowledge distillation), which teaches it to anticipate.
- **An adversarial critic** (GAPT). It is trained alongside the live model to tell its chords from real ones. This keeps the model from "gaming" the fixed reward models.
- **Penalties** for degenerate output, such as silence or endless repetition.

## Contributions and results

- **More data, more styles.** The original work trained on four corpora (Hooktheory, POP909, Nottingham, Wikifonia). I added three: the Chord Melody Dataset, JAZZMUS (popular tunes and jazz standards) and EMOPIA+ (emotion-labelled pop piano), all converted to one shared chord vocabulary. Finding: every corpus matters. Leaving one out of training makes the model worse on that style of music, specifically in which chords it plays.

<div class="row justify-content-center">
    <div class="col-sm-9 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/tsne_by_dataset.png" title="t-SNE by dataset" caption="Different datasets cover different areas (musical styles) in the t-SNE space" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>

- **Recovery tests.** I measure how the model copes with a cold start (no history), and with a melody that suddenly jumps to a distant key. Finding: RL is what makes the model recover. The RL-trained models get back to fitting chords; the model trained only on real songs stays lost.
- **Probing the reward models.** I fed the reward models chord sequences with controlled changes (extra chord changes, shifted timing) to see what each one actually pays for. Finding: play faster, and the chords change faster, even when they should not.
    - After RL, the AI ties its chord changes to how many notes the player plays. A fast run of notes makes it change chords much more often, while in real songs the harmony mostly keeps its own pace (one or two chords per bar) whatever the melody does.
    - For a player this is not always desirable: a quick passage over one held harmony makes the accompaniment restless.
    - The cause: the rhythm reward pays for extra chord changes on the beat, so the model learns to "game" it by following the melody's note density. Removing that reward brings the number of chord changes back to the level of real music and weakens the link to the melody, but the model then falls into a rigid grid of half-bar and one-bar chords. So there is no simple fix by switching a reward off.
    - RL still brings the chords closer to the melody harmonically. I am now testing training variants that keep this gain without the restless chord rhythm.
- **Multi-scale reward models.** I trained the harmony rewards on sliding windows of several lengths, down to a single bar, to give the RL training a more local signal than one score per song. Finding: even a one-bar window still tells matching from mismatched chords. But in RL without GAPT's adversarial critic, these rewards push the model into one rigid pattern (one chord per bar or per beat); with the critic, the collapse does not happen.
- **Interaction modes** that keep the player in control. In the standard mode the AI decides both when the chord changes and which chord. In the mode I added, the player decides when, by pressing the Disklavier's left pedal, and the AI decides which chord fits.
- **Real voicings.** The original system plays every chord as a block in one octave. I built a pipeline that mines chords people actually played, from large MIDI collections (Aria-MIDI and Jazzvar), and maps them back to chord symbols. The live system now picks real piano voicings from this lookup table.
- **Checking the metrics themselves.** I test whether the evaluation metrics can tell good accompaniment from bad, on all seven corpora.

In a side study I also look at jazz walking bass, with the Weimar Jazz Database and FiloBass.

## User study

In January 2027, professional and amateur musicians will play with the system on the Disklavier. The study will show how the findings above hold up with real players, and where they shut the AI out or override it.
