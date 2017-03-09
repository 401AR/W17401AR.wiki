
### **Use case 1: TURN ON/OFF AR SIMULATION**

**Brief**:
As a trainer, I want to turn the AR feature shown through the glasses ON or OFF to initiate the simulation.  

**Actor**:
Trainer
Trainee  

**Post-Conditions**:
**Success Guarantees**:  
  * If OFF: trainee sees the mannequin’s skin as the default skin tone.   
  * If ON: trainee sees the trainer-selected AR view.   

**Pre-conditions**:  
  * All system components are on.   
  * The mannequin’s skin tone has a pre-set default value (OFF).  
  * The trainer has selected a AR view. (ON)  

**Triggers**:
Trainer clicks on the ON/OFF switch on the desktop GUI.  


**Basic Flow**:  
  1. Trainer moves switch from OFF to ON.   
  2. Trainee looks at the mannequin through the glasses for QR code detection.  

**Alternate Flow**:
Trainer moves switch from ON to OFF. 

**Exceptions**: 
  1.1. The connection between the desktop system and the glasses is lost
  2.1. The glasses are not able to detect the QR codes and map the AR textures to it. 
<br><br><br><br><br>


###**Use case 2: CHANGE MANNEQUIN’S SKIN TONE**


**Brief**:
As a trainer, I want to choose the mannequin’s skin tone in order to simulate various medical conditions.  

**Actor**:
Trainer
Trainee  

**Post-Conditions**:  
Success Guarantees: Trainee observes a recognizable change in the mannequin’s skin tone through the glasses.  
 
**Pre-conditions**:    
  * All system components are on.   
  * AR view has been loaded to the system.   
  * AR view is available for choosing on the menu.  
  * The ON/OFF switch is ON.  
  * Trainee is wearing the glasses.  


**Triggers**:
 Trainer clicks on 'Apply' on the desktop GUI.  

**Basic Flow**:  
  1. Trainer selects a colour from the 'Skin Colour Findings' Menu
  2. Trainer drags the colour to the desired area on the mannequin  
  3. Trainer clicks on 'Apply'.  
  4. Trainee looks at the mannequin through the glasses.   
 
**Exceptions**:   
  1.1. No area selection: Show error message informing that area selection is required.   
  2.2. No skin tone selected: Show error message informing that skin tone  selection is required.   
  4.1. The glasses are not able to detect the QR codes and map the AR textures to it.   
<br><br><br><br><br>



###**Use case 3: CHANGE CORE/LIMBS SKIN TONE.**  

**Brief**:
As a trainer, I want to apply skin tone changes to the mannequin as 2 different categories, core (head and trunk) and limbs (extremities).  

**Actor**:
Trainer
Trainee  

**Post-Conditions**:
Success Guarantee: Trainee observes the mannequin’s core and extremities having different skin tones.  

**Pre-conditions**:    
  * All system components are on.   
  * The core and limbs options are separately selectable.   
  * The 'Skin Colour Findings' are populated with at least one colour.   
  * The ON/OFF switch is ON.   

**Triggers**:
Trainer clicks on 'Apply' on the desktop GUI.  

**Basic Flow**:  
  1.Trainer selects a colour from the 'Skin Colour Findings' Menu. 
  2.Trainer drags the option to the desired area on the mannequin.  
  3.Trainer clicks on 'Apply' on the desktop GUI.   
  4.Trainee looks at the mannequin through the glasses.  

**Exceptions**:   
  1.1. No area selection: Show message informing that no area selection has been made, default settings applied.   
  2.2. No skin tone selected: Show message informing that no skin tone selection has been made, default settings applied.   
  4.1. The glasses are not able to detect the QR codes and map the AR textures to it.   
<br><br><br><br><br>




###**Use case 4: CREATE LOCALIZED FINDING**

**Brief**:
As a trainer, I want to create localized finding (eg. rash, bruise, discoloration, etc.) on specific parts of the mannequin.  

**Actor**:
Trainer
Trainee  

**Post-Conditions**:
Success guarantee: Trainee observes an finding on the specified area of the mannequin.   
 
**Pre-conditions**:   
  * All system components are on.  
  * Click and drag feature works properly.  
  * The 'Local Findings Menu' is populated with at least one design. 
  * The ON/OFF switch is ON.     

**Triggers**:
Trainer clicks on 'Apply' on the desktop GUI.  

**Basic Flow**:  
  1.Trainer selects an option from the 'Local Findings' menu.   
  2.Trainer drags the selected design to the desired area of the mannequin model.   
  3.Trainer clicks on 'Apply' on the desktop GUI.  
  4.Trainee looks at the mannequin through the glasses.  

**Exceptions**:     
3.1. The area to which the design was dragged is not valid (ie. outside of  mannequin). No design will be applied.   
4.1. The glasses are not able to detect the QR codes and map the AR textures to it.   
  <br><br><br><br><br>



###**Use case 5:  CHANGE PERSPECTIVE**

**Brief**:
As a trainee, I want to see the AR mannequin coincide with the real mannequin at any angle when moving my position (and/or head’s position) with respect to it.   

**Actor**:
Trainee  

**Post-Conditions**:
Success guarantee: AR mannequin is mapped to the real mannequin in real time and allowing the trainee a change of perspective.  

**Pre-conditions**:   
  * All system components are on.    
  * Trainee is wearing the glasses.   
  * Trainer has turned on the AR feature.   

**Triggers**:
Trainee changes their position (or head position) with respect to the mannequin.  

**Basic Flow**:  
  1.Trainee looks at the mannequin through the glasses for QR code detection.   

**Exceptions**:   
  1.1. The glasses are not able to detect the QR codes and map the AR textures to it.   
  1.2. The glasses do not allow for dynamic QR code detection.   
<br><br><br><br><br>



###**Use case 6:   HANDLE MANNEQUIN**

**Brief**: 
As a trainee, I want to see the AR mannequin’s movements coincide with the real mannequin’s movements.  

**Actor**:
Trainee  

**Post-Conditions**: Success guarantee: AR mannequin is mapped to the real mannequin in real time and allowing the trainee to manipulate it fluently.  

**Pre-conditions**:     
  * All system components are on.   
  * Trainee is wearing the glasses.   
  * Trainer has turned on the AR feature.   

**Triggers**:
Trainee changes the mannequin’s position.  

**Basic Flow**:  
  1.Trainee looks at the mannequin through the glasses for QR code detection.   

**Exceptions**:  
  1.1. The glasses are not able to detect the QR codes and map the AR textures to it.   

**Inclusions**:
Handle a specific component of the mannequin while the rest stays in place.  
<br><br><br><br><br>


###**Use case 7:   ADD A DESIGN**

**Brief**:As a trainer, I want to add a design (skin tone or local finding) to the menus.   

**Actor**: Trainer  

**Post-Conditions**: Success guarantee: Design added is selectable in the Menus. 
  
**Pre-conditions**:     
All system components are on.   
Design is a .jpeg file.  

**Triggers**: Trainer clicks on the ‘Add’ button next to the ‘X Menu’ label.  

**Basic Flow**:    
  1.Trainer clicks the ‘+’ button on the design Menu corner.  
  2.System prompts trainer to choose a file from PC.  
  3.Trainer selects desired file from PC and clicks ‘Open’.  
  4.System loads the design file and informs status (success/failure).  

**Exceptions**:   
  3.1.  There are no .jpeg files in PC.  
  4.2.  JPEG file could not be loaded. System informs failure status.   

**Extensions**:  
  * Add design to Skin Colour Findings Menu.  
  * Add design to Local Findings Menu. 