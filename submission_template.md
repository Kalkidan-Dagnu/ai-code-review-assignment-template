# AI Code Review Assignment (Python)

## Candidate
- Name: Kalkidan Siyum Dagnu
- Approximate time spent: 1 hour

---

# Task 1 — Average Order Value

## 1) Code Review Findings
### Critical bugs
- Divides by total order count instead of non-cancelled count.
- Can raise ZeroDivisionError if all orders are cancelled or list is empty.

### Edge cases & risks
- Empty list input. 
- Orders missing amount or status keys.

### Code quality / design issues
- Misleading variable naming (count). 
- No validation for zero valid orders.

## 2) Proposed Fixes / Improvements
### Summary of changes
- Track only non-cancelled orders. 
- Prevent division by zero. 
- Use safer dictionary access.

### Corrected code
See `correct_task1.py`

> Note: The original AI-generated code is preserved in `task1.py`.

 ### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?
- Test empty list, all cancelled orders, mixed orders, missing fields, and negative amounts.

## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function calculates average order value by summing the amounts of all non-cancelled orders and dividing by the number of orders. It correctly excludes cancelled orders from the calculation.

### Issues in original explanation
- Claims cancelled orders are excluded from denominator (they are not). 
- Ignores division-by-zero risk.

### Rewritten explanation
- This function calculates the average order value using only non-cancelled orders. It sums the amounts of valid orders and divides by the count of those valid orders. If no valid orders exist, it safely returns 0 to avoid division errors.

## 4) Final Judgment
- Decision: Request Changes
- Justification: Logic error leads to incorrect averages and runtime risk.
- Confidence & unknowns: High confidence after correction.

---

# Task 2 — Count Valid Emails

## 1) Code Review Findings
### Critical bugs
- Treats any string with "@" as valid email.

### Edge cases & risks
- None values.
- Strings with spaces. 
- Missing domain parts.

### Code quality / design issues
- No validation logic. 
- No type checking.

## 2) Proposed Fixes / Improvements
### Summary of changes
- Added regex validation. 
- Ignored non-string values. 
- Handled empty input safely.

### Corrected code
See `correct_task2.py`

> Note: The original AI-generated code is preserved in `task2.py`. 


### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?
- Test malformed emails, None, empty strings, spaces, valid formats.
## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function counts the number of valid email addresses in the input list. It safely ignores invalid entries and handles empty input correctly.

### Issues in original explanation
- Incorrectly claims emails are validated. 
- Overstates safety.

### Rewritten explanation
- This function counts email addresses that match a basic valid email format using a regular expression. It ignores invalid formats and non-string inputs, ensuring more accurate results.

## 4) Final Judgment
- Decision: Reject
- Justification: Original logic does not perform actual email validation.
- Confidence & unknowns: High confidence in corrected logic.

---

# Task 3 — Aggregate Valid Measurements

## 1) Code Review Findings
### Critical bugs
- Divides by total list length. 
- Crashes on non-numeric values.

### Edge cases & risks
- Empty list. 
- All None. 
- Invalid strings.

### Code quality / design issues
- No exception handling. 
- Incorrect averaging logic.

## 2) Proposed Fixes / Improvements
### Summary of changes
- Track only valid numeric values. 
- Ignore invalid inputs safely. 
- Prevent division by zero.

### Corrected code
See `correct_task3.py`

> Note: The original AI-generated code is preserved in `task3.py`.

### Testing Considerations
If you were to test this function, what areas or scenarios would you focus on, and why?
- Test None-only lists, invalid strings, numeric strings, floats, empty input.

## 3) Explanation Review & Rewrite
### AI-generated explanation (original)
> This function calculates the average of valid measurements by ignoring missing values (None) and averaging the remaining values. It safely handles mixed input types and ensures an accurate average

### Issues in original explanation
- Claims accurate average while denominator is incorrect. 
- Overstates type safety.

### Rewritten explanation
- This function calculates the average of valid numeric measurements by converting safe values to floats and ignoring None or invalid inputs. It ensures the average is based only on valid numeric entries.

## 4) Final Judgment
- Decision: Request Changes
- Justification: Incorrect averaging logic and unsafe type handling.
- Confidence & unknowns: High confidence after fix.
