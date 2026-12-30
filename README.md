Music Loyalty & Decay: Cohort Retention Analysis of Personal Spotify Data

Tools: Google Sheets (MINIFS, DATEVALUE, INT, IF), Pivot Tables, JSON-to-CSV Conversion
Dataset: Personal Spotify Account Streaming History (endTime, artistName, trackName, msPlayed)

1. Objective

Streaming analytics often focus on static "Top Artist" totals, which hide how listener interest evolves over time. The goal of this project was to conduct a time-series cohort analysis measuring artist discovery, peak engagement, and long-term burnout ("decay") across different musical genres.

2. Data Cleaning & Feature Engineering

Raw streaming logs present three practical challenges: missing inactivity windows, lack of explicit skip labels in standard account exports, and raw millisecond timestamps. To prepare the data for cohort modeling, I engineered four new features:
• Observation Window Filtering: Removed 14 sparse records spanning a 5-month inactivity gap (January–April 2026) to anchor the analysis on a continuous active listening period starting June 6, 2026.
• Skip Classification Proxy (Skip Status): Because standard Spotify account exports omit reason_end, I applied Spotify’s industry-standard 30-second stream threshold (=IF(msPlayed < 30000, "Skip", "Full listen")) to filter out accidental skips and rapid playlist browsing.
• Artist Discovery Date (Discovery Date): Used =MINIFS() across standardized play dates (=DATEVALUE(LEFT(endTime, 10))) to dynamically assign every artist their exact first-listen date.
• Cohort Bucketing (Weeks Since Discovery): Calculated elapsed weeks since discovery (=INT((Play Date - Discovery Date) / 7)) to align all artists on a normalized Week 0–27 timeline.

3. Key Findings & Retention Archetypes

Comparing weekly full listens (COUNTA of completed tracks) across four contrasting artists—BTS, Randall Standridge, Pyotr Ilyich Tchaikovsky, and Antonio Vivaldi—revealed three distinct listener retention patterns:
• The "Immediate Binge & Rapid Decay" (BTS): Exploded right at discovery with 36 full listens in Week 0, dropped to 21 in Week 1, and fell to 6 by Week 3—representing an intense initial binge followed by sharp short-term burnout.
• The "Slow Burn" & Synchronized Peak (Randall Standridge & Pyotr Ilyich Tchaikovsky): Started modestly in Week 0 (2 listens for Standridge, 6 for Tchaikovsky) before building steadily over two months and spiking simultaneously in Week 8 (23 listens for Standridge, 15 for Tchaikovsky), then settling into a steady long-tail rotation (1–5 plays per week) out to Week 27.
• The "Steady Background Baseline" (Antonio Vivaldi): Opened with 7 full listens in Week 0 and maintained a remarkably flat, low-variance baseline of 1–3 plays per week across the entire 27-week window without dramatic spikes or drop-offs.

4. Limitations & Next Steps

• Limitations: Standard account data covers a single year without audio metadata (tempo, key, valence) or explicit skip triggers.
• Next Steps: Expand the dataset using Spotify’s multi-year Extended Streaming History and migrate the pipeline into Python (pandas and scikit-learn) to train a binary classification model predicting track skips based on time of day and session length.
