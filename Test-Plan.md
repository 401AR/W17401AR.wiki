**1 Introduction**

The CMPUT 401 medical AR project is an AR application that will be used to train medical students and improve realism by allowing for the superimposition of pigmentation on the training manniquin. It will allow for the detection of rashes or other localized skin findings as well as changes in skin tone by a user wearing AR glasses such as the Microsoft Hololens. 

**2 Objectives**

  * Defining tasks and responsibilities to be tested
  * Outlying limitations to tests

**3 General**

Tests will be conducted to test all functionality of the AR application in accordance with the requirements criteria as well as the use cases defined in the design phase of the application.

**4 Testing Strategy**

**4.1 Unit Testing**

**Definition:** Unit tests will be conducted on the developed AR application to ensure it functions. The goal is to ensure that the AR application runs and satisfies the use cases as defined in the design document.

**Participants:** the 401 AR team

**Methodology:** The testing will be done manually with the use of both the AR glasses as well as with the Desktop Application running in accordance with the Test Cases outlined. 

**4.2 User Acceptance Testing**

**Definition:** The purpose of an acceptance test is to ensure that the developed application is ready for operational use. 

**Participants:** Representatives of Alberta Health Services (Andrew Reid)

**Methodology:** The testing will be done manually with the use of both the AR glasses as well as the Desktop Application in conducting the User Acceptance Test

**5 Hardware Requirements**

  * AR Glasses
  * A PC capable of running the AR simulation application
  * The baby mannequin 

**6 Test Schedule**
  * 24th March 2017
      * Complete all Unit Tests – Patricia
      * Manual Testing – Avery
      * Client Testing - Avery 

  * 7th April 2017
      * Manual Testing – Patricia
      * Client Testing – Avery

  * 10th April 2017
      * Manual Testing – All
      * Client Testing – All

**7 Features to be Tested**
   * Turning on AR Simulation and initialize
   * Attempt initialization with the AR glasses turned off
   * Test skin tone change on core region of the mannequin.
   * Test skin tone change on extremities of the mannequin
   * skin tone change to unspecified region of the mannequin
   * skin tone change without specifying colour
   * applying localized skin finding on the mannequin
   * apply localized skin finding to invalid area of baby mannequin
   * Move the mannequin around and observe skin tone/localized skin findings
   * The trainee moves around and observe AR hologram textures
   * Adding a skin tone to the collection of available AR hologram textures
   * Adding a new AR skin tone with a wrong file extension
   * Adding a new AR localized finding to the collection of available AR hologram textures
   * Adding a new AR localized finding with a wrong file extension
   * Deleting a stored AR skin tone from the AR simulation database.
   * Deleting a stored localized finding from the AR simulation database.

**8 Features not to be Tested**
   * Ensure AR glasses camera is exactly aligned

**9 Resources/Roles & Responsibilities**
   * Manual testing – Patricia
   * Client Testing – Avery

**10 Major Deliverables**
   * Test Plan
   * Test Cases
   * Test Summary Report

**11 Dependencies**
   * AR glasses availability
   * Tests must be complete before 7th April 2017

