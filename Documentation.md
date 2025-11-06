# Overview
To be able to create tooling for procedural structure generation, several steps need to be taken into account.

- Research is needed to get an idea of what it is, that needs to be created specifically.
- A code base needs to be established, used by each of the structures. This would in return be used to create those structures one by one.
- Tooling for easier customisation and placement of the formerly created structures.
- Optimization to keep the procedurally generated environment efficient in terms of performance.

All these steps have been undergone in this project, and are subject to be covered in this Wiki.
<br>
<br>

# Research
## Architectural Elemements
First, the aimed for architecture needed to be analysed.<br>
For this purpose, reference pictures from the original game were collected and summarised in their details, creating a list of requirements out of them.

<img width="700" height="500" alt="Structures" src="https://github.com/user-attachments/assets/28d1726a-a985-444c-9638-9d4ed7f496a9" />

## Materials
With the reference pictures of the architecture collected, different kinds of materials could also be extracted.<br>
These would then be a guideline for what kinds of textures variation will be needed, to achieve a similar look.

<img width="700" height="600" alt="Materials" src="https://github.com/user-attachments/assets/a8724a57-ac9f-4676-9f55-128c35e255f5" />

## Village structure
Additionally, the road and structure placement needed to be taken into consideration.<br>
This would give insight into how many different types of building should be included in one village, as well as the shape of the road.

<img width="346" height="346" alt="image24" src="https://github.com/user-attachments/assets/d0954de9-6675-430a-81d5-c12ebb67a0b9" />
<img width="615" height="346" alt="image23" src="https://github.com/user-attachments/assets/997b3399-3bb6-4144-9b63-0c9681367ee6" />

# Code Base
In the context of procedural generation, two terms would be important: 
[Shapes](https://github.com/Andruchne/Village-Creation-Procedural-Art/blob/main/PA%20Morthal/Assets/Scripts/Tools/Shape.cs) 
and 
[Grammars](https://github.com/Andruchne/Village-Creation-Procedural-Art/tree/main/PA%20Morthal/Assets/Scripts/Grammars/Houses).<br>
<br>
The shape class would form the basis for each structure, holding all the important functionality needed.<br>
Classes that inherit from this shape class, are called grammars.<br>
These are the procedurally generated structures of the village, namely the different houses, and environmental elements such as trees.<br>
Using the shape class they inherit from, they would create new instances of themselves recursively, until a complete structure was created.
<br>
<br>
A basis for the shape class was already given as a starting point for this module, and was then adjusted/extended based on the needs of the grammars for this project.
<br>
<br>
<img width="676" height="382" alt="image" src="https://github.com/user-attachments/assets/ae739c2f-5b29-4688-b148-e17833c54696" />

# Tooling