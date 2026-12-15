---
title: "Course Project - EECS 545 Machine Learning - Solving Wordle using Reinforcement Learning"
excerpt: "As a part of this course project, we used deep reinforcement learning (DeepRL) to try and solve the word game Wordle. In wordle, you have 6 chances to guess a 5-letter word. After each guess, you get feedback about the correct letters and positions until you guess the correct word. <br/><img src='/images/Wordle.png'><br/>. We implemented two versions of the model, one using a dictionary of words as an input and the other guessing one character at a time, without knowing a dictionary..."
collection: projects
---

# Solving Wordle Using Deep Reinforcement Learning

As part of the **EECS 545 (Machine Learning)** course project, our team applied the Advantage Actor-Critic (A2C) deep reinforcement learning algorithm to solve the 5-letter word game Wordle within six guesses.

<img src='/images/Wordle.png'>

We implemented and compared two model formulations:
- **Word-level model:** selects guesses from a candidate dictionary of words based on tile feedback.
- **Character-level model:** constructs guesses one character at a time without access to a predefined word dictionary.

Through experiments across word lengths, we analyzed the tradeoffs, sample efficiency, and limitations of A2C for combinatorial word-guessing games.

- [Download Report (PDF)](/files/solving-wordle-using-RL.pdf)
- [Download Poster (PDF)](/files/solving-wordle-using-RL-poster.pdf)
