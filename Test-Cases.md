<h3>TC01: Turning on AR Simulation and initialize</h3>

**Description: A trainer turns on the AR glasses and runs the AR simulation on the Desktop Application. The simulation starts up and initializes.**

**Actor**: Trainer

**Precondition**: the AR simulation is not running and is uninitialized

**Assumption**: the necessary software is installed on the trainer's computer

**Test Steps**:
   1. Turn on the AR glasses
   2. Using the Trainer's desktop, start the application from the Desktop/StartMenu
   3. On the welcome screen, click the green 'Enter' arrow
   4. In the main screen, click on the top right 'On' button to turn the system on

**Expected Result**: a pop-up dialog states that connection to the AR glasses has been established and the application is ready to use. The top right button changes text from 'On' to 'Off'.
<br><br><br>






<h3>TC02: Attempt initialization with the AR glasses turned off</h3>

**Description: A trainer turns on the simulation application on the trainer's computer and initializes with the AR glass turned off**

**Actor**: Trainer

**Precondition**: the AR simulation is not running and is unitialized

**Assumption**: the necessary software is installed on the trainer's computer

**Test Steps**:
   1. Using the trainer's desktop, start the desktop application from the Desktop/StartMenu
   2. On the welcome screen, click the green 'Enter' arrow
   3. In the main screen, click on the top right 'On' button to turn the system on

**Expected result**: a pop-up dialog states that the connection to the glasses cannot be established and the trainer remains at the top right button shows the unchanged 'On' text.
<br><br><br>








<h3>TC03: Test skin tone change on core region of the mannequin.</h3>

**Description: A trainer, from the trainer's computer, selects an AR skin tone to apply to the baby's core region(it's head and torso). The skin tone is reflected in the display on the AR glasses.**

**Actor**: trainer

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. 

**Assumption**: the skin tone selected is stored on the AR glasses and exists.

**Test Steps**:
   1. In the main screen, select the desired skin tone from the 'Available Skin Colour FIndings' menu.
   2. select the core(anywhere on the head/torso) by clicking on them on the baby's image.
   3. click on the apply button

**Expected Result**: the main screen 'Active Animations' list shows the selected skin tone and region it is applied to. The baby image on the main screen shows the extremities with the new colour applied. Using the AR glasses, a trainee is able to see the applied animation on the baby's core region.
<br><br><br>





<h3>TC05: skin tone change to unspecified region of the mannequin</h3>

**Description**: A trainer, from the trainer's computer, selects an AR skin tone to apply to the mannequin but does not specify the region.

**Actor**: trainer

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. 

**Assumption**: the skin tone selected is stored on the AR glasses and exists.

**Test Steps**:
   1. In the main screen, select the desired skin tone from the 'Available Skin Colour Findings menu'.
   2. click on the apply button

**Expected Result**: The simulation does not change the skin tone. No observable effects are seen on the baby mannequin
<br><br><br>






<h3>TC06: skin tone change without specifying colour</h3>

**Description**: A trainer, from the trainer's computer, selects a region on the baby to apply an AR skin tone to but does not specify the skin tone selection.

**Actor**: trainer

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. 

**Assumption**: the skin tone selected is stored on the AR glasses unit and exists.

**Test Steps**:
   1. In the main screen, select the desired region by clicking on it on the baby's image
   2. click on the apply button

**Expected Result**:The simulation does not change the skin tone. No observable effects are seen on the baby mannequin



<br><br><br>







<h3>TC09: Move the mannequin around and observe skin tone/localized skin fidnings</h3>

**Description**: a trainee moves the baby mannequin around and observes the active skin tone/skin findings animations.

**Actor**: trainee

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. The AR simulation is also running active AR hologram textures on the baby mannequin.

**Assumption**: The trainee knows what animations the trainee is expecting. 

**Test steps**:
   1. the trainee moves the baby mannequin around 
   
**Expected Results**: the trainee observes the textures staying in place on the baby mannequin and moves with the baby mannequin.




<br><br><br>


<h3>TC10: The trainee moves around and observe AR hologram textures</h3>

**Description**: a trainee moves around and observes the active skin tone/skin findings animations on the baby mannequin.

**Actor**: trainee

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. The AR simulation is also running active AR hologram textures on the baby mannequin.

**Assumption**: The trainee knows what animations the trainee is expecting. 

**Test steps**:
   1. the trainee moves around the baby mannequin, changing viewing perspectives and viewing the baby mennequin from different angles.
   
**Expected Results**: the trainee observes the textures staying in place on the baby mannequin 
<br><br><br>


