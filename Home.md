Welcome to the Auraxis.Net wiki!

This project is under development.

> Collection classes are being added.

## Current Usage

```cs
using Auraxis.Net;

// Auraxis.[platform].Query<[collection]>()
var query = Auraxis.PC.Query<Character>()
    .ThatHas(c => c.DailyRibbon.Date)
    .Where(c => c.Name.First).Contains("Red")
    .Where(c => c.BattleRank.Value).IsGreaterThanOrEqualTo(10)
    .OrderByDescending(c => c.BattleRank.Value)
    .Skip(5)
    .TakePerDatabase(10);

var result = await query.GetAsync();
```

Requested URL: [link](https://census.daybreakgames.com/s:AuraxisNet/get/ps2:v2/character?c:has=daily_ribbon.date&name.first=*red&c:exactMatchFirst=False&battle_rank.value=]10&c:sort=battle_rank.value:-1&c:start=5&c:limitPerDB=10)

```
https://census.daybreakgames.com/s:AuraxisNet/get/ps2:v2/character
?c:has=daily_ribbon.date
&name.first=*red
&c:exactMatchFirst=False
&battle_rank.value=]10
&c:sort=battle_rank.value:-1
&c:start=5
&c:limitPerDB=10
```