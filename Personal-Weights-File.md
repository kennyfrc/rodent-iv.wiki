```
; feel free to ignore. this is just my personal weights file for analysis purposes

; Kenn personality for Rodent IV chess engine
; Kenn likes closed positions
setoption name PawnValueMg value 90
setoption name KnightValueMg value 380
setoption name BishopValueMg value 390
setoption name RookValueMg value 530
setoption name QueenValueMg value 1160
setoption name PawnValueEg value 110
setoption name KnightValueEg value 360
setoption name BishopValueEg value 400
setoption name RookValueEg value 650
setoption name QueenValueEg value 1190
setoption name KeepPawn value 1
setoption name KeepKnight value 0
setoption name KeepBishop value 2
setoption name KeepRook value 0
setoption name KeepQueen value 0
setoption name BishopPairMg value 51
setoption name BishopPairEg value 71
setoption name KnightPair value -1
setoption name RookPair value -11
setoption name KnightLikesClosed value 8
setoption name RookLikesOpen value 3
setoption name ExchangeImbalance value 10
setoption name MinorVsQueen value 10
setoption name Material value 90
setoption name OwnAttack value 300
setoption name OppAttack value 100
setoption name OwnMobility value 50
setoption name OppMobility value 200
setoption name FlatMobility value 50
setoption name KingTropism value 30
setoption name PrimaryPstWeight value 58
setoption name SecondaryPstWeight value 40
setoption name PiecePressure value 120
setoption name PassedPawns value 100
setoption name PawnStructure value 150
setoption name Lines value 110
setoption name Outposts value 125
setoption name Space value 110
setoption name PawnShield value 120
setoption name PawnStorm value 150
setoption name DoubledPawnMg value -8
setoption name DoubledPawnEg value -21
setoption name IsolatedPawnMg value -8
setoption name IsolatedPawnEg value -21
setoption name IsolatedOnOpenMg value -14
setoption name BackwardPawnMg value -7
setoption name BackwardPawnEg value -14
setoption name BackwardOnOpenMg value -14
setoption name FianchBase value 10
setoption name FianchKing value 10
setoption name ReturningB value 5
setoption name PawnMass value 150
setoption name PawnChains value 150
setoption name PrimaryPstStyle value 1
setoption name SecondaryPstStyle value 4
; little things, not accessible via UCI options
setoption name blockedcpawn value -17
; non-eval stuff
setoption name Contempt value 5
setoption name SlowMover value 100
setoption name Selectivity value 175
setoption name SearchSkill value 10
setoption name BookFilter value 20
setoption name GuideBookFile value guide/active.bin
setoption name MainBookFile value rodent.bin
```