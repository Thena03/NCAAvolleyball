# NCAA Volleyball Attack Efficiency Analyzer

This mini project analyzes player attack efficiency for the **Miami Hurricanes vs UNC volleyball match** on November 29, 2025.  

It calculates key attacking metrics and identifies the **top 5 performers**.

---

## **Metrics Computed**

- **Hitting % (Efficiency):** `(Kills - Errors) / Attempts`  
  - Rewards **consistency** and low errors.
- **Kill %:** `Kills / Attempts`  
  - Shows **raw scoring power**, high-risk/high-reward players.
- **Error %:** `Errors / Attempts`  
  - Measures attack errors.

---

## **Top 5 Visualizations**

The notebook shows two visualizations:

1. **Top 5 players by Hitting %** – most efficient attackers  
2. **Top 5 players by Kill %** – highest scoring attackers  

Team-colored bars indicate which team each player belongs to. Comparing the two metrics highlights the difference between **consistent attackers** and **high-scoring, high-risk attackers**.

---

## **Insights**

- **UNC players** dominated in Hitting % early in the match.  
- **Miami (FL) players**, led by **Heredia Colon**, excelled in Kill %, showing aggressive scoring.  
- Despite UNC’s early efficiency advantage, **Miami executed a reverse sweep**, illustrating how high-scoring attacks can overcome initial consistency.

---

## **Limitations**

- Analysis is **full-match only**; set-by-set trends are not captured.  
- Only attack metrics (Kills, Errors, Attempts) are included; other stats like digs or rotations are excluded.  
- Small sample (single match); results may not generalize across a season.

---

## **Reuse Instructions**

1. Replace the `finalmatch` data in the notebook with your own match stats.  
2. Ensure `Team` names match the keys in `TEAM_COLORS` for correct coloring.  
3. Run all notebook cells to compute metrics and generate top 5 plots.  
4. Adjust `min_attempts` if you want to filter players differently.

---

## **Technologies Used**

- Python 3  
- pandas  
- matplotlib  
- Jupyter Notebook

---

## **Repository Structure**

