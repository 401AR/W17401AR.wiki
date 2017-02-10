# Project Overview

Our client currently uses a baby mannequin to train medical students.  While useful, it cannot simulate dynamic symptoms, such as a spreading rash, without damaging the mannequin.  Subsequently, we are developing an augmented reality project that overlays textures on a virtual baby, mapping these textures to QR codes affixed to the mannequin.  These projections can be changed by a moderator working on a personal computer.  Projected textures will be visible to the user wearing the AR glasses and the moderator (in the form of a preview).  Our user base consists of medical students, simulation training personnel, TAs, and professors, and is used to train students ability to accurately diagnose infants in emergency simulations. AR has the potential to improve training of medical students, improve student knowledge retention, and could be scaled up to train for any number of medical simulations.

## Project Glossary

* **Assessment Finding** - a texture that indicates some type of visual symptom. 
* **Controller**  - The Trainer, Specialist, Processor, TA, or other staff member in charge of assessing students by manipulating simulations.
* **Hologram Texture** - any AR textures that are overlaid on top of the virtual (3D) baby model.
* **Mannequin** - The current system; a physical model of a baby, featuring electronic components.
* **User** - The Trainee or Student experiencing an AR simulation for the sake of having their abilities assessed.
* **Trainee** - see User
* **Trainer** - The personnel conducting the medical simulation.

## Storyboarding

![storyboard](https://github.com/401AR/IMAGES/blob/master/storyboard3.jpg)

## Use Cases

**Use case 1: TURN ON/OFF AR SIMULATION**

Brief:
As a trainer, I want to turn the AR feature shown through the glasses ON or OFF to initiate the simulation.  

Actor:
Trainer
Trainee  

Post-Conditions:
Success Guarantees:  
If OFF: trainee sees the mannequin’s skin as the default skin tone.   
If ON: trainee sees the trainer-selected AR view.   

Pre-conditions:  
All system components are on.   
The mannequin’s skin tone has a pre-set default value (OFF).  
The trainer has selected a AR view. (ON)  

Triggers:
Trainer clicks on the ON/OFF switch on the desktop GUI.  


Basic Flow:  
1. Trainer moves switch from OFF to ON.   
2. Trainee looks at the mannequin through the glasses for QR code detection.  

Alternate Flow:
Trainer moves switch from ON to OFF. 

Exceptions: 
1.1. The connection between the desktop system and the glasses is lost
2.1. The glasses are not able to detect the QR codes and map the AR textures to it. 



**Use case 2: CHANGE MANNEQUIN’S SKIN TONE**


Brief:
As a trainer, I want to choose the mannequin’s skin tone in order to simulate various medical conditions.  

Actor:
Trainer
Trainee  

Post-Conditions:  
Success Guarantees: Trainee observes a recognizable change in the mannequin’s skin tone through the glasses.  
 
Pre-conditions:    
All system components are on.   
AR view has been loaded to the system.   
AR view is available for choosing on the menu.  
The ON/OFF switch is ON.  
Trainee is wearing the glasses.  


Triggers:
 Trainer clicks on 'Apply' on the desktop GUI.  

Basic Flow:  
1. Trainer selects an area from the ‘Area Menu’.  
2. Trainer selects an option from a ‘Skin Tone Menu’.  
3. Trainer clicks on 'Apply'.  
4. Trainee looks at the mannequin through the glasses.   
 
Exceptions:   
1.1. No area selection: Show error message informing that area selection is required.   
2.2. No skin tone selected: Show error message informing that skin tone  selection is required.   
4.1. The glasses are not able to detect the QR codes and map the AR textures to it.   



**Use case 3: CHANGE CORE/LIMBS SKIN TONE.**  

Brief:
As a trainer, I want to apply skin tone changes to the mannequin as 2 different categories, core (head and trunk) and limbs (extremities).  

Actor:
Trainer
Trainee  

Post-Conditions:
Success Guarantee: Trainee observes the mannequin’s core and extremities having different skin tones.  

Pre-conditions:    
All system components are on.   
In the ‘Areas Menu’, the core and limbs options are separately selectable.   
The Skin Tone Menu is populated with at least one design.   
The ON/OFF switch is ON.   

Triggers:
Trainer clicks on 'Apply' on the desktop GUI.  

Basic Flow:  
1.Trainer selects an area (core or extremities) from the ‘Area Menu’  where the change will be applied.  
2.Trainer drags the option to the desired area on the mannequin.  
3.Trainer clicks on 'Apply' on the desktop GUI.  
4.Trainee looks at the mannequin through the glasses.  

Exceptions:   
1. 1. No area selection: Show message informing that no area selection has been made, default settings applied.   
2.2. No skin tone selected: Show message informing that no skin tone selection has been made, default settings applied.   
4.1. The glasses are not able to detect the QR codes and map the AR textures to it.   




**Use case 4: CREATE LOCALIZED AFFECTION**

Brief:
As a trainer, I want to create localized affection (eg. rash, bruise, discoloration, etc.) on specific parts of the mannequin.  

Actor:
Trainer
Trainee  

Post-Conditions:
Success guarantee: Trainee observes an affection on the specified area of the mannequin.   
 
Pre-conditions:   
All system components are on.  
Click and drag feature works properly.  
The 'Localized Affection Menu' is populated with at least one design. 
The ON/OFF switch is ON.     

Triggers:
Trainer clicks on 'Apply' on the desktop GUI.  

Basic Flow:  
1.Trainer selects an option from the 'Localized Affection' menu.   
2.Trainer drags the selected design to the desired area of the mannequin model.   
3.Trainer clicks on 'Apply' on the desktop GUI.  
4.Trainee looks at the mannequin through the glasses.  

Exceptions:     
3.1. The area to which the design was dragged is not valid (ie. outside of  mannequin). No design will be applied.   
4.1. The glasses are not able to detect the QR codes and map the AR textures to it.   
  


**Use case 5:  CHANGE PERSPECTIVE**

Brief:
As a trainee, I want to see the AR mannequin coincide with the real mannequin at any angle when moving my position (and/or head’s position) with respect to it.   

Actor:
Trainee  

Post-Conditions:
Success guarantee: AR mannequin is mapped to the real mannequin in real time and allowing the trainee a change of perspective.  

Pre-conditions:   
All system components are on.    
Trainee is wearing the glasses.   
Trainer has turned on the AR feature.   

Triggers:
Trainee changes their position (or head position) with respect to the mannequin.  

Basic Flow:  
1.Trainee looks at the mannequin through the glasses for QR code detection.   

Exceptions:   
1.1. The glasses are not able to detect the QR codes and map the AR textures to it.   
1.2. The glasses do not allow for dynamic QR code detection.   



**Use case 6:   HANDLE MANNEQUIN**

Brief: 
As a trainee, I want to see the AR mannequin’s movements coincide with the real mannequin’s movements.  

Actor:
Trainee  

Post-Conditions: Success guarantee: AR mannequin is mapped to the real mannequin in real time and allowing the trainee to manipulate it fluently.  

Pre-conditions:     
All system components are on.   
Trainee is wearing the glasses.   
Trainer has turned on the AR feature.   

Triggers:
Trainee changes the mannequin’s position.  

Basic Flow:  
1.Trainee looks at the mannequin through the glasses for QR code detection.   

Exceptions:  
1.1. The glasses are not able to detect the QR codes and map the AR textures to it.   

Inclusions:
Handle a specific component of the mannequin while the rest stays in place.  


**Use case 7:   ADD A DESIGN**

Brief:As a trainer, I want to add a design (skin tone or affection) to the menus.   

Actor: Trainer  

Post-Conditions: Success guarantee: Design added is selectable in the Menus. 
  
Pre-conditions:     
All system components are on.   
Design is a .jpeg file.  

Triggers: Trainer clicks on the ‘Add’ button next to the ‘X Menu’ label.  

Basic Flow:    
1.Trainer clicks the ‘+’ button on the design Menu corner.  
2.System prompts trainer to choose a file from PC.  
3.Trainer selects desired file from PC and clicks ‘Open’.  
4.System loads the design file and informs status (success/failure).  

Exceptions:   
3.1.  There are no .jpeg files in PC.  
4.2.  JPEG file could not be loaded. System informs failure status.   

Extensions:  
Add design to Skin Tone Menu.  
Add design to Localized Affection Menu.  


![use case diagram](https://github.com/401AR/IMAGES/blob/master/UseCaseDia.jpg)

## Technical Resources

The baby model and texture deliverables must be editable so the client can extend system functionality to include more conditions and mannequins in the future.

### Hardware
* Epson BT200 - AR Glasses model, expected to map textures within a foot/20 cm accuracy.
* Mannequin - The current system; a physical model of a baby, featuring electronic components.

### Software
* Unity 5.5.0f - all team members must use this specific version to prevent cross-version issues.
* Android 4.0.4 -compatible with android for the use of the glasses
* C# / Mono - all team members must code in the same language.
* Moverio SDK - (Unity addon package) - https://www.wikitude.com/external/doc/documentation/6.0/unity/sampleunity.html
* Vuforia Unity Extension 5.3.6 - (Unity addon package for QR Codes) - https://library.vuforia.com/all-articles
* Blender, 3DSMax, Unity, or equivalent - A modelling program will need to be decided upon to render and manipulate the 3D model of the mannequin.

## Similar Products

Most similar products are focused on a more general QR-Code -> Some form of 3D output model, primarily used for advertisements.  Elements4D is the most relevant example, as it creates manipulatable interactive elements from paper cubes, and features texture overlays.

* Elements4D - Scans cubes to create interactive, manipulatable elements - http://www.freetech4teachers.com/2014/02/elements4d-exploring-chemistry-with.html#.WJI0U_krLIU
* Aurasma - QR Code Scanner to interactive output - https://www.aurasma.com

## Mock UI  

![use case diagram](https://github.com/401AR/IMAGES/blob/master/INTRO_SCREEN.png)
![use case diagram](https://github.com/401AR/IMAGES/blob/master/OFF_SCREEN.png)
![use case diagram](https://github.com/401AR/IMAGES/blob/master/ON_SCREEN.png)
![use case diagram](https://github.com/401AR/IMAGES/blob/master/INVALID_SURFACE.png)
![use case diagram](https://github.com/401AR/IMAGES/blob/master/IMPORT_OPEN.png)
![use case diagram](https://github.com/401AR/IMAGES/blob/master/IMPORT_STATUS.png)
![use case diagram](https://github.com/401AR/IMAGES/blob/master/BLUE_SKIN.png)
![use case diagram](https://github.com/401AR/IMAGES/blob/master/BACK_RASH.png)
![use case diagram](https://github.com/401AR/IMAGES/blob/master/CONNECTION_FAIL.png)