# September 2026

## Friday 11th

### Modernize contributor tooling (PV)

Contributors get a reproducible GHC 9.12.3 build, CI, documentation and Spec Kit records through [draft PR 3](https://github.com/lambdasistemi/tasty-bdd/pull/3).

- The untouched GitHub source built with GHC 9.12.3 and passed all six tests.
- GitLab was nine commits ahead; its library and tests matched published Hackage 0.1.0.1.
- The work branch retained that history and added the tooling modernization.
- The modernized checkout and rebuilt source archive pass eight tests plus the documented example. Two compiled mutation controls demonstrate dependency regression coverage; a formatting control also fails as intended.
- The operator authorized the repository transfer, completed with repository ID `110524936` preserved. The old GitHub Git URL redirects correctly.
- Hackage publication has not occurred. The modernization remains on a draft PR; review its current checks before treating it as accepted.

### Prepare Hackage candidate 0.1.0.2 (PV)

The operator requested release preparation followed by a stop. Candidate `1df1ada51bfff696d1f4637c50b195ba1ec64efb` is pushed on [PR 3](https://github.com/lambdasistemi/tasty-bdd/pull/3), with every GitHub CI check successful.

The source archive passes Cabal package checks without warnings and builds and passes eight tests plus the example after extraction. A Hackage-mode Haddock bundle and SHA256 checksums are prepared. The optional docs bundle lacks some dependency type links because their interfaces were not installed locally; its own module/source pages and generated-lens descriptions are present.

[Release preparation and transfer handoff](https://gist.github.com/paolino/0867e53ab11ef3be207f519e9638fe20). No Hackage upload, tag, GitHub release or PR merge was performed. Work is stopped pending maintainer review/publication.
