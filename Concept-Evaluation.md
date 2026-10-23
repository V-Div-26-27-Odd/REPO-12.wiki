## PUGH CHART
## Assign Weights to the Objectives

| Objectives | Weights |
| :--- | :---: |
| Accuracy | 10 |
| ease of use | 8 |
| portability | 6 |
| processing | 7 |
| image quality | 9 |
| cost | 9 |

---

## Pugh Chart for Alternative Designs

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
| :--- | :---: | :---: | :---: | :---: | :---: | 
| Accuracy | 10 | + | - | Datum | - | 
| Ease of use | 8 | - | + | Datum | + | 
| Portability | 6 | - | + | Datum | + | 
| Processing speed | 7 | + | - | Datum | + | 
| image quality | 9 | + | - | Datum | - |
| cost | 9 | - | + | Datum | + |
| **Score (+)** | | 19 | 23 | 0 | 30 |
| **Score (-)** | | 23 | 17 | 0 | 19 | 
| **Total** | | **-4** | **6** | **0** | **+11** |

---

## 5.1 JUSTIFICATIONS FOR SCORE GIVEN 
| Design No. | Objective | Score Allocated | Justification for the Score |
| :---: | :--- | :---: | :--- |
| **1** | accuracy | +10 | the design provides a better accuracy in comparison with the referce design |
| | Ease of use | -8 | the motorized mechanism and associated controls may require additional setup and operations |
| | probability | -6 | the motorized components increase the size and reduce the probability of a system |
| | processing speed | +7 | the motorized operation helps improve the speed of the process |
| | image quality | +9 | the imaging arrangement provides better image quality for observation and analysis |
| | cost | -9 | The motor, control components and associated hardware increase the overall cost |  
| **2** | accuracy  | -10 | The fixed camera arrangement may provide less flexibility for obtaining accurate measurements than the reference design |
| | ease of use  | +8 | The fixed arrangement is relatively simple to operate and requires fewer adjustments |
| | probability | Datum | The simpler arrangement makes the system easier to transport |
| | processing speed  | Datum | Manual positioning or adjustments may increase the time required to complete the process |
| | image quality | -9 | The action camera setup may provide less suitable image quality for the required analysis than the reference design |
| | cost | +9 | The use of a relatively simple setup helps reduce the overall system cost |
| **3** | accuracy | Datum | This design is selected as the reference for comparing the accuracy of the other alternatives |
| | ease of use | Datum | The ease of use of this design is taken as the baseline for comparison |
| | probability | Datum | The portability of this design serves as the reference for the other alternatives |
| | processing speed | Datum | The processing speed of this design is used as the baseline for comparison |
| | image quality | Datum | The image quality of this design is used as the reference standard |
| | cost | datum | The overall cost of this design is used as the baseline for cost comparison |
| **4** | accuracy | -10 | The mobile camera arrangement may provide lower measurement accuracy than the reference design |
| | ease of use | +8 | The motorized movement and mobile camera setup can simplify operation by reducing manual adjustments |
| | probability | +6 | The use of a mobile camera and a relatively compact arrangement improves portability |
| | processing speed | +7 | Motorized movement helps make the image acquisition process faster | 
| | image quality | -9 | The mobile camera may provide less consistent image quality than the reference camera arrangement |
| | cost | +9 | Using a mobile camera and a DC motor can reduce the overall cost compared with more specialized equipment |

---

## Selected Design
<img width="960" height="1280" alt="1" src="https://github.com/user-attachments/assets/49b1ae78-cff7-45db-8b89-2a368bd57807" />


5.2 MECHANISMS

* The object is placed on a rotating platform, which is driven by a DC geared motor to capture images from different angles.
* A camera captures overlapping images of the object at predefined angular intervals as the platform rotates.
* The captured images are transferred to a computer for image processing and analysis.
* Photogrammetry software identifies common features across multiple images and matches corresponding points to estimate the object’s three-dimensional structure.
* The processed images are used to reconstruct a 3D model of the object, allowing its shape, dimensions, and surface features to be analyzed. 
  
## PRODUCT ARCHITECTURE
## Function clustering
<img width="1612" height="527" alt="Screenshot 2026-10-23 182004" src="https://github.com/user-attachments/assets/737935d7-433c-4f2c-9851-96c19954a190" />


