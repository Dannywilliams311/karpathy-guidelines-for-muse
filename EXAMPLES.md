# Examples

Short before / after examples for the four principles. These are new, small examples written for this Muse adaptation.

## 1. Think before coding

Request: "Add export for user data."

Wrong move: assume all users, assume JSON, assume a file path, and build it.

Right move: ask first — all users or a filtered set, file download or API response, which fields, and roughly how many rows. Then build the smallest version that matches the answer.

## 2. Simplicity first

Request: "Add a function to calculate a discount."

Overbuilt: a strategy interface, two strategy classes, a config object, and a calculator class for one percentage calculation.

Simple: one function that takes an amount and a percent and returns the discount. Add more structure only when a second discount type is actually requested.

## 3. Surgical changes

Request: "Fix the crash when the email is empty."

Wrong move: rewrite the whole validator, change comment style, add new username rules, and reformat the file.

Right move: change only the lines that handle an empty email, keep the rest exactly as it was, and keep the existing style.

## 4. Goal-driven execution

Request: "Fix the login bug."

Vague: "I will review the code and improve it."

Verifiable: "Write a test: change password, then check the old session is rejected. Watch it fail, fix the session handling, watch it pass, then run the existing auth tests to check for regressions."
