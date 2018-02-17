We use following commit's naming structure for FSS examples and result's files (you can find all of them in `gh-pages` branch).

One commit should affect only one file.

Commit's name must start with action's name that it determines:
* `Add:`
* `Update:`
* `Additional update:`
* `Remove:`

After that you must to write unique filename to which your commit refers, for example:
```
European championships 2015/2016
```

And last of all you provide information about what exactly changed (putting this text in brackets), like:
```
(England: Round 30; Spain: Round 28; Italy: duplicate names fix).
```
It only needs for update commits of FSS examples.

### Frequently used commit's examples for simple copy/paste
```
Add: European championships 2015/2016.
Add: UEFA Champions League 2015/2016.
Add: European qualifying tournaments (UEFA Euro 2016).
Add: Complete results 2015/2016.
Update: Complete results 2015/2016.
Update: European championships 2015/2016 (England: Rounds 1-2; Spain: Super Cup, Round 28).
Update: European championships 2015/2016 (England: Round 30; Spain: Round 28; Germany: Rounds 26-27; Italy: Round 29; France: Round 30; Portugal: Round 16).
Update: European championships 2015/2016 (England: duplicate names fix).
Update: Russian championship 2015/2016 (Round 27).
Update: Russian championship 2015/2016 (Play-offs).
Update: Russian championship 2015/2016 (Duplicate name fix).
Update: UEFA Champions League 2015/2016 (Semi-final: 1st leg).
Update: UEFA Europa League 2015/2016 (Quarter-finals: 2nd leg).
Update: UEFA Champions League 2015/2016 (Round of 16: 2nd leg).
Update: UEFA Europa League 2015/2016 (Round 1).
Update: UEFA Champions League 2015/2016 (Groups A, B, C, D: Round 3).
Update: UEFA Europa League 2015/2016 (Group A: Round 1).
Update: UEFA Europa League 2015/2016 (Add new icons).
Update: European qualifying tournaments (23.03.2014).
Update: FIFA World Cup 2018 (Group A: Round 1).
Update: UEFA Euro 2016 (Final).
```

### Pull requests
Pull requests must contain only the first two parts of the commit's name, such as:
```
Update: European championships 2015/2016.
Update: Russian championship 2015/2016, UEFA Europa League 2015/2016.
Update: Russian championship 2015/2016.
Additional update: European championships 2015/2016.
```