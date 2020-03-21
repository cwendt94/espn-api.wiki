# Documentation of all Variables and usable functions for League Class

## League
The League Object is used for getting all of your ESPN Fantasy data including teams, roster, players, scoreboards.
### Usage
Set debug parameter to True if you want to see all of the ESPN API requests and responses print to the console
```python3
from espn_api.basketball import League
league = League(league_id: int, year: int, espn_s2: str = None, swid: str = None, username: str = None, password: str = None, debug=False)
```

### Links
[Team Class](https://github.com/cwendt94/ff-espn-api/wiki/Team-Class-Basketball)
### Variables 
```python3
league_id: int
year: int
teams: List[Team]
```

### Functions
Returns basic information on a match up for a current week. This can be used for previous years  
Check out [Matchup Class](https://github.com/cwendt94/ff-espn-api/wiki/Matchup-Class-Basketball)!
```python3
def scoreboard(week: int = None) -> List[Matchup]
```


