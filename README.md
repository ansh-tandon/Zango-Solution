# Old approvals, new rules

A bank approves a product because it meets a rule. Then the rule changes. Which old approvals no longer hold?

This is a small demo of that question. It uses one real change: the UK deposit protection limit going from £85,000 to £120,000 in December 2025. The draft figure was £110,000, so one product in the demo was approved on the wrong number. The bank and the other three rules are made up.

## Run it

Open `index.html` in a browser. There is no build step and nothing to install.

## How it works

Each approval stores the fact it relied on. When a rule changes, `check()` in `index.html` compares that fact with the new limit:

- `not affected`: the approval never used this rule
- `ask a human`: it used the rule, but nobody recorded the number
- `still fine` or `broken`: a plain comparison, with no model involved

## What it can't do

It only handles rules that come down to one number. Real rules have exceptions and definitions that live in other documents.

## Notes

Not affiliated with Zango. Fonts are Courier Prime and Caveat, both under the SIL Open Font License.
