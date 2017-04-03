
### **Use case 1: TURN ON/OFF AR SIMULATION**

**Brief**:
As a trainer, I want to turn the AR feature shown through the glasses ON to initiate the simulation, or OFF to end the simulation.  

**Actor**:
Trainer
Trainee  

**Post-Conditions**:
**Success Guarantees**:  
  * If ON: trainee sees the mannequin’s skin as the default skin tone.   
  * If OFF: trainee sees the offline screen through the AR glasses. 

**Pre-conditions**:  
  * All desktop and network components are on (ON). 
  * The mannequin’s models appearing in the AR glasses (OFF).   

**Triggers**:
Trainer clicks on the ON/OFF switch on the desktop GUI.  


**Basic Flow**:  
  1. Trainer moves switch from OFF to ON.   
  2. Trainee looks at the mannequin through the AR glasses.  

**Alternate Flow**:
Trainer moves switch from ON to OFF. 

**Exceptions**:                
  1.1. The connection between the desktop application and the glasses is lost.         
  2.1. The glasses are not able to detect the mannequin and map the AR model textures to it. 
<br><br><br><br><br>


### **Use case 2: CHANGE MANNEQUIN’S SKIN TONE**


**Brief**:
As a trainer, I want to choose the mannequin’s skin tone in order to simulate various medical conditions.  

**Actor**:
Trainer
Trainee  

**Post-Conditions**:  
Success Guarantees: Trainee observes a recognizable change in the mannequin’s skin tone through the AR glasses.  
 
**Pre-conditions**:    
  * All system and network components are on.   
  * AR skin tone has been loaded to the system.   
  * AR skin tone is available for choosing on the 'Skin Tone Findings' Menu.  
  * The ON/OFF switch is ON.  
  * Trainee is wearing the AR glasses.  


**Triggers**:
 Trainer clicks on 'Apply' on the desktop application GUI.  

**Basic Flow**:  
  1. Trainer clicks a colour from the 'Skin Tone Findings' Menu.
  2. Trainer then clicks the location on the mannequin that they want the colour to be applied.
  3. Trainer clicks on 'Apply'.  
  4. Trainee looks at the mannequin through the AR glasses.   
 
**Exceptions**:   
  1.1. No area selection available.  
  2.2. No skin tone selected.       
  4.1. The glasses are not able to detect the mannequin and map the AR model textures to it.   
<br><br><br><br><br>



### **Use case 3: CHANGE CORE/LIMBS SKIN TONE.**  

**Brief**:
As a trainer, I want to apply skin tone changes to the mannequin as 2 different categories, core (head and trunk) and limbs (extremities).  

**Actor**:
Trainer
Trainee  

**Post-Conditions**:
Success Guarantee: Trainee observes the mannequin’s core and extremities having different skin tones through the AR glasses.  

**Pre-conditions**:    
  * All system and network components are on.   
  * The core and extremities options are separately selectable.   
  * The 'Skin Tone Findings' menu is populated with at least one colour.   
  * The ON/OFF switch is ON.   

**Triggers**:
Trainer clicks on 'Apply' on the desktop application GUI.  

**Basic Flow**:  
  1.Trainer clicks a colour from the 'Skin Tones Findings' Menu. 
  2.Trainer then clicks the desired area on the mannequin.  
  3.Trainer clicks on 'Apply' on the desktop application GUI.   
  4.Trainee looks at the mannequin through the AR glasses.  

**Exceptions**:   
  1.1. No area selection available.   
  2.2. No skin tone selected.       
  4.1. The glasses are not able to detect the mannequin and map the AR model textures to it.   
<br><br><br><br><br>




### **Use case 4: CREATE LOCALIZED FINDING**

**Brief**:
As a trainer, I want to create an AR localized finding (eg. rash, bruise, discoloration, etc.) on a specific part of the mannequin.  

**Actor**:
Trainer
Trainee  

**Post-Conditions**:
Success guarantee: Trainee observes an AR localized finding on the specified area of the mannequin.   
 
**Pre-conditions**:   
  * All system and network components are on.  
  * Click selection feature works properly.  
  * The 'Local Findings' menu is populated with at least one design. 
  * The ON/OFF switch is ON.     

**Triggers**:
Trainer clicks on 'Apply' on the desktop application GUI.  

**Basic Flow**:  
  1.Trainer selects an option from the 'Local Findings' Menu.   
  2.Trainer then clicks the desired area of the mannequin model.   
  3.Trainer clicks on 'Apply' on the desktop GUI.  
  4.Trainee looks at the mannequin through the AR glasses.  

**Exceptions**:     
3.1. The area to which the design was dragged is not valid (ie. outside of  mannequin). No design will be applied.         
4.1. The glasses are not able to detect the mannequin and map the AR textures to it.   
  <br><br><br><br><br>



### **Use case 5:  CHANGE PERSPECTIVE**

**Brief**:
As a trainee, I want to see the AR mannequin coincide with the real mannequin at any angle when moving my position (and/or head’s position) with respect to it.   

**Actor**:
Trainee  

**Post-Conditions**:
Success guarantee: AR mannequin is mapped to the real mannequin in real time and allowing the trainee a change of perspective.  

**Pre-conditions**:   
  * All system and network components are on.    
  * Trainee is wearing the glasses.   
  * Trainer has turned on the AR simulation.   

**Triggers**:
Trainee changes their position (or head position) with respect to the mannequin.  

**Basic Flow**:  
  1.Trainee looks at the mannequin through the glasses for detection.   

**Exceptions**:   
  1.1. The glasses are not able to detect the baby mannequin and map the AR model textures to it.          
  1.2. The glasses do not allow for the mannequin detection.   
<br><br><br><br><br>



### **Use case 6:   HANDLE MANNEQUIN**

**Brief**: 
As a trainee, I want to see the AR hologram textures on the mannequin to move in sync with the real mannequin’s movements.  

**Actor**:
Trainee  

**Post-Conditions**: Success guarantee: AR model texture is mapped to the real mannequin in real time and allowing the trainee to manipulate it fluently.  

**Pre-conditions**:     
  * All system and network components are on.   
  * Trainee is wearing the AR glasses.   
  * Trainer has turned on the AR simulation.   

**Triggers**:
Trainee changes the mannequin’s position.  

**Basic Flow**:  
  1.Trainee looks at the mannequin through the glasses for detection.   

**Exceptions**:  
  1.1. The glasses are not able to detect the baby mannequin and map the AR model textures to it.   

**Inclusions**:
Handle a specific component of the mannequin while the rest stays in place.  
<br><br><br><br><br>
 