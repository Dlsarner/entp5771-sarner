# Best responses

Everything in this file uses the book's supplied parameters from *How Differentiation Preserves Margin*, not my survey, which is in the field until 22 November.

| Parameter | Both firms |
|---|---|
| a | 2,600 |
| b | 2.0 |
| c | $230 |
| f | $450,000 |

Demand: `q_i = a_i − b_i p_i + d_i p_j` and `q_j = a_j − b_j p_j + d_j p_i`
Profit: `π_i = (p_i − c_i) q_i − f_i`

Setting the derivative of my profit with respect to my own price to zero gives my best response:

`p_i = (a_i + b_i c_i + d_i p_j) / (2 b_i)`

The rival's is the same with i and j swapped. Solving the two together, with a, b and c the same for both firms:

`p_i* = (a + b c)(2b + d_i) / (4b² − d_i d_j)`

At that price my quantity is `q_i = b (p_i − c)`, so my profit is `b (p_i − c)² − f`.

## 1. Why the direction matters more than the amount

Total switching is held at d_i + d_j = 2.2 in all three cases.

| Case | d_i (I gain) | d_j (I lose) | My price | My units | My profit | Rival's price | Rival's profit |
|---|---|---|---|---|---|---|---|
| A | 0.3 | 1.9 | $852.75 | 1,246 | $325,646 | $1,170.06 | $1,317,419 |
| B | 1.1 | 1.1 | $1,055.17 | 1,650 | $911,819 | $1,055.17 | $911,819 |
| C | 1.9 | 0.3 | $1,170.06 | 1,880 | $1,317,419 | $852.75 | $325,646 |

[CHECK: compare these with the table in How Differentiation Preserves Margin, then replace this line with "These match the book's table," or say where they differ.]

**The swing.** Moving from A to C, with the same two firms and the same total switching, raises my equilibrium price by $317 and my profit by about $992,000, from $325,646 to $1,317,419, roughly four times as much.

A and C are mirror images: the rival's numbers in A are mine in C. Whichever firm the switching flows toward ends up with the high price and the high profit.

**What my own equation fails to tell me.** My equation shows how many of their customers I gain (d_i) and how many customers I lose in total when I raise my price (b_i), but not how many of the ones I lose go to the rival rather than out of the market. That is d_j: it appears only in the rival's equation, and it sets how hard the rival's price follows mine, so without it I can't predict the p_j that my own equation needs as an input. In case C, reading d_i = 1.9 off my own equation and assuming switching runs equally in both directions would predict a profit of about $2.56 million, nearly double the real $1.32 million.

*A note on the wording of the question.* It says my own demand equation is identical in all three cases. Under the definitions above, d_i sits in my equation and changes from 0.3 to 1.9, so strictly it isn't. What is identical is a, b, c, f and the total amount of switching, which is everything a single equation would lead me to think mattered.

## 2. Best responses, and where they meet

Case B, d_i = d_j = 1.1:

- My best response: `p_i = 765 + 0.275 p_j`
- The rival's best response: `p_j = 765 + 0.275 p_i`

![Both best-response lines for case B, crossing at $1,055.17](best-responses.png)

**The intersection** is at $1,055.17 for both firms, each selling 1,650 units for a profit of $911,819. That is the same answer as case B in section 1, reached by a different route. Holding the rival at $1,055.17, I checked every price within $50 either side of mine in one-cent steps, and none earns me more.

It is not an agreement and it is not collusion. Neither firm has talked to the other. Each line is one firm doing the best it can at whatever price the other charges, and the intersection is the only pair of prices where both are already doing that.

**The follow rate** is `d_i / 2b_i = 1.1 / (2 × 2.0) = 0.275`. If the rival raises its price by $10, my best price rises by $2.75.

I follow partway because the rival's increase sends me 1.1 extra customers per dollar, and the best use of them is to take some as margin and keep some as volume; matching their increase in full would cost me 2 customers per dollar (b_i), more than their increase sent me.

Since d_i has to be smaller than b_i (otherwise both of us raising prices together would win me customers), the follow rate is always below one-half. I never follow all the way.

**When d_i = 0.** My best response becomes `p_i = (a_i + b_i c_i) / (2 b_i)`, which is $765 here, and the rival's price has disappeared from the formula. My best price no longer depends on anything the rival does. They can cut to nothing or double their price, and $765 is still my best answer. On the chart, that is the dotted vertical line.

That is what differentiation buys: independence. A rival's price cut takes none of my customers, so I have no reason to cut back. It does not hand me a higher price by itself. With these numbers, $765 is below the $1,055 of case B, because with d_i = 0 I also stop gaining customers when they raise. A higher price has to come from the other things differentiation changes: more appeal (a_i) and less sensitivity to my own price (b_i).
