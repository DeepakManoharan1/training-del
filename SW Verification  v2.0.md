# **Software Verification** 

REVISION 1.0 



#### **PROGRAM OBJECTIVES** 

- To understand: 

Verification - in general Verification - as performed in non-safety domain Verification - as practiced in safety-critical domain (Avionics, for e.g.) The mind-set needed to perform effective verification Difference between verification and validation 



Types of Verification (Review, Analysis and Testing) – Concepts and Techniques 

C expleo J 

#### **COURSE STRUCTURE** 

- The Context of Verification 

- Checking and Trying – General  Ideas 

- Skills, verifier should have 

- Rapid Software Testing – A brief case study 

- Software Verification 

Review and Analysis 

Testing 

- Testing Techniques 

- Coverage Analysis 



C expleo J 

# **Context of Verification** 

**4** Presentation title  |  © Expleo  |  Internal  |  Version 1.0 

**Confidential** 

#### **CONTEXT OF VERIFICATION** 





<!-- Start of picture text -->
IMMIGRATION<br>CONTROL<br>RULES<br>CARTOONSTOCK<br>.com<br>earch ID:dpan2478<br><!-- End of picture text -->





<!-- Start of picture text -->
"No, I don't have a criminal record-do I<br>need one?"<br><!-- End of picture text -->

C expleo J 

**Confidential** 

#### **CONTEXT OF VERIFICATION** 

- Check or review it, and 

- Try or test it 

#### **CONTEXT OF VERIFICATION - REVIEW** 



<!-- Start of picture text -->
Ok?<br>Check if it looks<br>Telephone Bill<br>Food bill<br>Italy Air<br>CLASS<br>EXCLUSIVE FIRST CLASS D5 GATE<br>FLIGHTLOVE2739 SET<br>FROM<br>HOME THE ETERNAL CITY<br>TIME<br>1805 While He<br>BOARDINGPASS<br>Boarding Pass<br><!-- End of picture text -->



<!-- Start of picture text -->
Cexpleo)<br><!-- End of picture text -->

#### **CONTEXT OF VERIFICATION - TEST** 



<!-- Start of picture text -->
Try and<br>see if it<br>HTCEVO works?<br>Xneria X10<br><!-- End of picture text -->







C expleo J 

#### **CONTEXT OF VERIFICATION** 

What is the purpose of performing this verification (reviews and/or testing)? 

_<u>Let’s discuss</u>_ 

#### **CONTEXT OF VERIFICATION** 

QUALITY and BUG? 

QUALITY - Is value to some person (who matters) 

BUG - Is anything about the product that threatens its value 



<!-- Start of picture text -->
NOTSUREIFITSASOFTWARE<br>BUG<br>ORA FEATURE<br><!-- End of picture text -->

C expleo J 

#### **DIFFERENT PRODUCTS – NON-SAFETY DOMAIN** 





<!-- Start of picture text -->
1950s 1940s 1950s 19808 1970s<br>19605 19905 2000s 20105<br><!-- End of picture text -->



C expleo J 

#### **DIFFERENT PRODUCTS – SAFETY DOMAIN** 











C expleo J 

#### **VERIFICATION SKILLS** 

## What skills should the verifier have? 



C expleo J 

**SHOWTIME:** DETECTIVE STORY 

### <u>Detective Story</u> 



C expleo J 

#### **Exercise – THE INDEPENDENT** 



<!-- Start of picture text -->
Il'sared-letterdayliisallyouneed<br>Tragedyof 20p<br>gold-medal<br>INDEPENDENT rower<br>LsBertgay?<br>The<br>paper<br>today<br>Thehousingcrisis<br>ofCoalitionBritain<br>Ewhinivecoke Shukcor<br>NHSB noshakc?<br>Seniordoctorsrevolt Mel'sHell<br>againsthealthreforms<br><!-- End of picture text -->



<!-- Start of picture text -->
C expleo J<br><!-- End of picture text -->

#### **RAPID SOFTWARE TESTING - MAGIC AND TESTING** 

**<u>How to palm a coin</u>** 

###### **<u>Mind Reading Card Trick</u>** 

##### **RAPID SOFTWARE TESTING - MAGIC AND TESTING** 

Learning to perform magic and learning to figure out magic tricks require us to develop observational skills, and to recognize things that deceive us. Most non-magicians fail to consider possibilities that come easily to magicians; devices, coins, or cards can be gimmicked. Non-magicians only think about normal cards. You need to think outside of the box to be a magician or to figure out how the magician does his work. This kind of reasoning and deduction are key assets to being a tester. There isn’t _really_ such a thing as magic but there clearly is such a thing as deception. As the magician becomes more experienced and more wise to the practice, he should be able to reverse-engineer tricks by using patterns that he already knows about magic. Once you’ve seen one kind of trick, similar tricks aren’t so mysterious because you have heuristics that you can use to recognize how it’s done 



C expleo J 

#### **RAPID SOFTWARE TESTING - MAGIC AND TESTING** 



<!-- Start of picture text -->
Magic Tricks are Like Programs<br>Our thinking is limited<br>Magictrickswork<br>Wemisunderstandprobabilities<br>forthe samereasons<br>Weusethewrongheuristics<br>that bugs exist<br>Welackspecialized knowledge<br>We forget details<br>We don't pay attention to the right things Studying magiccan<br>helpyou develop<br>The world ishidden<br>the imagination<br>states to find better bugs<br>sequences<br>processes Testing magic is<br>attributes indistinguishablefrom<br>variables testing sufficiently<br>advanced technology<br>identities<br>47<br><!-- End of picture text -->



<!-- Start of picture text -->
Cexpleo)<br><!-- End of picture text -->

#### **EXERCISE – PATTERN MATCHING** 

- A program takes lines of input as input 

- A test case is one line of input 

- A line either matches or does not match 

- Describe the pattern of things that match 

- The first three test cases [match the pattern] 2, 4, 6 

   - 4, 6, 8 

   - 8, 10, 12 



_Once you determine, given a pattern you should be able to tell whether it’s a match or not_ 

C expleo J 

**SHOWTIME:** GORILLA STORY 

<u>Video 1</u> 

<u>Video 2</u> 

# **Software Verification** 

**23** Presentation title  |  © Expleo  |  Internal  |  Version 1.0 

#### **REVIEWS** 

**Review** is a qualitative assessment of correctness 

- Review of Software Requirements 

- Review of Software Design 

- Review of Code 

- Review of Test Artefacts 

_Review_ **_<==>_** _Scrutiny, Inspection, Code-walkthrough_ 

#### **REVIEWS** 



<!-- Start of picture text -->
Reference  Item to be reviewed<br>(REQ/DES/…)<br>Review<br>of Item<br>Checklist<br>Standard<br><!-- End of picture text -->

#### **CODE REVIEW** 



<!-- Start of picture text -->
Software Design Source Code Item<br>Code<br>Review Code Review Checklist<br>Coding Standard<br>Static Analysis Report<br><!-- End of picture text -->

C expleo J 

#### **CODE REVIEW** 

###### Aspects checked during code review 

- Software Configuration Management 

- Functional 

- Coding Standard 

- Technical Quality/Programming Aspects 

- Static Analysis Metrics 

#### **ANALYSIS** 

###### **Analysis** is a repetitive assessment of correctness 

- Requirements Coverage Analysis 

- Structural Coverage Analysis 

- Worst-case Stack Analysis 

- Worst-case Execution Timing Analysis 

We will come back to this later…. 

#### **SOFTWARE TESTING** 

The purpose of testing is to demonstrate that the software satisfies the requirements and to demonstrate with a high degree of confidence that it does not contain any features which could result in erroneous operations. 

#### **SOFTWARE TESTING – Different views** 

###### Checking programs against specification 



<!-- Start of picture text -->
Customerrequirement OurSolution<br><!-- End of picture text -->



<!-- Start of picture text -->
1.Haveonetrunk<br><!-- End of picture text -->

- 2.Havefour legs 3.Shouldcarryloadboth passenger&cargo 

- 4.Blackincolor 

- 5,Shouldbeherbivorous 



<!-- Start of picture text -->
1.Haveonetrunk<br><!-- End of picture text -->

- 2.Havefourlegs 3.Shouldcarryloadboth passenger&cargo 

- 4.Blackincolor 

- 5.Shouldbeherbivorous Our Value add: Alsogivesmilk@ 

Cexpleo ) 

#### **SOFTWARE TESTING – Different views** 

- Finding bugs in programs 

- Determining user acceptability 

- Understanding the limits of performance 

- Convincing oneself that the job is finished 

- Ensuring that a system is ready for use 

- Gaining confidence that a system works 

- Evaluating the capabilities of a system 

#### **SOFTWARE TESTING – THE MINDSET** 

###### What do you think? 

- Bugs/Errors are present in a system 

- The system is bug/error free 

###### What will make you happy? 

- Tests passing 

- Tests failing 

###### What does it take to say? 

- The system works 

- The system does not work 

#### **SOFTWARE TESTING – ART OR SCIENCE?** 

###### What’s your view? 



C expleo J 

#### **SOFTWARE TESTING – APPROACHES** 

###### **Black Box Testing** 

Also known as – Functional, Requirement based or Specification based testing 



<!-- Start of picture text -->
Inputs Outputs<br><!-- End of picture text -->



<!-- Start of picture text -->
Outputs<br><!-- End of picture text -->

#### **SOFTWARE TESTING – APPROACHES** 

###### **White Box** 

_Structural or glass box testing_ 



<!-- Start of picture text -->
Vos<br>Vour Outputs<br>Inputs<br> Cp<br><!-- End of picture text -->

C expleo J 

#### **BLACK BOX** 

###### **Example 1  – Two Input system** 

**Specification** – _The system takes two inputs (integers) from the user and displays the smaller number_ . 



<!-- Start of picture text -->
a y<br>Two-input<br>b<br>system<br><!-- End of picture text -->

###### <u>Questions:</u> 

- Prove that it works 

- Prove that it does not work 

#### **BLACK BOX** 

###### **Example 2 – Enhanced two input system** 

**Specification** – _The system takes two inputs (integers) from the user and displays the smaller number if both inputs are positive, else displays the bigger number if both are negative. In all other cases, it displays zero._ 



<!-- Start of picture text -->
a y<br>Enhanced<br>b<br>2-I system<br><!-- End of picture text -->

###### <u>Questions:</u> 

- Prove that it works 

- Prove that it does not work 

### <u>Exercise: Choosing the bigger number</u> 

**38** Presentation title  |  © Expleo  |  Internal  |  Version 1.0 

#### **SOFTWARE TESTING – EXERCISE (Choosing the bigger number)** 



<!-- Start of picture text -->
A B<br>X Y<br>B_N<br><!-- End of picture text -->

###### **User Requirement** : 

If X is greater than 25, then the software shall determine the bigger of A and B and store it in Y 





C expleo J 

#### **SOFTWARE TESTING - EXERCISE** 

###### **Software Requirements** 

1. When X is greater than 25, the software shall determine the bigger of A and B and store it in Y 

2. When X is greater than 25, and A and B are equal, the software shall store the value of A in Y 

3. When X is equal to 25, the software shall store the difference between absolute values of A and B in Y 

4. When X is less than 25, the software shall assign the zero to Y 

#### **SOFTWARE TESTING – Test Framework and Harness** 

- Driver Program 

- Inputs 

- Unit under test (Module under test) 

- Stubs 

- Outputs 

- Results 

###### Important Terms: 

- Test Cases 

- Test Procedures 

- Test Results 

#### **SOFTWARE TESTING - Techniques** 

- Equivalence Class Partitioning 

- Boundary Value Analysis 

- State Transition Testing 

- Error Guessing 

#### **SOFTWARE TESTING TECHNIQUES - ECP** 

###### C = A > 250; 



<!-- Start of picture text -->
•<br>A’s range -32768 to 32767<br>•<br>C’s range is (FALSE, TRUE)<br>Choosing values for A<br>Case 1<br>-32768 0 250 32767<br>-32768 250 32767<br>Case 2<br>-32768 32767<br>Case 3<br><!-- End of picture text -->



<!-- Start of picture text -->
-32768<br><!-- End of picture text -->

**32767** 

#### **SOFTWARE TESTING TECHNIQUES - ECP** 

- Valid Class 

- Invalid Class 

In case A’s operating range was 0..500 

<u>VALID</u> 

- A value within 0..500 (including the extremes) is VALID 

###### <u>INVALID</u> 

- Any value output side of 0..500 is INVALID 

#### **SOFTWARE TESTING TECHNIQUES – BVA** 



<!-- Start of picture text -->
+ u(t)<br>15<br>05<br>-05<br>-1<br>15<br><!-- End of picture text -->



C expleo J 

#### **SOFTWARE TESTING TECHNIQUES – BVA** 

###### **Range** 

Consider range of m to be -32767 to 32768 

###### **Condition** 

(m > 35) 

###### **Boundaries to be considered** 

- Data Boundary 

- Partition Boundary 



**-32768 0 35 32767** 

###### **Values** 

-32768, -32767, -16384, 0, 16384, 32766, 32767, 

34, 35, 36 

#### **SOFTWARE TESTING TECHNIQUES – State Transition Testing** 



<!-- Start of picture text -->
Dead<br>Born<br>Married<br>Divorced<br><!-- End of picture text -->

#### **SOFTWARE TESTING TECHNIQUES – STT (ATM)** 



<!-- Start of picture text -->
2 nd<br>Not OK Try Not OK<br>Start<br>1 st<br>Card Inserted PIN OK<br>Try<br>3 rd<br>Try<br>Enter PIN<br>Wait<br>PIN OK<br>for<br>Not OK<br>PIN<br>PIN OK<br>Access<br>to  Eat<br>Account Card<br><!-- End of picture text -->

#### **SOFTWARE TESTING TECHNIQUES – STT** 

- Finite State Machine 

- Specification 

- States 

- Transitions 

- Inputs 

- Outputs 

- Valid Transitions 

- Invalid Transitions 

#### **SOFTWARE TESTING TECHNIQUES – STT (how do we test)** 

- Test 1 

- Test 2 

- Test 3 

• ….. 

#### **SOFTWARE TESTING TECHNIQUES – Error Guessing** 

- I think the developer wouldn’t have handled the value ZERO. I have seen these blunders being committed many a times in the past. Let me try this. 

- No, the developer wouldn’t have anticipated that there could be delay in getting this input data. Let’s send the data at a lower rate. 

- Let’s switch off the system abruptly! Normally the developers will be over optimistic and make too many assumptions (mostly invalid). 

- I strongly suspect that the algorithm used is vulnerable for values about 100, and it starts behaving inconsistently. I have seen this behavior in many systems in the past. 

#### **SOFTWARE TESTING TECHNIQUES – loops** 

**while** ( a > 0) 

{ 

**printf** (“Is this a hypnosis spiral”); a = a – 1; 

} 

**Tests** : 

1. Loop condition fails at first entry 

2. One iteration 

3. Two iterations 

4. Max-1 iterations 



5. Max iterations 

C expleo J 

#### **SOFTWARE TESTING TECHNIQUES – ARITHMETIC OPS** 

a = b + c;      //a, b, c are integers 

z = y – x; 

m = c/d; 

phlipmartininto 

###### **Tests** : 

1. Look for overflow and underflows 

2. Specifically have the combinations - (Max, Max), (Max, Min), (Min, Max), (Min, Min) 

3. Divide by zero situations 

C expleo J 

#### **SOFTWARE TESTING – LEVELS OF TESTING** 

- Hardware-Software Integration Testing 

- Software-Software Integration Testing 

- Low-level Testing 

#### **SOFTWARE TESTING - example** 

To understand the various levels of software testing, let us consider development of a temperature sensing, processing and displaying system The flow will be – 

- Define The System 

- Define the HW and SW components 

- Define SW functionality and internal details 

- Define the HW-SW interfaces 

- Decide on the testing approach (including the levels) 

#### **SOFTWARE TESTING – Levels of Testing** 

The SYSTEM-A looks something like this. There is a temperature sensor, processor, electronics, and display mechanism. The processor will execute the embedded software. 



<!-- Start of picture text -->
Temp<br>EC Sensor<br>EC<br>Display<br>SYSTEM - A<br><!-- End of picture text -->

###### **EC – Electronic Components** 

C expleo J 

#### **SOFTWARE TESTING – Levels of Testing** 

_EC not shown for convenience_ 

System Requirements are written, identifying Hardware and Software Functionalities 

**SYSTEM - A** 

#### **… HW Design** 

_EC not shown for convenience_ 

Hardware is decided (features, characteristics) to meet the system needs 

The data coming from HW to be handled by SW is captured in a document (Interface Control Document) 



<!-- Start of picture text -->
Hardware<br>Temp<br>Sensor<br><!-- End of picture text -->



**Display** 

**SYSTEM - A** 

#### **… SW Requirements** 

_EC not shown for convenience_ 

###### **Software** 

Software Requirements Specification is written. This will capture the functionality that the software is expected to meet. Specifically, it will say – 

- How the SW will read the data from sensor 

- What processing will it do on the received data 

###### **Hardware** 



**Temp Sensor** 



**Display** 

- How it will send the data for displaying on the device 

- Also, it will talk about the sequencing, scheduling of reception and transmission of data from.to HW 

**SYSTEM - A** 

#### **… SW Architecture Design** 

Design will begin with a top-level framework of the software (Architecture), which will show the components and their interaction/Coupling (Data and Control Flows) with each other. 



<!-- Start of picture text -->
Software Hardware<br>Temp<br>Sensor<br>Just a container, with<br>nothing inside yet<br>set<br>COMM Unit<br>Temp_<br>G<br>use Display<br>Just a container, with<br>Just a container, with<br>nothing inside yet<br>nothing inside yet<br>Processing Unit Library Unit SYSTEM - A<br><!-- End of picture text -->

#### **… SW Low Level Requirements** 

Detailed Design – Internal units of each component identified, designed with all functional details. For e.g how exactly Unit 3 will need to implement ‘some calculation’ and which library unit will it call in the process. 



<!-- Start of picture text -->
Hardware<br>Software<br>Unit<br>Temp<br>7<br>Sensor<br>Unit<br>set<br>COMM Unit 8<br>Temp_<br>G<br>Unit<br>use 5  Display<br>Unit<br>1 (+)<br>Unit<br>4 (-)<br>Unit<br>Unit<br>2 3 Unit<br>6 (/)<br>Processing Unit Library Unit SYSTEM - A<br><!-- End of picture text -->

#### **… SW Implementation** 

_EC not shown for convenience_ 

###### **Software** 

Source code for each of the units (1-8) written based on the corresponding detailed design (Low Level Requirements). 

All source items compiled, linked and executable image loaded onto the processor memory for execution. 

**Hardware** 



**Temp Sensor** 



**Display** 

The software is ready for TESTING. 

One could choose, each unit, combination of units, all units or all units along with the hardware (sensor and display). 

**SYSTEM - A** 

Tests will be developed against HLR and LLR 

#### **Levels of Testing – LL, SSIT, HSIT** 

|**Test Focus**<br>**Area/Combination**|**Level**||
|---|---|---|
|Unit 2||?|
|Unit 8||?|
|Unit 2, 3||?|
|Unit 1||?|
|Unit 1, 2, 7||?|
|COMM, PROCESSING, LIBRARY||?|
|Entire SOFTWARE||?|
|SOFTWARE, Sensor i/f, Display<br>i/f||?|
|SYSTEM||?|



#### **Levels of Testing – Example (System B)** 



<!-- Start of picture text -->
Software Hardware<br>Unit<br>Temp<br>7<br>Sensor<br>Unit<br>set<br>COMM Unit 8<br>Temp_<br>G<br>use Display<br>Unit<br>1<br>Unit<br>Unit<br>3<br>2<br>FPGA<br>Processing Unit<br>SYSTEM - B<br><!-- End of picture text -->

### <u>Exercise: MY APPLICATION</u> 

**65** Presentation title  |  © Expleo  |  Internal  |  Version 1.0 

#### **My Application** 



#### **Specification** 

MY_APP provides the following services: 

- Computes the average of three integers entered 

- Computes the biggest of three integers entered 

- Displays the menu options for user to choose 

- Displays the output in each case with appropriate text message 

C expleo J 

#### **My Application** 

###### **Activities** 

- Write Software Requirements 

- Develop Software Design 

- Do The Implementation, and 

- Test it 

###### **Approach** 

- Make 3 groups of 4-5 each 

- In each group, two will develop and other two will review and test it 

### **<u>COVERAGE ANALYSIS</u>** 

**68** Presentation title  |  © Expleo  |  Internal  |  Version 1.0 

#### **Coverage** 



<!-- Start of picture text -->
IG0T 99<br>PROBLEMS<br>WHEN YOUR PHONE HAS NO SIGNAL<br>ANDYOU GO ALL LION KING ON IT<br>ANDMEDICARE<br>COVERSTHEM<br><!-- End of picture text -->

C expleo) 

#### **Coverage Analysis** 

- Requirements Coverage Analysis 

- • Structural Coverage Analysis 

#### **Coverage Analysis (Requirements Coverage Analysis)** 

- One or more tests for each requirement 

- No requirement untested 

- Normal and Boundary values exercised 

- • Tests demonstrate that software meets the expectation (requirements) 

#### **Coverage Analysis (RCA an example)** 



<!-- Start of picture text -->
Test 1<br>Requirement 1<br>Test 2<br>Requirement 2 X has not been<br>Test 3<br>exercised<br>boundary value<br>Test 4<br>Requirement 3<br>Test 5<br>Requirement 4<br>Test 6 ?<br>Requirement 5<br>? Test 7, 8<br>Requirement 6 Test 9 Test is failing<br><!-- End of picture text -->

#### **Coverage Analysis – Structural Coverage Analysis** 

Requirements coverage alone is not a thorough test of the software, for several reasons: 

- The software requirements and the design description (used as the basis for the test set) may not contain a complete and accurate specification of all the behavior represented in the executable code 

- The software requirements may not be written with sufficient granularity to assure that all the functional behaviors implemented in the source code are tested 

- Requirements-based testing _alone_ cannot confirm that the code does not include unintended functionality. 

#### **Coverage Analysis – Structural Coverage Analysis** 

Possibilities: 

- Code does less than what the specification says 

- Code does exactly what the specification says 

- Code does more than what the specification says 

**How will we know as to what situation we are dealing with?** 

**What would you notice in each case if you were the tester?** 

#### **Coverage Analysis – Structure of Code** 



<!-- Start of picture text -->
Start<br>i<= 3?<br>Stop<br>i=i+1 FALSE<br>TRUE<br>j<= 4?<br>print "n"<br>FALSE<br>TRUE<br>i=i+1<br>print i, j<br><!-- End of picture text -->

C expleo J 

#### **Structural Coverage Measures** 

- Statement Coverage 

- Decision Coverage 

- Condition Coverage 

- Condition/Decision Coverage 

- Modified Condition/Decision Coverage 

- Multiple Condition Coverage 

- Data and Control Coupling Coverage 

#### **Statement Coverage** 

- Each statement in the code is executed 

- Also knows as segment or basic block coverage 

- Insensitive to control structures 

- Doesn’t report whether loops reach their termination 

- Completely insensitive to logical operators 

#### **Statement Coverage (Example)** 

**If** ( a >4 and b<6) < _do-something_ >; 

**while** (x > 0) { 

Call-function(); < _do-something-else_ >; **break** ; } **do** { a = a + b; d = a * SCALING_FACTOR; 

} **while** ( d > 0); 



**Part of a function** 

**return** d; 

#### **Decision Coverage** 

- Reports whether Boolean expressions tested in control structures (such as the if-statement and while-statement) evaluated to both true and false 

- Also known as branch or all-edge coverage 

- Disadvantage – It ignores branches within Boolean expressions, which occur due to short-circuit operators 

#### **Decision Coverage (Example)** 

**if** (condition1 **&&** (condition2 **||** function1())) 

statement1; 

**else** 

statement2; 

If condition 1 and 2 are true, statement1 will be executed If condition is false, statement2 will be executed. Thus without a call to function1(), the DC is achieved. 

#### **Decision Coverage (Example)** 

**if** ((a > 5) && ( (b < 9) || function1())) printf(“I used to be indecisive“); **else** 

printf(“But now I am not sure”); 

#### **Condition Coverage** 

- Reports the true or false outcome of each Boolean sub-expression, separated by logical-and and logical-or if they occur. 

- Condition coverage measures the sub-expressions independently of each other. 

- This measure is similar to decision coverage but has better sensitivity to the control flow. 

- However, full condition coverage does not guarantee full decision coverage. 

#### **Condition Coverage (Example)** 

**If** ( a > 3 || b ==4) Do_something; 

(1) a = 4, b = 0    // Decision outcome → TRUE (2) a = 3, b = 4   // Decision outcome → TRUE 

Condition coverage is achieved, however decision coverage is only 50% 

#### **Condition / Decision Coverage** 

###### A hybrid measure composed by the union of condition coverage and decision coverage 

If ( x > 2 && y < 5 && z >6) do_something; 

(1) x = 3, y = 1, z = 9     -- Each condition as well as decision outcome → TRUE (2) x = 1, y = 10, z = 0  -- Each condition as well as decision outcome → FALSE 

#### **Modified Condition / Decision Coverage** 

This measure requires enough test cases to verify that every condition can affect the result of its encompassing decision 

- Each condition is tested for true and false at least once 

- Each decision is tested for true and false at least once 

- Each condition is shown to independently affect the decision outcome 

#### **Modified Condition / Decision Coverage (Example)** 

|**If** ( m > 4**and** n <7**and** p >= 8 )**then**|||||
|---|---|---|---|---|
|A := integer (C + D);|||||
|**end if;**<br>**TC #**|**A**|**B**|**C**|**output**|
|(1)m = 9, n = 3, p =10<br>1|TRUE|TRUE|TRUE|**TRUE**|
|(2)m = 1, n = 20, p = 3<br>2|TRUE|TRUE|FALSE|**FALSE**|
|(3)m = 0, n = -1, p = 25<br>3|TRUE|FALSE|TRUE|**FALSE**|
|(4)m = 15, n = 9, p = 11<br>4|FALSE|TRUE|TRUE|**FALSE**|
|(5)m = 6, n = 2, p = 0|||||



N + 1 combinations will give 100% MC/DC 

#### **Data and Control Coupling Coverage Analysis** 

###### Software Coupling 

- is a measure of interconnection among modules in a program structure 

- depends on the interface complexity between modules, the point at which entry or reference is made to a module, and what data pass across the interface 

Module A Module B 

_The more we must know about module A in order to understand module B, the more closely connected A is to B._ 

Generally, it is desirable that the coupling between software modules is “low” or “weak”. 

#### **Misc – Verification and Validation** 

Difference between VERIFICATION and VALIDATION 

Do you see the difference between these two statements? 

- Are we building the product RIGHT? 

- Have we built the RIGHT product? 

#### **Misc - Analysis** 

**Analysis** – Repeatable evidence of correctness 

- Requirements Coverage Analysis 

- Structural Coverage Anal   ysis 

- Worst-Case Stack Analysis 

- Worst-Case Execution Timing Analysis 



**expleogroup.com** 

