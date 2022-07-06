# Documentation of all variables for Box Score Class
Holds information for a weeks box score.  
Also see [Box Player Class](https://github.com/cwendt94/ff-espn-api/wiki/Box-Player-Class)!

## Variables
```python3
home_team: Team
home_score: int
home_projected: int # if it is not the current week this will be -1
away_team: Team
away_score: int
away_projected: int # if it is not the current week this will be -1
home_lineup: List[BoxPlayer]
away_lineup: List[BoxPlayer]
is_playoff: bool
matchup_type: str # values NONE (regular game) WINNERS_BRACKET LOSERS_CONSOLATION_LADDER WINNERS_CONSOLATION_LADDER
```
