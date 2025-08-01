# 2. Features & How it Works
## 2.1 Features
FiscionX has powerful modules to help you make your game easily and quickly:
- Core Module
   - On this module, you will find all the main functions to make FiscionX work.
- 3D model loader Module
   - A powerful module that loads 3D **glb** models with, and uniquely, embedded textures and materials within them, and skeletal animations.
- Sound Module
   - This module allows you to play sounds and configure effects, volume and spatial position to create a 3D immersion. Powered by FMOD
- UI module
   - Image
      - With this module, you can create 2D textures based on images (either .png or .jpg and other image files suffixes) and render them on the screen, in addition to modify scale, antialising, rotation and other image properties.
   - Text
      - Draw texts with custom fonts, sizes, position and rotation.
   - Video
      - Allows you to render videos directly on the game window. Perfect for cutscenes or other applications, like splash screens.
   - Physics Module
      - The FiscionX Physics allow you to create immersion and realism to your game by adding physics to objects. Rigidbodies, Kinectic Bodies, Car systems and etc. This module uses the Havok Physics 2018 SDK, which brings to it reliability and performance.

## 2.2 How does it work?
FiscionX works using the following libraries:
- OpenGL for rendering
- STB IMAGE for image loading and conversion to OpenGL GLuint textures.
- FMOD to deal with spatial sound.
- Havok Physics 2018 engine for collisions, rigidbodies, and dynamics.
- TinyGLTF to load 3D models and extract its vertices, indices, textures, skeleton and more.

FiscionX is a framework with single header, with no external includes. And other standard C++ libraries are already included, like:
- <iostream>, <vector>, <string>, <map>, <functional>, <filesystem>,
<fstream>, <thread>, <algorithm>, <cmath>, <math.h>

## 2.3 Warnings and advices
Nothing scary for now. Just use and have fun.