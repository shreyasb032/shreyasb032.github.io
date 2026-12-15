---
title: "Personalized Trust Prediction in Human–Autonomy Interaction: A Discounting Model"
collection: publications
category: manuscripts
permalink: /publication/discounting-trust-THMS
excerpt: "Existing trust prediction models perform well for most users but fail to capture the volatile, highly fluctuating trust patterns of \"oscillators.\" We propose a discounting trust model that prioritizes recent interactions while attenuating older ones, paired with a personal-trait screening classifier to selectively apply the model to likely oscillators..."
date: 2026-09-01
venue: 'IEEE Transactions on Human-Machine Systems'
paperurl: 'https://shreyasb032.github.io/files/discounting-trust-THMS.pdf'
citation: 'H. Chung, S. Bhat, and X. J. Yang, "Personalized Trust Prediction in Human–Autonomy Interaction: A Discounting Model," in IEEE Transactions on Human-Machine Systems, pp. 1-10, 2026, doi: 10.1109/THMS.2026.3718891.'
---

The increasing adoption of autonomous systems has highlighted the need to understand and predict users' trust in these technologies. Existing trust prediction models perform well for most users but fail to capture the volatile, highly fluctuating trust patterns of "oscillators." This raises two key challenges: first, developing a model that can accurately approximate oscillators' dynamics, and second, identifying which individuals are likely to be oscillators so the model can be selectively applied. To address the first challenge, we propose a discounting trust model that prioritizes recent interactions while attenuating older ones, improving prediction accuracy for oscillators (optimal discount factor $$\lambda = 0.8$$). To address the second, we develop a classification model based on seven personal characteristics to screen for potential oscillators. Finally, we integrate the two approaches, applying the discounting trust model only to individuals predicted as oscillators. Across two datasets ($$N = 130$$ development and $$N = 41$$ validation), the discounting model significantly reduced prediction errors compared to the nondiscounting baseline model ($$p < .001$$), showcasing the value of combining personal traits and performance discounting for personalized trust prediction.
