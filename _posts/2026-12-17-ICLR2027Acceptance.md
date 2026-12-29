---
title: ICLR 2027 Paper Acceptance
tags: 
  paper acceptance
  conference
---
We are delighted to share that our paper, first authored by Souptik Sen, "[MacJEPA: Missingness-Robust Audio-Visual Recognition from Untrimmed Egocentric Videos](https://arxiv.org/abs/2610.08192)", has been accepted at the International Conference on Learning Representations.

In real egocentric recordings, sensors don't fail for a whole clip. A camera gets covered or a microphone cuts out for a few seconds, then comes back. Most missing-modality methods only handle a stream that is gone for the entire clip. MacJEPA learns to recognize visual actions and acoustic events through these short outages. During training, we blank out short windows of audio or video, and the model learns to make its representation of the damaged input match the representation of the complete input. JEPA-style masking is used directly as a robustness objective, not just as a pretraining trick, and no test-time adaptation is needed.

