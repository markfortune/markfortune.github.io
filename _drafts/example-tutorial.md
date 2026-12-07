---
layout: post
title: "Example tutorial: fitting a 2D GP with luas"
description: A template post. Drafts in this folder are never published.
tags: [tutorial, luas, JAX]
math: true
---

Posts in `_drafts/` are not published. To publish one:

1. Move it to `_posts/`.
2. Rename it with a date prefix, e.g. `_posts/2027-02-01-fitting-a-2d-gp.md`.
3. Set `show_blog: true` in `_config.yml` so the Blog link appears.

You can write maths inline, like $$\log \mathcal{L}$$, or as a display equation:

$$
\log \mathcal{L} = -\tfrac{1}{2}\, \mathbf{r}^\top \mathbf{K}^{-1} \mathbf{r} - \tfrac{1}{2}\log|\mathbf{K}| - \tfrac{N}{2}\log 2\pi
$$

Code blocks are highlighted:

```python
import jax.numpy as jnp
from luas import LuasKernel
```

Images go in `assets/img/` and are included like this:

{% raw %}
```markdown
![Caption text]({{ '/assets/img/my-figure.png' | relative_url }})
```
{% endraw %}
