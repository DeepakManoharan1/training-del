# **Low level requirement** 

REVISION 1.0 



## **Contents** 

- Objective of the session 

- Expectations? 

- What is low level requirement (LLR)? 

- Use cases of converting Low level requirement (LLR) to test cases (TC) 

- • Use cases of converting Low level requirement (LLR) to source code • Q&A 

**2** LLR |  © Expleo  |  Internal  |  Version 1.0 

### **Low level requirement** 



<!-- Start of picture text -->
SYSTEM LIFECYCLEPROCESSES<br>System Requrements<br>Functional HazardAscessment System Veninicatlon Activitles<br>System sarey AssessmentProce6s Prelminay Systen SafetyAscecsment System Integration<br>Information Flow Between System System Requirements Allocated Description of the Software<br>and Hardware Life Cycle Processes to Sofware Architecture<br>Systen sarety objectives Evidence of any System<br>sonware Level(s) Venincalion Activitles<br>System Description and Penformed<br>Hardware Denn tion Any Limitation or Use<br>HARDWARE LIFE CYCLE Deslgn constralnts connguration Identincation Data<br>PROCESSES Defin tion of System Verification Data to Faclltate Integration<br>Activitles to be Performed by Software Verincallon Acivitles<br>sofware Processes to be Perfomed by System<br>Deinition and Evidence of any Processes<br>Software Verinication Activitles<br>Hardware/Software IntegrationRequrements ProcessesPerfomed by System<br>Coordinatlon and FeedbackIdentned hardware/sofware Evdence of Acceptablity orData<br>Incompatblites<br>Software Planning Process<br>Sofware Development<br>Processes<br>Derived High-Level Requlrements Software Requrements992001d<br>Derived Low-Level Requirements Sotware DesignProcess Software Verneation Process<br>software codng<br>Problem or Change Documentation Process<br>Integration Process<br>Software<br>Managementconng urationProce55 Assurance ProcessSoftware Quallty Certincation LialsonProcess<br>SOFTWARELIFECYCLEPROCESSES<br><!-- End of picture text -->

The system requirements allocated to software have been developed into high-level requirements that satisfy those system requirements. 

The high-level requirements have been developed into software architecture and low-level requirements that satisfy the high-level requirements. If one or more levels of software requirements are developed between high-level requirements and low-level requirements, the successive levels of requirements are developed such that each successively lower level satisfies its higher level requirements. If code is generated directly from high-level requirements, this does not apply. 

The software architecture and low-level requirements have been developed into Source Code that satisfies the low-level requirements and software architecture. 

FIGUREO-1:INFORMATIONFLOWBETWEEN SYSTEMAND SOFTWARELIFECYCLE PROCESSES 

C expleo J 

**3** Low level requirement  |  © Expleo  |  Internal  |  Version 1.0 

## **Low level requirement** 

- Low-level requirements are software requirements from which Source Code can be directly implemented without further information. 

**4** Low level requirement  |  © Expleo  |  Internal  |  Version 1.0 

## **Low level requirement** 

- Low-level requirements are software requirements from which Source Code can be directly implemented without further information. 

- It answers to “How the software being developed?” 

**5** Low level requirement  |  © Expleo  |  Internal  |  Version 1.0 

## **Low level requirement** 

##### Software Design Process Activities 

- Low-level requirements are software requirements from which Source Code can be directly implemented without further information. 

- It answers to “How the software being developed?” 

The software design process inputs are the Software Requirements Data, the Software Development Plan, and the Software Design Standards. When the planned design process to develop software architecture and low-level requirements. This may involve one or more lower levels of requirements. 

The primary output of the process is the Design Description (see 11.10) which includes the software architecture and the low-level requirements. 

The software design process is complete when its objectives and the objectives of the integral processes associated with it are satisfied. Activities for this process include: 

- a. Low-level, requirements and software architecture developed during the software design process should conform to the Software Design Standards and be traceable, verifiable, and consistent. 

- b. Derived low-level requirements and the reason for their existence should be defined and analyzed to ensure that the higher level requirements are not compromised. 

- C. Software design process activities could introduce possible modes of failure into the software or, conversely, preclude others. The use of partitioning or other architectural means in the software design may alter the software level assignment for some components of the software. In such cases, additional data should be defined as derived requirements and provided to the system processes, including the system safety assessment process. 

- d. Interfaces between software components, in the form of data flow and control flow, should be defined to be consistent between the components. 

- e. Control flow and data flow should be monitored when safety-related requirements dictate, for example, watchdog timers, reasonableness-checks, and cross-channel comparisons. 

   - Responses to failure conditions should be consistent with the safety-related requirements. 

9. Inadequate or incorrect inputs detected during the software design process should be, provided to the system life cycle processes, the software requirements process, or the software planning process as feedback for clarification or correction. 

- NOTE: The current state of software engineering does not permit a quantitative corelation between complexity and the attainment of system safety objectives. While no objective guidance can be provided, the software complexity of software increases, it becomes more difficult to verify the design and to show that the safety-related requirements are satisfied. 

C expleo J 

**6** Low level requirement  |  © Expleo  |  Internal  |  Version 1.0 

## **Use cases of LLR to TC** 

#LLR-1 Function shall set rectangle to rect of titleButton and flag not Initialized as FALSE(initialized to TRUE) 

- when below conditions are TRUE: 

- - titleButton is not NULL 

- - cage and titleInCage is non zero <u>or cage is 0</u> 

Test cases: 

Verify the following when all the following conditions are TRUE, a. ( titleButton is not equal to NULL ) b. cage and titleInCage is not zero OR with cage is zero, titleButton->rect is set to returnRect notInitialized is set to false. 

Write MCDC for below combinations to verify the complete requirement, A && ((B && C) || !B) 

A= ( titleButton != NULL ) B= ( cage && titleInCage ) C= !cage 

**7** Low level requirement  |  © Expleo  |  Internal  |  Version 1.0 

## **Use cases of LLR to TC** 

Perform the following and return true, when (((left of r is less than right of rect) <u>AND</u> (right of r <u>greater</u> than 

- left of rect)) AND (absolute value of difference of (top of r and bottom of 

- rect) less than 0.001)) 

- - Set 'distance' with 0.5 multiplied by (top of rect added by bottom of rect) 

- subtracted by top of r 

Test cases: 

Verify the following and return true, when (((left of r is less than right of rect) AND (right of r greater than left of rect)) AND (absolute value of difference of (top of r and bottom of rect) less than 0.001)) 

Set 'distance' with 0.5 multiplied by (top of rect added by bottom of rect) subtracted by top of r 

**8** Low level requirement  |  © Expleo  |  Internal  |  Version 1.0 

## **Use cases of LLR to Source code** 

#LLR-1 Function shall set rectangle to rect of titleButton and flag not Initialized as FALSE(initialized to TRUE) 

- when below conditions are TRUE: 

- - titleButton is not NULL 

- - cage and titleInCage is non zero <u>or cage is 0</u> 

Source code: 

if ( ( titleButton != NULL ) && ( ( cage && titleInCage ) || !cage ) ) { 

returnRect = titleButton->rect; notInitialized = false; 

} 

**9** Low level requirement  |  © Expleo  |  Internal  |  Version 1.0 

## **Use cases of LLR to Source code** 

Perform the following and return true, when (((left of r is less than right of rect) AND (right of r greater than 

- left of rect)) AND (absolute value of difference of (top of r and bottom of 

- rect) less than 0.001)) 

- - Set 'distance' with 0.5 multiplied by (top of rect added by bottom <u>of</u> rect) r 

- subtracted by top of 

Source code: 

if(((r.left < rect.right) && (r.right > rect.left)) && (fabs(r.top - rect.bottom) < 0.001)) { hvDistance = 0.5 * (rect.top + rect.bottom) - r.top; *distanceTo = fabs(hvDistance); 

} 

**10** Low level requirement  |  © Expleo  |  Internal  |  Version 1.0 

## **Any Questions?** 

**11** Low level requirement  |  © Expleo  |  Internal  |  Version 1.0 



#### **Chitheeswaran Natarajan** 

Technical Lead - Technology • Bengaluru • India Chitheeswaran.natarajan@expleogroup.com 

**expleogroup.com** 

