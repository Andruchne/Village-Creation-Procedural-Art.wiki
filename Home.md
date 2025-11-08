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
For this purpose, reference pictures from the original game were collected and summarised in their details,<br>
creating a list of requirements out of them.

<img width="700" height="500" alt="Structures" src="https://github.com/user-attachments/assets/28d1726a-a985-444c-9638-9d4ed7f496a9" />

## Materials
With the reference pictures of the architecture collected, different kinds of materials could also be extracted.<br>
These would then be a guideline for what kinds of texture variation will be needed, to achieve a similar look.

<img width="700" height="600" alt="Materials" src="https://github.com/user-attachments/assets/a8724a57-ac9f-4676-9f55-128c35e255f5" />

## Village Structure
Additionally, the road and structure placement needed to be taken into consideration.<br>
This would give insight into how many different types of building should be included in one village,<br>
as well as the shape of the road.

<img width="346" height="346" alt="image24" src="https://github.com/user-attachments/assets/d0954de9-6675-430a-81d5-c12ebb67a0b9" />
<img width="615" height="346" alt="image23" src="https://github.com/user-attachments/assets/997b3399-3bb6-4144-9b63-0c9681367ee6" />
<br>
<br>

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

## Creating Grammars/Structures
With the base set, the reference pictures were then used to create similar looking structures,<br>
with all models and textures that were available.

<img width="700" height="220" alt="1" src="https://github.com/user-attachments/assets/7b0ab6cf-a00a-49a0-82af-4ef9aa9d4149" />

<img width="700" height="300" alt="2" src="https://github.com/user-attachments/assets/94387679-2ca1-4f72-a23f-50f6d48c2782" />

<img width="700" height="240" alt="3" src="https://github.com/user-attachments/assets/9539df30-6beb-4985-86c7-f1b025cc058b" />

<img width="700" height="220" alt="4" src="https://github.com/user-attachments/assets/255bb8ab-3603-45f2-a5f5-315234e0ce5b" />

<img width="700" height="260" alt="5" src="https://github.com/user-attachments/assets/70cc0e17-be1c-4d5f-bf90-988a2fd12b9b" />

<img width="700" height="240" alt="6" src="https://github.com/user-attachments/assets/4cb36593-1e9c-4e92-9ec0-b4fad9eff7c9" />

<img width="700" height="600" alt="7" src="https://github.com/user-attachments/assets/b5d691b4-715e-4ad6-ab7f-29fb297fcada" />

<br>
<br>

# Tooling

## Shape and Grammar Configuration
Every grammar has their own configuration, which determines certain details for that building, such as length, door placement, or additional features.<br>
If left unchanged, these would take on a random value. If the random creation is suitable, one can also copy the seed with which those values were created, to easily be able to copy those settings over to other grammars of the same type.

<img width="676" height="382" alt="image" src="https://github.com/user-attachments/assets/ae739c2f-5b29-4688-b148-e17833c54696" />
<br>

## Pillar Block
A lot of grammars utilised pillar blocks. These would have varying heights and different types of fences, which is why they were turned into configurable blocks.<br>

<img width="675" height="218" alt="image" src="https://github.com/user-attachments/assets/db25471a-c4af-4bf3-9b29-d177ad35546d" />
<br>

## Structure Drawer
To easily be able to create new grammars on any surface, a tool was developed.<br>
It allows rotating the structure and changing the type easily, placing it on the surface pointed at with the cursor.
<br>
<br>
<img width="803" height="425" alt="image" src="https://github.com/user-attachments/assets/0a4b2ebc-e476-450e-92b7-ff9b69bdee77" />
<img src="https://github.com/user-attachments/assets/d05947dd-f5a4-4dea-ac2e-713cb80499c0" alt="td2">
<br>

## Splines for Roads
Since the village structure consisted of turning shapes and curves, a spline was used to configure easy positions.<br>
These positions would then be used in another grammar, creating structures based on the values given.

<img width="662" height="365" alt="image" src="https://github.com/user-attachments/assets/e219b9cf-3b14-4012-8e8a-dba5ec9560d4" />
<img src="https://github.com/user-attachments/assets/3c273bea-3186-4196-92ff-e18bc18f5578" alt="td1">
<br>
<br>

# Optimization
Besides the obvious steps of preventing double placement/z-fighting of building blocks, a simple LOD system was put in place.<br>
This ensured that rendered graphics would be kept to a minimum, if they are too far to see properly in the first place.<br>
With this approach, a substantial amount of resources was saved, which would otherwise have been processed in the draw call.

<img width="675" height="72" alt="image" src="https://github.com/user-attachments/assets/8f8b8956-ef9f-4bb0-bcdf-fe8c0782ff51" />

![LOD](https://github.com/user-attachments/assets/26b49c72-d43a-4fa2-bf02-a6389398bc44)

# Shaders
To further enhance the optic feasibility, shaders were used for structures like pillars, roofs, and trees. 

## Billboard Shader
![Billboard Shader](https://github.com/user-attachments/assets/19285a7d-889e-43ea-95c7-c0058f1aa8af)

## Snow Shader
![2](https://github.com/user-attachments/assets/1fbf5b10-0f2c-459f-8b58-eb70ab942039)
