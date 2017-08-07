Welcome to the Zerda wiki!

# Triage Criteria
## Definition of priority 
### P0 (Top blockers)
* Top Crashes
* Hangs
* Testing blockers
* Data loss
### P1 (Fix in the current release)
* Major functional issues those in which a large number of users will be impacted, or a smaller number of users will be significantly impacted
* Major identifiable web compatibility issue
* Major identifiable performance issue
* Major identifiable regressions
* Non-localizable strings
* Sec-high, Sec-critical security bugs
### P2 (Fix in the next release or iteration)
* Enhancements/features we surely want in the next release
* Non-critical string changes (due to l10n)
### P3 (Backlog)
* Polish and other minor issues
* Other new features

## Triage 
* Meeting : 30mins, weekly at Thu right after stand-up.
* Nomination by adding bugs to the zerda [bug triage project](https://github.com/mozilla-tw/Zerda/projects/2)
* Anyone can nominate bugs to the list and we’ll go through the list every Thursday
* PM makes final arbitration in case of disagreement
## Release Criteria
### No P0/P1 issues
* P0: Crashes, hangs, Show-stoppers, testing blockers, 
* P1: functionality failure, major Web compatibility issue
### MTBF (Mean time between failure) (subject to change)
* 1 crash within 200hrs
* Better than UC Browser
### Performance (subject to change)
* Better than UC Browser, Chrome
* App launch time
* Average page loading time
* No Power leakage
### Compatibility
* 80% of websites
* Top 100 ID websites
