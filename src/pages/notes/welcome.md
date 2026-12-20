---
title: "Welcome to Bodh AI Notes"
date: "2026-12-19"
summary: "How these notes and code snippets complement the lecture slides."
---

# Welcome to Bodh AI Notes

This section holds short technical write-ups, derivations, and code examples that go alongside the lecture slides.

## Example Code Block

```python
import numpy as np

def softmax(x):
    e_x = np.exp(x - np.max(x))
    return e_x / e_x.sum()

print(softmax([2.0, 1.0, 0.1]))
