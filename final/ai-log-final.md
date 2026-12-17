# AI supervision log, final

I used Claude throughout the semester: to read files, run calculations, build curves, and draft writing that I then checked and edited. These are the places where it could not do the job, with the incidents and the numbers.

## Where it was fluent and wrong

**1. My Week 6 funnel.** I told it "9 people, 4 people didn't get past the first question." It recorded 10 approached, 9 started, 4 screened out at the age question and **5 finished**, and built scale.md on those numbers. In fact **nobody** from that 29 September session submitted anything. Neither of us opened the Responses tab. Prof. Hatch then praised "ten approached, five finished is fifty percent" in his feedback, so a wrong number had reached my instructor before I caught it. I corrected it with him by email in October. The tool can turn a vague sentence into a confident table, and it has no way of checking that against something it can't see.

**2. My GitHub links.** Every Canvas link it gave me in September used `DIsarner`, with a capital I. My username is `Dlsarner`, with a lowercase L. In the fonts we were both reading, the two look identical. It only came out when I sent a screenshot of my repo. Any link I had pasted from it would have been broken.

**3. The Week 5 practice data.** It reproduced every answer-key number on muscle-cola.csv and called the gap between 11 and 12 respondents "a real feature of the data." Later, Prof. Hatch announced that the quantity_at_P0 column was made up: every value was exactly double. Row 37 was 2 × 0, not someone contradicting themselves. Matching the answer key proved the arithmetic was right. It did not prove the data was real, and neither of us ran the one-line check (does the ratio vary between people?).

## Where it needed a judgment it wasn't allowed to make

**4. A response I deleted.** In the Milestone I data, it found a 30 September response that I had deleted in Google Forms but that was still in the linked Sheet. It couldn't tell which channel it came from or whether it was real. I had to say it was the one response from Luke's group. It then argued I should keep it, because deleting a low answer for looking "bad" pushes the curve up. That was right, but the decision about the fact was mine.

**5. The paragraphs about my own data.** Week 5 Part 3 and Milestone I section 6 both had to come from someone who had seen the numbers. It could tell me that people who rated PORTALO 8–10 named a median of $32.50 against $47.50 for those who rated it 1–4, but it couldn't say why. My explanation, that people who assume something is expensive like it less, came from watching people's reactions in the Torrance lot.

## Where checking caught it

**6. The fitted curve.** In Milestone I, its linear fit predicted 22.3 buyers out of 21 at $0, went negative above $78.70, and overstated demand at the campaign price by 30% (7.8 buyers against 6 counted). I checked the fit against the staircase instead of trusting it. The failure traced back to the sample mixing two groups, parents and surfers. That became my main finding, and it's why Milestone II used the staircase.

## What I take from it

The tool was reliable at arithmetic and unreliable at anything it couldn't see: what happened in a parking lot, what a respondent meant, which letter is in my username. Every real error this semester entered at the boundary between what I knew and what I typed. None of them came from the calculations.
