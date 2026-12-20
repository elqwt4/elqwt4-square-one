# elqwt4-square-one

# Square One: Task 1 (Chess Elo Prediction)

**Name:** Urja Hazarika
**Roll number:** 260107090

## Overview
I predict both players' Elo ratings from the move sequence alone.

1. **EDA:** found duplicates, hidden missing values (`?`), inconsistent result spellings, and placeholder ratings (-1, 0, 100, 9999).
2. **Cleaning:** normalised results, rebuilt `num_moves`, recovered missing results from checkmates, removed provisional `?` marks, dropped duplicate games and placeholder ratings.
3. **Features:** captures, checks, castling, openings, material swings, hanging pieces, mobility, centre control, pawn structure and endgame behaviour (using python-chess).
4. **Model:** gradient boosting (scikit-learn) with a fixed seed of 42.
5. **Result:** validation MAE about 185 (a baseline that always guesses the median scores 246).

Task 2 (bonus) was not attempted.
