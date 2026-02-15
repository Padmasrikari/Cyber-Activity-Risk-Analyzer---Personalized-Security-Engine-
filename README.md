# Cyber Activity Risk Analyzer – Day 4

## Challenge Overview

Day-4 focuses on building a Cyber Activity Risk Analyzer for the university IT department.
The system analyzes login activity intensity scores, categorizes them into risk levels, applies personalized filtering, and generates a final security report.

---

## Problem Statement

The program accepts:

* Register Number
* List of Integer Activity Scores

Each score is validated and categorized into risk levels.
After categorization, a personalized filtering rule is applied based on the last digit of the register number.

The program displays:

* Categorized Risk Lists
* Total Valid Entries
* Ignored Entries
* Entries Removed Due to Personalization

---

## Risk Categorization Rules

* Score < 0 → Invalid (Ignored)
* 0 – 30 → Low Risk
* 31 – 60 → Medium Risk
* 61 – 100 → High Risk
* Score > 100 → Critical Risk

---

## Personalization Applied

* Register Number: AP24110011615
* Last Digit (D): 5

Since 5 is ODD:

* All Critical Risk scores are removed
* Low, Medium, and High Risk scores are retained

If the digit were EVEN:

* Low Risk scores would be removed instead

---

## Approach / Logic Used

The solution is implemented using:

* Lists
* For loop
* Conditional statements

Steps followed:

* Extracted the last digit from the register number
* Stored activity scores in a list
* Used a for loop to categorize each score
* Maintained counters for valid and ignored entries
* Applied personalized filtering based on EVEN or ODD
* Displayed final categorized lists and summary

---

## Algorithm

* Start program
* Read register number
* Extract last digit (D)
* Read number of activity scores
* Store scores in a list
* Loop through scores and categorize
* Apply personalization rule
* Display final lists and counts
* End program

---

## Constraints Followed

* Used list
* Used for loop
* Used conditional statements
* No list comprehension
* No dictionaries
* No filter()
* No built-in sum(), max(), min()
* No hard-coded filtering logic

---

## Learning Outcome

* Improved understanding of data validation
* Practiced categorizing values using lists
* Implemented personalized filtering logic
* Strengthened logical thinking using structured programming

---

## Author

* Padmasrikari
