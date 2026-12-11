# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in

`get_score` sends one return as `{"dataframe_split": {"columns": [...], "data": [[...]]}}`, with the header `Authorization: Bearer <token>` (the token is read from the secret, never written here) and a timeout of 30 seconds. The columns are these twelve fields, in this order. All twelve are required, and each is a number (double):

1. `filing_status` (required)
2. `wages_amt` (required)
3. `taxable_interest_amt` (required)
4. `other_income_amt` (required)
5. `total_income` (required)
6. `agi_amt` (required)
7. `deduction_amt` (required)
8. `deduction_missing` (required)
9. `total_tax_amt` (required)
10. `withholding_amt` (required)
11. `tax_to_agi` (required)
12. `deduction_to_agi` (required)

## Back on success

Status code 200. The body is JSON, and the score is the first value under `predictions` (`r.json()["predictions"][0]`): `"yes"` or `"no"`. That is the case's score, a relative risk indicator, never a finding about a taxpayer.

## Back on failure

`get_score` returns the text `no score now` (the constant `NO_SCORE`) and never raises an error or makes up a score, so the case page never hangs:

- **Refused:** status 401 or 403 (a wrong or missing token).
- **Bad request:** status 400 (another 4xx too), as when a required field is left out.
- **No answer in time:** no status code; the call waited 30 seconds (`TIMEOUT_SECONDS`) and `requests` raised `Timeout`.

Any other status code that isn't 200 also gives `no score now`.
