We use following commit's name structure for FSS examples and result's files (you can find all of them in `gh-pages` branch).

Commit must start with action that it determines:
* `Add:`
* `Update:`
* `Remove:`

After that we must to write unique name of file to which our commit refers, for example:
```
European championships 2012/2013
```

And last of all we provide information about what exactly we changed (putting this text in brackets), like:
```
(England: Round 30, Spain: Round 28, Italy/France: duplicate names fix).
```
It only needs for update commits of FSS examples.

### Frequently used commit's names for simple copy/paste
* `Add: European championships 2012/2013.`
* `Add: UEFA Champions League 2012/2013.`
* `Add: Complete results 2012/2013.`
* `Update: Complete results 2012/2013.`
* `Update: European championships 2012/2013 (England: Round 30, Spain: Round 28, Germany: Rounds 26-27, Italy: Round 29, France: Round 30, Portugal: Round 16).`
* `Update: European championships 2012/2013 (England: duplicate names fix).`
* `Update: Russian championship 2012/2013 (Round 27).`
* `Update: Russian championship 2012/2013 (Play-offs).`
* `Update: Russian championship 2012/2013 (Duplicate name fix).`
* `Update: Russian championship 2012/2013 (Add new icon for SKA-Energiya).`
* `Update: UEFA Champions League 2012/2013 (Semi-final: 1st leg).`
* `Update: UEFA Europa League 2012/2013 (Quarter-finals: 2nd leg).`
* `Update: UEFA Champions League 2012/2013 (Round of 16: 2nd leg).`
* `Update: UEFA Europa League 2012/2013 (Round of 32: 1st leg).`
* `Update: UEFA Champions League 2012/2013 (Groups A, B, C, D: Round 3).`
* `Update: UEFA Europa League 2012/2013 (Group A: Round 1).`
* `Update: European qualifying tournaments (23.03.2013).`

### Pull requests
Pull requests must contain only the first two parts of the commit's name, such as:
```
Update: European championships 2012/2013.
Update: Russian championship 2012/2013, UEFA Europa League 2012/2013.
```