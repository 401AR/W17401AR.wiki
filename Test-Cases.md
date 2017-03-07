<h3>TC01: Turning on AR Simulation and initialize</h3>

**Description: A trainer turns on the AR glasses and runs the simulation application on the trainer's computer. The simulation starts up and initializes.**

**Actor**: Trainer

**Precondition**: the AR simulation is not running and is uninitialized

**Assumption**: the necessary software is installed on the trainer's computer

**Test Steps**:
   1. Turn on the AR glasses
   2. Using the Trainer's desktop, start the application from the Desktop/StartMenu
   3. On the welcome screen, click the green 'Enter' arrow
   4. In the main screen, click on the top right 'On' button to turn the system on

**Expected Result**: a pop-up dialog states that connection to the glasses has been established and the application is ready to use. The top right button changes text from 'On' to 'Off'.
<br><br><br>






<h3>TC02: Attempt initialization with the glasses turned off</h3>

**Description: A trainer turns on the simulation application on the trainer's computer and initializes with the AR glass turned off**

**Actor**: Trainer

**Precondition**: the AR simulation is not running and is unitialized

**Assumption**: the necessary software is installed on the trainer's computer

**Test Steps**:
   1. Using the trainer's desktop, start the application from the Desktop/StartMenu
   2. On the welcome screen, click the green 'Enter' arrow
   3. In the main screen, click on the top right 'On' button to turn the system on

**Expected result**: a pop-up dialog states that the connection to the glasses cannot be established and the trainer remains at the top right button shows the unchanged 'On' text.
<br><br><br>








<h3>TC03: Test skin tone change on core region of the mannequin.</h3>

**Description: A trainer, from the trainer's computer, selected a skin tone colour to apply to the baby's core region(it's head and torso). The skin tone is reflected in the display on the AR glasses.**

**Actor**: trainer

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. 

**Assumption**: the skin tone selected is stored on the AR glasses unit and exists.

**Test Steps**:
   1. In the main screen, select the desired skin tone from a list of available skin tones from the menu.
   2. select the core(anywhere on the head/torso) by clicking on them on the baby's image.
   3. click on the apply button

**Expected Result**: the main screen 'Active Animations' list shows the selected skin tone and region it is applied to. The baby image on the main screen shows the extremities with the new colour applied. Using the AR glasses, a trainee is able to see the applied animation on the baby's core region.
<br><br><br>






<h3>TC04: Test skin tone change on extremities of the mannequin</h3>

**Description**: A trainer, from the trainer's computer, selected a skin tone colour to apply to the baby's core region(it's head and torso). The skin tone is reflected in the display on the AR glasses.

**Actor**: trainer

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. 

**Assumption**: the skin tone selected is stored on the AR glasses unit and exists.

**Test Steps**:
   1. In the main screen, select the desired skin tone from a list of available skin tones from the menu.
   2. Select the extremities(anywhere on the limbs) by clicking on them on the baby's image
   3. click on the apply button

**Expected Result**: the main screen 'Active Animations' list shows the selected skin tone and region it is applied to. The baby image on the main screen shows the extremities with the new colour applied. Using the AR glasses, a trainee is able to see the applied animation on the baby's extremities.
<br><br><br>
.



<h3>TC05: skin tone change to unspecified region of the mannequin</h3>

**Description**: A trainer, from the trainer's computer, selects a skin tone colour to apply to the mannequin but does not specify the region.

**Actor**: trainer

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. 

**Assumption**: the skin tone selected is stored on the AR glasses unit and exists.

**Test Steps**:
   1. In the main screen, select the desired skin tone from a list of available skin tones from the menu.
   2. click on the apply button

**Expected Result**: a pop-up error dialog box tells the trainer that no region was selected and asks the trainer to specify region
<br><br><br>






<h3>TC06: skin tone change without specifying colour</h3>

**Description**: A trainer, from the trainer's computer, selects a region on the baby to apply a skin tone to but does not specify the skin tone.

**Actor**: trainer

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. 

**Assumption**: the skin tone selected is stored on the AR glasses unit and exists.

**Test Steps**:
   1. In the main screen, select the desired region by clicking on it on the baby's image
   2. click on the apply button

**Expected Result**: a pop-up error dialog box tells the trainer that no skin tone or localized finding was selected.



<br><br><br>




<h3>TC07: Test applying localized skin finding on the mannequin</h3>

**Description**: A trainer selects a skin finding, such as a rash, and applies it to a region of the mannequin. This localized finding is then reflected in the display on the AR glasses

**Actor**: trainer

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. 

**Assumption**: the localized fidning selected is stored on the AR glasses unit and exists.

**Test Steps**:
   1. In the main screen, select the desired localized finding from the 'Localized Findings' list.
   2. Drag the selection and drop it on the desired area of the baby
   3. click on the apply button

**Expected Result**: the main screen 'Active Animations' list shows the selected localized finding and the region the localized finding was applied to(if for example, the localized finding was placed on the inner thigh, it would show on the 'Active Animations' list that the localized finding was applied to the 'Extremities' region). The image of the baby on the main screen shows the localized finding at the area it was applied to. Using the AR glasses, a trainee is able to see the applied animation on the baby mannequin.
<br><br><br>






<h3>TC08: apply localized skin finding to invalid area of baby mannequin</h3>

**Description**: A trainer selects a skin finding, such as a rash, and applies it to an area of the mannequin that is invalid. 

**Actor**: trainer

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. 

**Assumption**: the localized fidning selected is stored on the AR glasses unit and exists.

**Test Steps**:
   1. In the main screen, select the desired localized finding from the 'Localized Findings' list.
   2. Drag the selection and drop it on an invalid area of the mannequin(eg. outside it)
   3. click on the apply button

**Expected Result**: a pop-up error dialog box tells the trainer that a valid area must be selected.

<br><br><br>


<h3>TC09: Move the mannequin around and observe skin tone/localized skin fidnings</h3>

**Description**: a trainee moves the baby mannequin around and observes the active skin tone/skin findings animations.

**Actor**: trainee

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. The AR simulation is also running active animations on the baby mannequin.

**Assumption**: The trainee knows what animations the trainee is expecting. 

**Test steps**:
   1. the trainee moves the baby mannequin around 
   
**Expected Results**: the trainee observes the animations stays in place on the baby mannequin and moves with the baby mannequin.




<br><br><br>


<h3>TC10: The trainee moves around and observe skin tone/localized skin fidnings</h3>

**Description**: a trainee moves around and observes the active skin tone/skin findings animations on the baby mannequin.

**Actor**: trainee

**Precondition**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. The AR simulation is also running active animations on the baby mannequin.

**Assumption**: The trainee knows what animations the trainee is expecting. 

**Test steps**:
   1. the trainee moves around the baby mannequin, changing viewing perspectives and viewing the baby mennequin from different angles.
   
**Expected Results**: the trainee observes the animations stays in place on the baby mannequin 
<br><br><br>





<h3>TC11: Adding a skin tone to the collection of available animations</h3>

**Description**: a trainer adds a new animation to the AR simualtions database so that the new animation can be run on the baby mannequin

**Actor**: Trainer

**Preconditions**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. The file format is jpeg.

**Test steps**:
   1. click on the '+' located at the bottom of the list of "Available Skin Tones"
   2. on the pop up windows explorer, navigate to the directory containing the desired animation file
   3. select it and click 'open'

**Expected Results**: a pop up notifies the trainer that the import was successful and the new animation can now be selected from the 'Available Skin Colour Findings' list.
<br><br><br>





<h3>TC12: Adding a new skin tone with a wrong file extension</h3>

**Description**: a trainer adds a wrongly formatted animation to the AR simualtions database 

**Actor**: Trainer

**Preconditions**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. The file format is not jpeg.

**Test steps**:
   1. click on the '+' located at the bottom of the list of "Available Skin Tone"
   2. on the pop up windows explorer, navigate to the directory containing the desired animation file
   3. select it and click 'open'

**Expected Results**: a pop-up error notifies the trainer that the import was not successful because it is not in an accepted format.
<br><br><br>






<h3>TC13: Adding a new localized skin finding to the collection of available animations</h3>

**Description**: a trainer adds a new animation to the AR simualtions database so that the new animation can be run on the baby mannequin

**Actor**: Trainer

**Preconditions**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. The file format is jpeg.

**Test steps**:
   1. click on the '+' located at the bottom of the list of "Available Localized Skin Findings"
   2. on the pop up windows explorer, navigate to the directory containing the desired animation file
   3. select it and click 'open'

**Expected Results**: a pop up notifies the trainer that the import was successful and the new animation can now be selected from the 'Available Localized Skin Findings' list.
<br><br><br>





<h3>TC14: Adding a new localized skin finding with a wrong file extension</h3>

**Description**: a trainer adds a wrongly formatted animation to the AR simualtions database 

**Actor**: Trainer

**Preconditions**: the AR simulation is running and the connection between the trainer's computer and the AR glasses is established. The file format is not jpeg.

**Test steps**:
   1. click on the '+' located at the bottom of the list of "Available Localized Skin Findings"
   2. on the pop up windows explorer, navigate to the directory containing the desired animation file
   3. select it and click 'open'

**Expected Results**: a pop-up error notifies the trainer that the import was not successful because it is not in an accepted format.





<h3>TC15: Deleting a stored skin tone from the AR simulation database.</h3>

**Description**: a trainer deletes an available skin tone from the AR simulation system

**Actor**: Trainer

**Preconditions**: The AR simulation is running and the connection between the trainer's computer and the AR glasses is established. The desired skin tone to be deleted exists on the AR simulation system.

**Test Steps**:
   1. Click on the desired animation to delete from the 'Available Skin Tones' list
   2. Click on the red '-' button that appears next to the selected skin tone
   3. click 'yes' on the confirmation pop-up dialog box

**Expected Results**: a pop-up dialog box confirms success of the deletion and the skin tone no longer appears on the list of 'Available Skin Tones'

<br><br><br>




<h3>TC16: Deleting a stored localized finding from the AR simulation database.</h3>

**Description**: a trainer deletes an available skin tone from the AR simulation system

**Actor**: Trainer

**Preconditions**: The AR simulation is running and the connection between the trainer's computer and the AR glasses is established. The desired skin tone to be deleted exists on the AR simulation system.

**Test Steps**:
   1. Click on the desired animation to delete from the 'Available Localized Findings' list
   2. Click on the red '-' button that appears next to the selected skin tone
   3. click 'yes' on the confirmation pop-up dialog box

**Expected Results**: a pop-up dialog box confirms success of the deletion and the skin tone no longer appears on the list of 'Available Localized Findings'


