**How SCM shall work in Lavinder**

As lavinder is a fork of qtile we shall use the [official qtile repo](https://github.com/qtile/qtile.git) as our `"remote downstream"` and our own develop and master as `upstream` and `downstream`.

**Remote Namings**

Continuing the usual opensource concepts, common remote naming will include `qtile/downstream`, and `upstream`/`downstream` will always be this repo.
As always origin shall point to your own fork of the repo, we shall not accept branch requests, only forks; keeping the qtile flow as it is.

**Overall flow is:**
Forking `upstream` into `origin`.
If only updating qtile: fetching `qtile/downstream`; Otherwise develop on relevant branch with `downstream` as only source.
Pull requesting `origin/branch` -> `upstream/develop`.


**Summary**
We're using the usual terminology here but naming is important so we can make sure we're all on the same page.
Any suggestions / improvements are welcome.