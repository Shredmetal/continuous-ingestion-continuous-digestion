# Continuous Ingestion / Continuous Digestion System

**High-end food quality at broke-student cost, engineered for maximum laziness.**

This repository contains meal-prep specifications in YAML that deliver **restaurant-quality lunches** at a per-serving cost that will make London office workers weep.  
It’s not about dieting. It’s not about “meal planning” in the lifestyle-blog sense.  
It’s about **applying engineering discipline to the most mundane of recurring tasks** — feeding yourself — with the same rigour you’d use to design a production system.

---

## 📜 Philosophy

1. **Quality is non-negotiable.**  
   All ingredients are high-grade. No downgrades for cost reasons.  
   Example: La Molisana pasta > De Cecco > supermarket own-brand.

2. **Zero waste via atomic units.**  
   Recipes are sized to *exact manufacturer packaging*. No half-bags in cupboards, no quarter-jars going mouldy.

3. **Laziness is a feature, not a bug.**  
   All recipes are bulk-cooked for 5 servings (the working week).  
   Single cooking session → entire lunch pipeline deployed.

4. **Optimisation target:**  
   - Minimise cognitive load in food decisions.
   - Minimise active cooking time.
   - Maximise taste and nutritional quality per £ spent.

---

## 📂 Repo Structure

For the recipes and stuff at least, not code for automated meal selection and planning to to implemented at later stage.

```
.
├── resources/
│ └── lunch-mains/
│      └── chicken_arrabbiata.yaml
| ├── sweets/
│ └── drinks/
└── README.md
```


- **resources/** — YAML meal specifications (main course).
- Each YAML contains:
  - Full ingredient list with prices, links, and nutrition.
  - Equipment required.
  - Total + per-serving cost.
  - Total + per-serving nutrition.
  - Step-by-step cooking instructions.
  - Storage & reheating guidance.

---

## 🛠 How to Use

1. **Select a recipe YAML** from `resources/lunch-mains/`.  
2. **Buy exact packages** from linked suppliers.  
3. **Cook once** (week’s lunches done in ~60 minutes).  
4. **Store** in 5 containers; refrigerate/freeze as per YAML instructions.  
5. **Eat** → repeat next week, optionally swapping recipe.

---

## 📈 Example: Chicken Arrabbiata

- **Per serving:** ~883 kcal, 42g protein, £3.27 cost.
- **Total batch:** 5 servings, £16.35 total spend.
- **Quality level:** Equivalent to mid-tier Italian restaurant lunch, assuming you know how to cook human food.
- **Effort level:** 1 cooking session/week.

---

## ⚡ Future Automation

- Lambda API endpoint to serve recipes + cost breakdowns.
- Randomised combination of `main + sweet + drink` from YAML pools.
- Slack/Teams integration for "Lunch deployment status".

---

## 💡 Why?

Because engineering is the business of problem-solving.  
Food cost and daily decision fatigue are problems.  
Constraints:  
- Require high quality.  
- Zero tolerance for waste.  
- Minimise effort.

Solution: **This repo.**

---
