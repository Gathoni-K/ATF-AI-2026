# NOTES.

1. To get the value of the last item in a list, use [-1]
2. Positions of the items in a list can be rearranged as well, to do that, one must reassign the positions like so:

    position[a], position[b] = position[b], position[a]
    <!-- provided position is the name of the list, what happens here is that the specific items on the right side get reassigned to the places on the left side -->

## Element-wise comparison.

- This is the comparison between 2 sequences position by position producing one result per element rather than a single True/False.
- The reason for choosing this over whole-list comparison boils down to whether you require an answer for each item or a single answer about the whole collection.
- This is used when:
1. one needs to know which elements match
2. when position matters, comparing two parallel sequences
3. when filtering, mapping or masking, to keep, drop or transform each element independently.
4. when feeding into a reducer such as any, all, sum, min, max, count
5. in numeric/vectorized work.
   
- The usual pattern to follow is element-wise then collapse


**When data arrives pre-ordered, order is information. Index difference = time dfference**

## Understanding Functions.

- Lord, Kaggle has humbled me with this one I cannot even begin to imagine what leetcode will do to me, so anyway, designing functions often involves working backwards from the result that is needed.
- To properly build a function, you must understand:
1. What do I want my program to produce?
2. What information is needed for the intended result?
3. WHat operations will transform that information?
4. Which operations belng together?
5. In what order must they happen?
6. How do I make the resulting pieces work together?

- And with that you have successfully birthed a function, then for composition, look at how the functions pass information to one another.
- Real power lies in recognizing the kind of operations needed.