## 1. Item Response Theory (IRT) for Preference Modelling

A framework from educational testing that measures how well your algorithm understands user preferences.

**Why use it:**

- Some items are easier to recommend than others (e.g., blockbuster films everyone knows about vs. niche indie films)
- Some items are better at telling us which algorithms work well (if two algorithms disagree on an item, that item is "discriminative")
- Traditional metrics like NDCG don't capture this, they treat all recommendations equally

**What it measures:**

- Item difficulty: How often do users engage with each item?
- Item discrimination: Does this item help us tell apart good algorithms from bad ones?
- Algorithm ability: What's the true performance of our algorithm at understanding preferences?

**Example:** Algorithm A might have high engagement scores (users clicked recommendations), but if we look at IRT, it only performed well on easy items (popular movies). Algorithm B has lower engagement but performs well across easy and hard items, suggesting it actually understands user preferences better.

**How to do it:**

1. Collect user ratings (1-5 star scale)
2. Use IRT software to estimate item difficulty and discrimination parameters
3. Re-evaluate your algorithms using these parameters instead of just click rates
4. For slates: Check whether items within a slate have similar difficulty levels, or if they're mixed

---

## 2. Latent Variable Models with Likert Scale Analysis

A statistical method that finds hidden preference dimensions underlying user ratings. Instead of treating preferences as random, we assume users care about a small set of underlying factors.

**Why use it:**

- Users don't rate movies randomly, they're making decisions based on a few core values (e.g., "I like artistic films")
- If you can identify these hidden dimensions, you can check whether your slates preserve them or accidentally mix conflicting preferences
- Helps explain *why* users prefer what they prefer

**What it measures:**

- How many hidden preference dimensions exist?
- What are they? (You'd interpret them qualitatively, e.g., "artistic vs. entertaining," "novel vs. familiar")
- Do users consistently prefer slates that align with their preferred dimensions?

**Example:** Your analysis might reveal three hidden dimensions:

- Dimension 1: "Indie vs. Blockbuster"
- Dimension 2: "Emotional vs. Intellectual"
- Dimension 3: "Current vs. Classic"

A user who scores high on "indie" and "intellectual" would prefer recommendations along those dimensions. If your slate mixes blockbusters with indie films, it's conflicting with their preference structure.

**How to do it:**

1. Collect user ratings (explicit 1-5 scale is essential)
2. Apply factor analysis or matrix factorisation to extract latent dimensions
3. Map each user to their position in this latent space
4. For slates: Analyse whether slates cluster users in latent space (repetitive) or spread them appropriately

---

## 3. Persona-Based Exploration Typing

A user segmentation approach that classifies people into different behavioral types based on *how they navigate your system,* not just what they like, but how they search.

**Why use it:**

- Different users approach recommendations differently
- What works well for one user type might actively harm another
- Multi-objective optimization might be sacrificing one persona's experience to benefit another
- Personas make this visible and measurable

**Common persona types for recommendation systems:**

- **Maximisers**: Carefully read every option, compare before clicking. Want the "best" choice.
- **Satisficers**: Click the first item that looks good enough. Move fast through slates.
- **Explorers**: Click across many slates, rarely deep-dive into one. Want to see what's available.
- **Nichers**: Narrow focus on specific categories. Skip irrelevant slates entirely.
- **One-level users**: Interact only with primary slate recommendations, never explore beyond
- **Multi-level users**: Regularly click "see more" or "explore similar," navigate deeper hierarchies
- **Session-jumpers**: Engage heavily in one session, then dormant, then burst again
- **Specialists**: Strong preferences concentrated in narrow domains (e.g., indie drama films)
- **Generalists**: Varied interests across multiple categories
- **Converters**: Start general, progressively narrow interests over time

**What it measures:**

- Which users fall into which persona?
- How does engagement differ by persona?
- How diverse are recommendations for each persona?
- Which personas are satisfied vs. frustrated with current slates?

**How to do it:**

1. Define behavioral signals (click patterns, dwell time, slate depth exploration)
2. Cluster users based on these signals
3. For each persona, calculate engagement, diversity, and satisfaction metrics
4. When evaluating new slates, measure impact per persona, not just overall

---

## 4. Popularity Inclusion as a First-Class Metric

Instead of treating "popular vs. niche" as a bias to eliminate, this approach measures it directly as part of your evaluation.

**Why use it:**

- Popular items are important (people like blockbusters, platforms benefit from broad content discovery)
- But so are niche items (they help creators grow, users find new interests)
- The problem isn't popularity itself - it's misalignment. Recommending blockbusters to someone seeking novelty is a mismatch
- You need to know: What percentage of your catalog gets recommended? Are users getting appropriate popularity levels?

**What needs measuring:**

- **Coverage**: What percentage of your entire catalog is recommended to at least one user?
- **Concentration**: Are recommendations spread across many items, or concentrated on a few?
- **Head/Mid/Tail split**: How many recommendations come from the most popular 10% of items (head) vs. moderately popular (mid) vs. niche (tail)?
- **User calibration**: Does each user receive popularity levels matching their preferenc

**How to do it:**

1. Define popularity tiers for your catalog (e.g., by # of ratings or views)
2. Set targets: "We want 50% catalog coverage in 30 days"
3. Track composition of each slate: What % is popular vs. niche?
4. Measure user satisfaction: Are blockbuster-lovers getting blockbusters, and novelty-seekers getting variety?
5. Monitor long-tail growth: Are niche items getting *any* exposure?

---