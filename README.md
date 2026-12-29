# The P/R Pull Rating

By **Yassine Benhaddouche** (**Yassine BHD**)

A buyer-readable rating of the maximum pull available from a car and engine combination.

Horsepower alone does not tell a buyer how strongly a car will pull. The same 160 PS engine can be strong in a light hatchback and only adequate in a heavy SUV. The P/R Pull Rating converts peak power and kerb weight into one simple number.

**Calculator:** https://yassine-bhd.github.io/pr-pull-rating/

## Formula

Let `x = 100 * peak power (PS) / kerb weight (kg)`.

- If `x <= 16`: **P = x - 6**
- If `x > 16`: **R = log base 1.25 (x / 16)**

Display one decimal place. P3 is the minimum acceptable rating, P4 is secure, P10 is the 16% boundary, and each R step multiplies power-to-weight by 1.25.

## Meaning

| Rating | Meaning |
| --- | --- |
| Below P1 | Below minimum |
| P1 to P2 | Weak |
| P3 | Minimum acceptable |
| P4 to P5 | Secure |
| P6 to P7 | Strong |
| P8 to P10 | Very strong |
| R1 to R5 | Racing |

The rating describes **available pull at optimal revs**, for example overtaking after a downshift or automatic kickdown. It does not describe effortless low-rev response, launch traction, handling, top speed or efficiency.

## Example

160 PS / 1345 kg = 11.90% power-to-weight, therefore **P5.9**.

75 PS / 1090 kg = 6.88%, therefore **P0.9**.

## Standard

Repository: https://github.com/yassine-bhd/pr-pull-rating

DOI: https://doi.org/10.5281/zenodo.25766698

See `PR-Pull-Rating-Standard-v1.0.pdf` for measurement rules, expected figures, validation summary and limitations.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). Manufacturers, journalists and websites may use the scale with attribution.

Suggested citation: Benhaddouche, Yassine (Yassine BHD) (2026). *The P/R Pull Rating: Standard Version 1.0.* DOI: [10.5281/zenodo.25766698](https://doi.org/10.5281/zenodo.25766698).
