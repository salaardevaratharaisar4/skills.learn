# Phase 01 — Module 01 Assessment Record

- **Module:** Introduction to Programming
- **Date completed:** 2026-12-10
- **Learner level:** Beginner
- **Assessment format:** Guided practice, pseudocode, IPO check and flowchart construction
- **Overall outcome:** Passed; module marked complete by the coach
- **Confidence reported:** C — confident enough to solve problems independently
- **Scored evidence:** Practice 01 was previously evaluated at 9/10. The remaining exercises were evaluated qualitatively as correct/passed; no combined numeric module score was assigned.

## Topics assessed
- Algorithms and step-by-step problem solving
- Pseudocode and assignment notation
- IPO: Input, Process, Output
- Flowchart symbols: oval, parallelogram, rectangle and diamond
- Sequential flowcharts
- Decision-making and condition branches

## Questions, learner answers and feedback

### Practice 01 — Simple Interest algorithm and pseudocode

**Task:** Write an algorithm and pseudocode to calculate simple interest.

**Learner's algorithm:**
```text
steps:
1. start
2. read p,r,t
3. perform the calculation with formula p*r*t/100
4. store the value as simple interest(si)
5. print si
6. stop
```

**Learner's pseudocode:**
```text
start
input P.R,T
Declare SI=P*R*T/100
print(SI)
stop
```

**Assessment:** Correct overall sequence, inputs, formula and output. Score recorded at the time: 9/10.

**Feedback:** Prefer INPUT P, R, T and SI ← (P * R * T) / 100. Explain assignment separately from variable declaration.

### Practice 02 — Rectangle area

**Task:** Write an algorithm and pseudocode to calculate the area of a rectangle.

**Learner's algorithm:**
```text
start
read length,breadth
multiply length and breadth
store the result in area
print area
stop
```

**Learner's pseudocode:**
```text
start
length<-10
breadth<-5
Area<-length*breadth
print(Area)
stop
```

**Assessment:** Correct. Feedback suggested using INPUT length, breadth for a general solution rather than fixed example values.

**IPO follow-up question:** Identify the input, process and output.

**Learner's answer:**
- Input: Length and breadth
- Process: Multiplication
- Output: Area
- Confidence: Confident

**Assessment:** All three IPO elements correct.

### Practice 03 — Flowchart symbols

**Task:** Explain what each of the four basic flowchart symbols represents.

**Learner's answer:**
```text
oval-->start or end
parallelogram-->input or output
rectangle-->process
diamond-->decision
```

**Assessment:** All four answers correct.

### Practice 04 — Simple Interest flowchart

**Task:** Give the flowchart steps in order and name the symbol for each.

**Learner's answer:**
```text
start-->oval
input p,r,t-->parallelogram
multiply p*r*t/100-->rectangle
print-->parallelogram
stop-->oval
```

**Assessment:** Correct order and symbol mapping for all five steps.

### Practice 05 — Decision-making flowchart

**Task:** Describe a flowchart to check whether a number is positive or negative. Use a diamond for the condition.

**Learner's answer:**
```text
start(oval)start(oval)
read number(parallelogram)
check condition number>=0(diamond)
if yes print positive(parallelogram)
else print negative(parallelogram)
stop
```

**Assessment:** Correct symbol choices and overall branching structure. One important logic correction was required:
- Positive: number > 0
- Negative: number < 0
- Zero: number = 0, so it should have its own outcome.

**Corrected logic:**
```text
START
    INPUT number
    IF number > 0 THEN
        PRINT "Positive"
    ELSE IF number < 0 THEN
        PRINT "Negative"
    ELSE
        PRINT "Zero"
    END IF
STOP
```

## Strengths demonstrated
- Can organize a simple solution into ordered algorithm steps.
- Understands basic pseudocode and arithmetic expressions.
- Correctly distinguishes input, process and output.
- Correctly identifies and applies the four fundamental flowchart symbols.
- Can construct a sequential flowchart and a basic decision flowchart.
- Reports confidence in solving similar problems independently.

## Weak area / revision target
- Be careful with boundary conditions. The condition number >= 0 includes zero, so it cannot by itself mean positive.
- Practise mutually exclusive branches and explicit handling of special cases such as zero.

## Completion decision
- [x] Guided practice completed
- [x] Core concepts demonstrated
- [x] Feedback and correction provided
- [x] Module marked completed by the coach
- [ ] A separate timed, independent module exam was not conducted

**Next module:** Phase 01 — Module 02: Introduction to Programming Languages.
