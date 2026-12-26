# IntegralSplitReceipt

[配布ZIPをダウンロード](./IntegralSplitReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A local regression workbench for moving between **math.modf** and integer conversions followed by residual extraction. Floor, ceil, truncation and nearest-even choices affect the integer component; returning float vs int and computing x-i affects type, signed zero, residual rounding, special values and exceptions. Preserve specifically declared observations with minimum permitted policy changes. This is not decimal rounding to arbitrary digits, a generic arithmetic replacement or a safety-critical numerical promise.

**Verified on CPython 3.12.16:** math.modf(-3.0) yields both float components, including a fractional -0; trunc(-3.0) returns int -3, and x-i gives +0. For the smallest negative subnormal, floor yields integer -1 and x-i rounds to +1.0, even though the exact residual is strictly below one. Similarly ceil of the smallest positive subnormal yields 1 with residual -1.0. The exact residual and represented output are preserved separately. math.modf also returns float components for canonical NaN and infinities; the integer methods raise exceptions.

## Run offline

Requirements: CPython 3.12, IEEE binary64, round-to-nearest and matching semantic probes (verified 3.12.16). Standard library only, no external service, packages, account, arbitrary evaluation or network. Extract ZIP.

```sh
python3 -B integral_split.py plan examples/01-modf-vs-trunc-type.json --out receipt.json --export replay
python3 -B integral_split.py check examples/01-modf-vs-trunc-type.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir rerun
```

No existing path overwritten. Successful match/repair exports standalone replay.py, recipe, full selected trace/observations, report bytes and split JSON. Report format:
- I: followed by signed decimal integer value, |, fractional word, LF for int mode.
- F: followed by big-endian 16-hex integer float word, |, fractional word, LF for modf.
- E and LF for caught error (not certified).
The report is application-defined, not stdout from math functions. Shared exit_code/stderr_hex diagnostic means status 0/1 and encoded structured diagnostics, not subprocess status. Plan/replay exit 0 certified, 3 HOLD, 2 invalid input or I/O. Check re-evaluates full receipt and verifies valid HOLD too. HOLD produces no accepted export.

## Contract v1

- 1–48 independent sites, each old and 1–5 distinct choices, first candidate. Stage 0 empty; other sites independently evaluate the selected batch, not chained results.
- Policy: batch A/B/C/S/O; mode modf/floor/ceil/trunc/round_even. modf calls math.modf(x), returning fractional float and integral float. Other modes call math.floor(x), math.ceil(x), math.trunc(x), round(x) without ndigits, respectively, obtaining a Python int. Then compute fractional residual as **actual x-i** (Python float-minus-int). No custom rounding object, ndigits, integer operand, Decimal API or arbitrary calculation.
- Fixture: 1–6 names, exactly five batch lists, each <=24 literal strings, total <=4096 literal characters per fixture, each <=48. Duplicate inputs and order preserved. Probes <=16 unique nonempty lowercase hex byte strings (1–8 bytes).
- Literals: decimal strings with optional sign, fraction and e/E exponent with 1–3 exponent digits, nan/inf/-inf, or bits: followed by exactly 16 lowercase hexadecimal digits (big-endian binary64). Only canonical positive quiet NaN 7ff8000000000000 allowed as bit literal. Decimal input overflow/underflow may decode to signed infinity/zero; resulting word is always recorded. JSON numeric operands, surrounding whitespace, arbitrary expressions and other NaN payloads are excluded.
- Views: 1–60 named observations id, fixture, stage, metric, target old/candidate/soft. At least one hard target; metric count additionally specifies a declared probe (nonoverlapping report-byte occurrences). Metrics: state/status/output_hex/size/valid_utf8/lf_count/nul_count/counts/count, parts, value_count, records, integer_values, integer_types, integer_bits, fraction_bits, exact_residuals, reconstruction_errors, half_ties, bound_ok, bound_violation_count, rounded_count, negative_zero_fraction_count, error_count, value_evidence, diagnostic, unsafe_hex.
- The value record includes original literal, represented binary64 word/class, mode, integral numeric value in decimal string (null for nonfinite/error), integral type int/float (null on error), integral float word for modf (null for int type), integer_as_float_bits (actual converted integer value for subtraction or modf float word), fractional output word, exception, exact residual and reconstruction error as dyadic pairs, half-tie flag and bound flag. Typed output word is retained independently of numerical value: a negative integral zero in modf is distinct from positive integer zero. Huge finite int results are exact decimal strings, avoiding JSON number precision loss.
- Exact residual is represented binary64 x minus exact selected mathematical integer i. Reconstruction error = actual represented fractional value minus exact residual; equivalently i + represented fractional value - x in exact arithmetic, not an additional rounded addition. Dyadic pair [signed odd numerator as decimal string, integer power of two], zero ["0",0]. Exact values refer to represented operand, not original decimal text. No residual/reconstruction math for nonfinite values or exceptions. half_tie is whether the exact original numeric value is halfway between integers, independent of selected method. bound_ok: actual absolute fractional value <1 in modf/trunc/floor/ceil, <=1/2 for round_even. Actual floor/ceil residual may round to ±1.0 even though exact residual magnitude <1. Such recorded violation is a verified native behavior difference, not a native-model mismatch.
- modf preserves sign of zero in integral float and fractional results (including negative exact integers). The integer modes' residual x-i has +0 for exact nonzero integral input, and preserves signed -0 when x itself is -0. Canonical NaN modf returns canonical NaN in both components; ±inf modf returns signed zero fraction and same signed infinity integral component. Integer modes raise ValueError for NaN and OverflowError for infinity; exceptions checked exactly in runtime and per-case actual call.
- Actual CPython function and subtraction checked against model by type, integral value/word, converted float bit, fraction word and exception. Unsupported runtime, mismatch or old invalid stages HOLD. Invalid candidate may be repaired only with valid declared choice. Nonfinite successful modf is allowed (no integer mathematical reference). Successful repeated policies cached within one fixture trace; different traces re-evaluated. An empty batch calls nothing.
- Optimization lexicographically minimizes sites changed vs candidate, then changes to all views relative to candidate, then choice-index vector; every hard observation must equal the reference. Completes the first successful depth; cap 1–10000 candidate vectors (default 10000), HOLD before proof if exhausted. JSON input/receipt 6MB cap. This is fixture/choice-bound proof only.

## Verification and sources

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```

Official Python references: [math.modf, floor, ceil, trunc](https://docs.python.org/3.12/library/math.html#math.modf), [round](https://docs.python.org/3.12/library/functions.html#round). The built-ins already provide individual integer and fractional calculations. The workbench supplies a typed split format, exact residual evidence, preservation of explicit observations and minimum permitted migration changes.

Production models integer selection using Fraction floor/ceil/trunc/round and rounded residual conversion. Independent oracle uses Decimal/Fraction literal decoding, integer quotient/remainder and nearest-even selection, exact rational residual, manual binary64 round-to-nearest-even word construction and complete Cartesian choice search. Actual CPython functions and subtraction are compared to both. All fixtures are synthetic. See VALIDATION.md and verification JSON for measured counts. No claim for arbitrary objects, integer conversion of other types, other CPython/platforms or numerical-safety applications. CPython is external, not bundled. MIT; reused MIT Receipt scaffold contributor notices retained.
