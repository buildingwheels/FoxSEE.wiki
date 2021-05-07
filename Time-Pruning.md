I came up with this idea after watching a game which FoxSEE had +2 advantage but could not (or did not bother to) find a breakthrough in the position. It kept making redudant moves without making any actual progress.

The idea of "Time Pruning" is really simple:

**Reduce the score returned from q_search by number of plies from the root.**

In pseudo code, it looks like this:
```
if depth == 0 {
   score = q_search();

   if !on_pv {
      return score;
   }

   time_discount = current_full_move_count - root_full_move_count;

   if score > time_discount {
      score -= time_discount;
   } else if score < time_discount {
      score += time_discount;
   } else {
      score = 0;
   };

   return score;
}
```

This helps in mainly two aspects:

1. It encourages FoxSEE to find breakthroughs in the position; otherwise the score for the same position would decay after time.
2. It helps to cut off branches with redudant moves; this is also the reason why I consider it as a pruning technique.