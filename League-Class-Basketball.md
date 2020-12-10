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
Returns a list of [Activities](https://github.com/cwendt94/ff-espn-api/wiki/Activity-Class)  
```python3
# msg_type inputs: 'FA', 'WAVIER', 'TRADED'
def recent_activity(size: int = 25, msg_type: str = None) -> List[Activity]:
```
Returns a list of free agents   
Check out [Player Class](https://github.com/cwendt94/espn-api/wiki/Player-Class-Basketball)!
```python3
# position inputs: 'PG', 'SG', 'SF', 'PF', 'C', 'G', 'F'
def free_agents(week: int = None, size: int = 50, position: str = None, position_id: int=None) -> List[Player]:
```
Helper functions
```python3
def standings() -> List[Team]:
def get_team_data(team_id: int) -> Team:
```


