Even though you are anonymized, there is still a way that you will get muted. The technical detail of this is available in another page, but rest assured that none of the data that is stored is directly pointing at you.

That being said, you may still get muted. You may get muted for breaking the rule, and each strike you got will lengthen the muted time. Each strike has 3 possible value for severity, they are `small`, `medium` and `severe`. They are scored one to three respectively.

When you are muted, you cannot send any confess whatsoever.

## Calculation
To calculate the mute length, we do the following:
- Fetch all mutes/strikes in the past month (last 30 days)
- Sum all the severities
- The sum of it will be thrown to this formula: `totalSeverity ** 2 / 2 hour`

While there is no permanent mute, the length of your mute will be exponentially higher.