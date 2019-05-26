# Data may be inaccurate from many game updates

Event Type: Unknown - changed

Description: Seems to contain a lot of information about the guild of the player, such as its members

## Example Output

```
map[
0:[-39 -28 -15 -70 38 -97 -77 71 -77 -29 -126 -31 124 -85 -55 -20]
1:[[63 83 67 -52 52 113 -18 71 -109 124 65 92 -101 -78 -23 76] [-116 63 -51 -61 31 -31 114 70 -127 0 -79 100 5 -81 -90 -82] [-27 -128 -120 85 41 -40 -50 79 -97 19 -62 77 121 52 -82 123] [58 -74 -116 -76 -41 -68 72 65 -73 -113 41 101 80 -10 -39 -6]] 
2:[Nestales Oxisto Hamploid Chrysothemos]
3:[false true false false]
4:[7 8 6 6]
5:[0 0 0 0] 
6:[3 4 5 5]
7:[0 0 0 0] 
8:0
10:0
11:false
12:5000
13:Hampelus
14: 
17:9
18:34
21:16777215
23:0
19:12
20:13 
22:1.3 
9:14199067770 
15:[0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0]
16:false
252:76 
]
```

## Fields

| Idx | Name           | Comments       |
|-----|----------------|----------------|
| 0   | GuildID        | UUID |
| 1   | MemberIDs  | Array of CharacterIDs |
| 2   | Members  | Array of character names |
| 4   | MemberRanks | Describes which players have which ranks (8=leader) |

