Recently I have added Futility Pruning and Delta Pruning into FoxSEE. I want to share some thoughts on choosing the margin value.  
***This article would be focusing on Futility Pruning first, and Delta Pruning would be explained in a separate page.***

For Futility Pruning, the margin value needs to be equal to or above the largest possible gain from making that move. As most of us have already agreed, Futility Pruning should only be used under the following conditions:

```
!in_check && !gives_check && !is_capture_move && alpha > -MATED && beta < MATED
```

This leaves us a question: what is the largest possible gain from a move (at a frontier node) that is not a capture and does not give a check?

I think that would be a combination of the following:
1. A move raises positional value to the maximum
2. A promotion move
3. A move double attacks opponent's pieces

For type 1 moves, it is very straight; all needs to be done is adding the maximum positional value to the margin. In FoxSEE, it is 90.

For type 2 moves, it is also very simple, we need to add (Promotion Piece - Pawn) to the margin.

For type 3 moves, we need to find out what is the maximum gain from a double attack. Remember that double-attacks on kings are excluded because that would be a "check" move.

Here are some positions I have set up for illustration:

`8/8/8/2b1n3/8/3P4/8/8 w - - 0 1`  
```
- - - - - - - - 
- - - - - - - - 
- - - - - - - - 
- - ♝ - ♞ - - - 
- - - - - - - - 
- - - ♙ - - - - 
- - - - - - - - 
- - - - - - - -
```
White can move `d3d4`. It is not a capture move, neither checks the king. However, the opponent has no escape from losing a minor piece in the next move. (There are special conditions where this does not apply; however, we only need to consider the ceiling here).

`8/8/8/8/3n4/8/8/2R3Q1 b - - 0 1`  
```
- - - - - - - - 
- - - - - - - - 
- - - - - - - - 
- - - - - - - - 
- - - ♞ - - - - 
- - - - - - - - 
- - - - - - - - 
- - ♖ - - - ♕ - 
```
Black can move `d4e2` and either a queen or a rook would be captured in the next round.

`8/8/8/3b4/8/1R6/6Q1/8 w - - 0 1`  
```
- - - - - - - - 
- - - - - - - - 
- - - - - - - - 
- - - ♝ - - - - 
- - - - - - - - 
- ♖ - - - - - - 
- - - - - - ♕ - 
- - - - - - - - 
```
The same thing here, either a rook or a queen would be captured.

Assuming our opponent saves the piece with a larger value, below is the list of gains from some of the possible double-attacks (again, kings are not necessarily to be included):

- Pawn x Queen/Rook = Rook - Pawn
- Pawn x Rook/Knight = Knight - Pawn
- Knight x Queen/Rook = Rook - Knight
- Bishop x Queen/Rook = Rook - Bishop

Now hopefully it is clear that the largest possible material gain is `Rook - Pawn`. Combine with the maximum  gain in positional value, in FoxSEE, the static safe margin has been defined as:
 ```
(Rook - Pawn) + Max Positional Value
```

If it is a promotion move, the following dynamic margin needs to be added on top of the static margin above:
```
Value_Of(Promotion Piece)
```

### Words at Last
This article is only about sharing the thought process. The actual value provided as a result might be somewhat "overly safe"; the chance to double attack a rook & a queen while improving the positional value to the maximum can barely happen in real chess games. A slightly smaller margin may find a better balance between pruning efficiency & accuracy.