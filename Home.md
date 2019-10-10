# Welcome to the ff-espn-api wiki!
I am going to use this wiki as the main source for package documentation and a better explanation of package fields and functions.

If you can't find something or have a question please feel free to open a issue!

## Getting Started
You will need your **league id** and **year**. For private leagues you will also need two more parameters; your **swid** and **espn_s2** or **username** and **password**. I would suggest to still login with your credentials even if your league is public so that you will be able to use the recent activity feature.
```python3
from ff_espn_api import League
# public league
league = League(league_id=1245, year=2018)
# private league with cookies
league = League(league_id=1245, year=2018, espn_s2='ASCWDWheghjwwqfwjqhgjkjgegkje', swid='{03JFJHW-FWFWF-044G}')
# private league with username and password
league = League(league_id=1245, year=2018, username='userName', password='pass')

``` 

Check out [League Class](https://github.com/cwendt94/ff-espn-api/wiki/League-Class) page to find out all the information you can get on your League!  
You should only need to access the League Object to get all of the data you need.