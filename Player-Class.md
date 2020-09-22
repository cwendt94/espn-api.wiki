# Documentation of all variables for Player Class

## Variables
```python3
name: str
playerId: int
posRank: int # players positional rank
eligibleSlots: List[str] # example ['WR', 'WR/TE/RB']
acquisitionType: str
proTeam: str # 'PIT' or 'LAR'
position: str # main position like 'TE' or 'QB'
injuryStatus: str
injured: boolean
stats: dict # holds each week stats, actual and projected points. 
# week 1 example {1: {'breakdown': {'receivingReceptions': 1.7, 'rushingYards': 7.9}, 'points': 14.57, 'projected_points': 24.64, 'projected_breakdown': {'receivingReceptions': 6.354896833, 'rushingYards': 7.890957077}}}
```