# Project Overview

Our client currently uses a baby mannequin to train medical students.  While useful, it cannot simulate dynamic symptoms, such as a spreading rash, without damaging the mannequin.  Subsequently, we are developing an augmented reality project that overlays textures on a virtual baby, mapping these textures to QR codes affixed to the mannequin.  These projections can be changed by a moderator working on a personal computer.  Projected textures will be visible to the user wearing the AR glasses and the moderator (in the form of a preview).  Our user base consists of medical students, simulation training personnel, TAs, and professors, and is used to assess students ability to accurately diagnose infants in emergency simulations. AR has the potential to improve grading of medical students, improve student knowledge retention, and could be scaled up to train for any number of medical simulations.

## Project Glossary

* **Assessment Finding** - a texture that indicates some type of visual symptom. 
* **Controller**  - The Trainer, Specialist, Processor, TA, or other staff member in charge of assessing students by manipulating simulations.
* **Hologram Texture** - any AR textures that are overlaid on top of the virtual (3D) baby model.
* **Mannequin** - The current system; a physical model of a baby, featuring electronic components.
* **User** - The Trainee or Student experiencing an AR simulation for the sake of having their abilities assessed.
* **Trainee** - see User
* **Trainer** - The personnel conducting the medical simulation.

## Storyboarding

![Storyboard Image](IMAGES/401 storyboard2.pdf)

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
Personal PC runs Windows 10. 
All system components are on. 
The mannequin’s skin tone has a pre-set default value (OFF).
The trainer has selected a AR view. (ON)
Trainee is wearing the glasses?? 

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
Personal PC runs Windows 10. 
All system components are on. 
AR view has been loaded to the system.
AR view is available for choosing on the menu.
The ON/OFF feature is working.
Trainee is wearing the glasses.

Triggers:
 Trainer moves the switch from OFF to ON on the desktop GUI.

Basic Flow:
1. Trainer selects an area from the ‘Area Menu’.
2. Trainer selects an option from a ‘Skin Tone Menu’.
3. Trainer moves switch from OFF to ON.
4. Trainee looks at the mannequin through the glasses.

Exceptions: 
1.1. No area selection: Show error message informing that area selection is required. 
2.2. No skin tone selected: Show error message informing that skin tone  selection is required. 
4.1. The glasses are not able to detect the QR codes and map the AR textures to it. 


