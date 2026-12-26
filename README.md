# Can a fly's brain hear guitar chords?

*A project by Jose Luis Treviño*

**[Play the chords to the 3D fly](https://pepetrevino780-stack.github.io/fly-brain-chords/)**

I sent recordings of my guitar through the real wiring of a fruit fly's brain to see if it helps a computer recognize chords. **It didn't**, and this page explains why.

![Chart: fly wiring, random wiring and no fly score almost the same at every noise level](results.png)

## Why I made this

I wanted to start working on AI projects, since I want a career in computer science and AI. Recently I saw a video of a guy who taught calculus to that same adult fruit fly wiring. That was very shocking to me, so I wanted to do something similar, but in a simpler fashion.

## The question

A fruit fly's brain has been fully mapped, neuron by neuron. Does that specific wiring help recognize C, G, Am and Em, especially when the recording is noisy?

## How it works

1. I recorded my guitar with my phone and cut it into 104 strums.
2. Each strum becomes 12 numbers, one for each musical note (a chromagram).
3. The numbers go into 2,000 real fly neurons, and the activity spreads for 20 steps. The wiring never changes.
4. A small model (logistic regression) reads the neurons and names the chord. This is the only part that learns.

## Testing it fairly

- **Unseen data.** The model trained on 60 strums and was tested on 44 it had never heard. If you test a model on the same clips it trained on, it might just memorize them (overfitting) instead of learning the pattern of the chord.
- **Random wiring.** I also shuffled the fly's connections to random places, 10 different ways. This keeps the number and strength of the connections but destroys the evolved design. If the fly's wiring is special, it should beat the shuffled versions.
- **No fly.** The same model reading the 12 numbers directly.

## Results

Chords named correctly. Noise is compared with the guitar's volume. Each score averages 5 runs.

| Noise | No fly | Fly wiring | Random wiring |
|---|---|---|---|
| None | 100% | 100% | 100% |
| 2x | 100% | 100% | 100% |
| 4x | 98% | 99% | 98% |
| 8x | 80% | 77% | 78% |
| 12x | 55% | 54% | 56% |
| 16x | 40% | 40% | 39% |

The differences are too small to mean anything: one strum is worth about 2%. The exact scores can move a few points between computers.

## Why the fly probably didn't help

- **Timing was thrown away.** Each strum was averaged into 12 numbers, so the wiring had nothing to remember over time.
- **The task is simple at low noise.** The basic model already gets almost everything right, so there is no room to improve.
- **The brain wasn't built for this.** It evolved for things like flight, smell and mating, not guitar chords. I also picked the most connected neurons, not the ones flies use to hear.

I tested the first one in Experiment 2, below. Giving the wiring the timing did not make it win.

## Experiment 2: who recognizes the chord first?

*Prediction and plan, written before running it (December 25, 2026).*

**My prediction:** the fly's wiring gets it first, then random wiring, and finally no fly.

**The plan:** each strum is played to every version one small slice at a time. After each slice, every version guesses the chord. The one that needs the least sound wins.

- Same 60 training strums, 44 test strums and 10 random wirings as before.
- "No fly" uses the average of everything it has heard so far, so it has a memory too.
- Tested with no noise and with noise at 8x the guitar's volume.
- Score: how much sound each version needs to reach, and stay above, 90% correct with no noise and 70% correct with noise.

### What happened

![Chart: chords named correctly as each version hears more of the strum, with and without noise](results-speed.png)

| Sound needed to reach the goal | Fly wiring | Random wiring | No fly |
|---|---|---|---|
| No noise (90% correct) | 0.19 s | 0.19 s | 0.33 s |
| Noise at 8x (70% correct) | never | never | 0.46 s |

**My prediction was mostly wrong.**

- **The fly tied with random wiring.** All 10 random wirings needed the same 0.19 seconds, so the fly's design made no difference.
- **With no noise, the fly beat "no fly", but by a single strum.** "No fly" also reached 90% at 0.19 seconds, then dropped one strum below it at 0.28 seconds. That is too close to count as a real win.
- **With noise, "no fly" won easily.** Averaging many slices cancels the noise out. The wiring scored about the same as a version that only hears the latest slice, so it seems to forget the earlier ones too quickly.

This tests one simple way of running the wiring. A version with slower neurons might remember more.

## What I learned

I thought the fly was going to make a big difference, like getting 100% while the others got around 80%. It was honestly frustrating when the three lines came out the same. But it also amazed me that a simple model, which is just math, could do as well as one using the wiring of 2,000 real fly neurons.

Next time, I would use a bigger data sample and more complex variables that fit the fly's neurons better. I also wanted to measure more than accuracy, like how much of a strum each version needs to hear before it recognizes the chord, so that became Experiment 2.

## Limits

- Training and test strums come from the same recordings, so this shows it works on my guitar, not every guitar.
- The connections are real, but each neuron is a simple formula. This is not a full simulation of a fly's brain.
- It uses 2,000 of about 139,000 neurons.

## How AI was used

This project was built with AI-assisted development. I came up with the idea, made the recordings and directed the project. Claude, an AI assistant, wrote most of the code. Colab's Gemini also helped with some early cells.

## Run it

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pepetrevino780-stack/fly-brain-chords/blob/main/fly-brain-chords.ipynb)

Click the badge, then **Runtime > Run all**. It downloads the strums and the fly's wiring by itself and takes around 10 minutes.

## What's in here

- `fly-brain-chords.ipynb`: both experiments, with their results
- `clips/`: my 104 guitar strums
- `docs/`: an interactive 3D page where you can play the chords to the fly

## Credits

- Wiring: FlyWire connectome v783 (Dorkenwald et al., 2024), as prepared by [Shiu et al., 2024](https://github.com/philshiu/Drosophila_brain_model)
- Neuron positions on the 3D page: [Schlegel et al., 2024](https://github.com/flyconnectome/flywire_annotations)
- Tools: Python, librosa, scikit-learn, NumPy, Google Colab
