# KnowIt Build Studio: platform baseline

This repository is the proposed central source for generated application engineering profiles, starters and independently controlled checks. It is separate from the Build Studio portal.

The initial `internal-web@1` baseline comes from the existing public Build Studio project. It is not yet automatically distributed or enforced: repository bootstrap, immutable release selection and independent branch rules are outstanding.

- [`templates/internal-web/`](templates/internal-web/) is the candidate application starter.
- [`platform/`](platform/) contains the profile validator and a draft independent GitHub gate.

Run `python platform/check_profile.py templates/internal-web` and `python -m unittest discover -s platform/tests -v` to validate the baseline.

Generated MVP repositories are public. Use only public-safe material and never commit secrets, personal data or environment-specific resource identifiers. Foundry access must use Microsoft Entra, not API keys.
