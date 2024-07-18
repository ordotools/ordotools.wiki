This numbering system is essential to the proper working of the ranking system.
Each feast must have a Rank, which is an integer 1-23. All feasts ought to have
a verbose rank (accessed via `Feast.rank_v`), to make them human-readable, and
some feasts need to have a nobility rank, as explained below.

# Ranks

Each feast has a number associated with it, accessed via `Feast.rank_n`, and
this number allows us to match two feasts together and rank them according to a
few rules contained in `tools.temporal.rank()`.

1. Sunday of 1st class,
2. Primary Feasts D1 throughout the Church Universal
3. The Circumcision of Our Lord -- Ash Wednesday -- All the Ferial Days in Holy Week -- The days within the octaves of Easter and Pentecost -- The Vigils of Christmas and Pentecost,
4. The Octave Day of an Octave of the Second Rank,
5. The Dedication and Titular Feasts of One's Own Church -- The Principal Patron of the Place -- The Titular Feast, and the Feast of the Holy Founder of the Order or Religious Congregation,
6. Other Feasts, if there be any, which are Primary of Double Rite of the First Class for the Place,
7. Other Feasts, if there be any, which are Secondary of Double Rite of the First Class for the Place,
8. Sunday of 2nd class,
9. The Days within the Octaves of the Second Rank,
10. D2,
11. DM Feasts of Our Lord,
12. Minor Sundays, and the Vigil of the Epiphany,
13. The Octave Day of an Octave of the Third Rank, or of a Common Octave, which is of Major Double Rite,
14. DM, not of Our Lord,
15. D,
16. SD,
17. The Days within the Octaves of Christmas and the Ascension, (3rd order),
18. The days within Common Octaves,
19. The Major Ferial Days and Vigils,
20. The Octave Day of a Simple Octave, *i.e,* of a Feast of the Second Class,
21. The Saturday Office of the Blessed Virgin Mary,
22. Feasts of Simple Rite,
23. De ea.

# Rules for transfer (nobility rules)

Each feast can have a "nobility" ranking, a tuple of six digits. These are used
in case the preference of one feast over another has to be determined by the
*nobility* of one feast over another. These are accessed via `Feast.nobility`.
Not every feast needs to have this ranking (and in that case, set `"nobility" = (False,)`) 
and most years will compile successfully without this data, but it should be
included in case an edge case arises.

## Rite

`(x, 0, 0, 0, 0, 0,)`

1. d I cl
2. d II cl
3. dm
4. d
5. sd
8. s (v)
9. feria

## Solemnity (according to rest)

`(0, x, 0, 0, 0, 0,)`

1. day of rest with precept
2. not day of rest

## Solemnity

`(0, 0, x, 0, 0, 0,)`

1. 1st order
2. 2nd order
3. 3rd order
4. common
5. simple
6. none

## Person

`(0, 0, 0, x, 0, 0,)`

1. God
2. Blessed Virgin
3. Angels
4. Prophets and Patriarchs
5. Apostles and Evangelists
6. Disciples
7. Martyrs
8. Bishops and Confessors
9. Doctors
10. Priests and Levites
11. Monks and Hermits
12. Virgins and Widows
13. False

## Quality of Primary or Secondary Feasts

`(0, 0, 0, 0, x, 0,)`

1. Primary feast
2. Secondary feast
3. Neither primary nor secondary

## Quality of the Proper

`(0, 0, 0, 0, 0, x,)`

Not in use yet -- just put `0` for now.

### A few common rankings:

- Feria `(9, 2, 6, 13, 3, 0,)`
- Confessor `(4, 2, 6, 8, 3, 0,)`
- Martyr `(5, 2, 6, 7, 3, 0,)`

