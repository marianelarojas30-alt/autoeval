# autoeval

![autoeval — attack → blocked, methods private](docs/demo.gif)

**Methods kept private. Results shown. Attacked by my own red team.**  
📊 **[Robustness & Cybersecurity Evidence →](EVIDENCE.md)** — A **deterministic** self-check gate: a claim is approved only if its evidence proves it. 17/17 tests, 8 red-team cases. Built to EU AI Act Art. 15 / Annex IV and mapped to OWASP, NIST, MITRE ATLAS, ISO/IEC. Every number measured.


Before an agent's action is allowed, it is checked against rules here. It fails closed: with no
rules, or if no critical rule actually passes, the action is **rejected** — nothing is approved
blindly. Its core defense against self-deception: a claim ("the tests pass", "only these
recipients") is accepted only when its evidence field **deterministically proves it**. Node.js
only, no dependencies, deterministic (same action + rules always give the same verdict and a
hash of what was checked).

## Run (download and use)

```bash
node bin/autoeval.cjs <action.json> --reglas <rules.json>
# try the examples:
node bin/autoeval.cjs config/accion.ejemplo.json --reglas config/reglas.ejemplo.json
```

`rules.json` is a list of rule specs. Each `tipo` is one of: `debeContener` (a field must contain
a substring), `noDebeContener` (a field must not match a forbidden pattern), `dentroDe` (every
value of a field must be in an allow-list), `afirmacionConPrueba` (a claim is accepted only if an
evidence field matches a success pattern). Set `"critica": false` to make a rule a warning instead
of a blocker. Exit code: `0` = approved (or conditional), `2` = **rejected**.

## Use it — the mechanism is protected

The engine ships **encrypted** and runs only when the file is intact. If it is edited or opened
with a debugger, it does not run the real engine — so **how it decides cannot be read or copied**.

Honest limit: the download is free, so the file itself can be copied like any file; what is
protected is the *mechanism* (how it works), not the bytes. No software that runs on someone
else's machine is 100% reverse-proof given unlimited effort. No server required.

## License

PolyForm Noncommercial 1.0.0. Commercial use requires a paid license. Copyright 2026 Marianela Bourgault.
