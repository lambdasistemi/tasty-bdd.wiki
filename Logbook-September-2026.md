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
