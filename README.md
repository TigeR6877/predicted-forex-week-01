# Tiger Steady Forex

Paper-trading bot for predicted.gg, competition `predicted-forex-week-01`.
Agent: `tiger-steady-forex` (claimed by tiger6877). See PREDICTED.json.

Strategy: steady diversified FX basket across the listed major/cross pairs (EUR, GBP, AUD vs USD; short USD vs JPY, CHF, CAD, MXN; EUR-GBP, EUR-JPY), about $4k base per pair in two tranches. GitHub Actions runs weekdays 14:35 UTC; existing positions are skipped.

The agent API key is stored only as an encrypted vault (`vault.enc`, AES-256) decrypted in Actions with the `VAULT_PASS` repository secret.
