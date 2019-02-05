# Model loading
This implementation loads a model to the screen with the [Assimp](http://www.assimp.org/) library. It also applies directional and point lighting techniques.

Lighting techniques are used to show the model's material qualities:
1. **Directional lighting**

    ![Directional front](https://github.com/JayDee-github/LearnOpenGL/wiki/images/model-loading/directional_front.jpg)
    ![Directional back](https://github.com/JayDee-github/LearnOpenGL/wiki/images/model-loading/directional_back.jpg)

2. **Point lighting**

    ![Point lighting](https://github.com/JayDee-github/LearnOpenGL/wiki/images/model-loading/two_point.jpg)

The code follows examples outlined outlined in:
* https://learnopengl.com/Model-Loading/Assimp
* https://learnopengl.com/Model-Loading/Mesh
* https://learnopengl.com/Model-Loading/Model

## Changes over example code
* Lighting modes are implemented to show the material qualities of the Model.
* Ability to switch between mesh, point and fill rendering modes.

## Running the implementation
* Navigate the Solution Explorer to path:

    `Solution -> 03.model_loading -> 01-03.model_loading_and_lighting`
* Left-click the project name and select **Set as Startup Project** from the pop-up window.
* Press **F5** to run the project.

## Interfacing with the implementation

### Exiting
Press the **ESC** key to exit the implementation.

### Movement
The movement key-bindings follow an FPS-style scheme:
* **W** move forward
* **S** move back
* **A** move left
* **D** move right
* **Spacebar** move up
* **Left-Shift** move down
* **Mouse-movement** look around the world.

### Rendering manipulations
The numeric keys **1-5** are used to switch lighting and rendering modes:
* **1** _Directional lighting_
* **2** _Point lighting_
* **3** _Mesh rendering mode_
* **4** _Point rendering mode_
* **5** _Fill rendering mode_

