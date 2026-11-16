# Rival profile

**My rival:** RinseKit POD, a 1.5-gallon tank that stores tap pressure. It is Product B in my competition survey (instrument.md). Below, i is PORTALO and j is RinseKit.

**competition/rival.md was never committed.** I didn't submit the Week 7 file, so the two numbers this assignment expects from it, the rival's price and my estimate of its unit cost, are worked out here, with where each one actually comes from.

## The rival's price: in hand

| Where | Price | Source |
|---|---|---|
| Costco | $94.99 | In-store price reported at several warehouses (app.warehouserunner.com, item 1461718) |
| Other retailers | $109.95 | incycle.com |
| List | $140 | OutdoorGearLab review; GearJunkie |

instrument-notes.md already gave $95 to $140. **Working figure: $95.** Costco carries it, it is the lowest price a Southern California buyer can easily find, and someone comparing prices before spending around $100 would find it. $140, the list price, is the high end.

## The rival's unit cost, c_j: assumed, $30 to $50

Nobody publishes RinseKit's cost, so this is built backwards from its prices.

1. Costco's markup on branded goods is widely reported to be capped at about 14–15%. At $94.99, Costco would be paying RinseKit about $82 a unit.
2. A consumer-hardware brand selling through big retailers typically needs a gross margin of roughly 40–60% on its wholesale price to cover marketing, returns, warranty and overhead. On $82, that puts one landed unit at about $33 to $49.
3. Cross-check from the list price: $140 with a typical 50% retail margin is about $70 wholesale. At the same brand margin, that is $28 to $42.

The two routes give about $28 to $50. **I use $30 to $50, with $40 as the working figure.** c_j here means RinseKit's cost of one more unit delivered to the retailer, not including the retailer's markup.

**Why I can't narrow it further.** Most of the range comes from one number I am assuming, RinseKit's margin. Narrowing it would take a teardown, a factory quote for a comparable tank, or RinseKit's own figures, and I have none of those. As a sense check, my own landed cost is $17 to $25 for a 7 oz bottle. RinseKit's is a 6½ lb tank with a hose, valve and adapters, so a cost around twice mine is plausible.

## The eight parameters

| Parameter | What it is | Status | Where from, or what I assume and why |
|---|---|---|---|
| a_i | PORTALO demand with both prices at zero | Coming from the survey | Condition 1: Q11, both free |
| b_i | PORTALO customers lost per $1 on PORTALO's price | Coming from the survey | Condition 2 against 1: Q12 (A at the respondent's top price, B free) against Q11 |
| d_i | RinseKit customers PORTALO gains per $1 RinseKit raises its price | Coming from the survey | Condition 3 against 1: Q13 (B at the respondent's top price, A free) against Q11 |
| c_i | PORTALO's cost per unit | In hand | profit/inputs.md: $8.36 to $18.55 per unit sold from stock already paid for. $25 to $44 if the unit has to be made, which adds the $17 to $25 landed cost. The first applies to the 230 speculative units, the second to any reorder |
| a_j | RinseKit demand with both prices at zero, in my market | Coming from the survey | Condition 1: Q15, both free |
| b_j | RinseKit customers lost per $1 on RinseKit's price | Coming from the survey | Condition 3 against 1: Q17 (B at the respondent's top price, A free) against Q15 |
| d_j | PORTALO customers RinseKit gains per $1 PORTALO raises its price | Coming from the survey | Condition 2 against 1: Q16 (A at the respondent's top price, B free) against Q15 |
| c_j | RinseKit's cost per unit | Assumed | $30 to $50, working figure $40. See the section above |

The fixed commitments are not among the eight, but for completeness:

| Parameter | Status | Where from |
|---|---|---|
| f_i | In hand | $4,525 to $9,893 over 12 months, profit/inputs.md |
| f_j | Not measured, and not assumed | See below |

**On f_j.** RinseKit's fixed commitments can't be measured from outside, and I am not putting a number on them. They do not change the equilibrium prices at all: f drops out when each firm sets the derivative of its profit with respect to its own price to zero, so both best-response lines are the same whatever f_j is. f_j only decides whether RinseKit is profitable at those prices. A brand that has stayed on Costco and REI shelves for years is presumably covering its fixed costs, but that is an inference, not a number.

### What "coming from the survey" really means

Three things stand between the survey and those six numbers.

1. **Shares, not units.** The survey gives the share of screened-in respondents who would get one under each price condition. Turning shares into a, b and d in units needs N, the number of people in my market, which is 170 to 360 in profit/inputs.md. That N is my estimate, not a count, so an assumption sits under all six.
2. **RinseKit's demand in my market, not RinseKit's demand.** a_j, b_j and d_j will describe Torrance surf families. RinseKit sells nationally and sets one price for the whole country, so its real best response is not a response to my slice of the market. For the model I assume it responds to my market as if that were its whole market. In practice it would probably not notice PORTALO at all, which would make RinseKit's price close to fixed from where I stand.
3. **The famous rival.** Anyone who recognises the tank may give a top price for B near its shelf price rather than what it is worth to them (instrument-notes.md, section 1). Q22 lets me estimate b_j and d_j with and without those respondents in Week 12.

## My prediction: is d_i larger or smaller than d_j?

[TO BE FILLED IN FROM MY ANSWERS]

**Prediction:** [d_i larger than d_j, or smaller]

**What makes it hard for a RinseKit customer to come to PORTALO** (this holds d_i down): [money, effort, habit, social risk]

**What makes it hard for a PORTALO customer to leave for RinseKit** (this holds d_j down): [money, effort, habit, social risk]

**Which list is shorter, and so which way the flow favors:** [ ]

**How confident I am:** [ ]

**What would change my mind:** [ ]
