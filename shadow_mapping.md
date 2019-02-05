# Shadow-mappping and post-processing
This implementation applies shadow-mapping and post-processing techniques.

Coordinate transformations, projections and vector calculations are used to simulate shadows in a basic geometric scene.

![Shadows](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/shadows.jpg)

Post-processing techniques are also used to create various after effects.

![Post processing](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/post_processing.jpg)

The code follows examples outlined in:
* https://learnopengl.com/Advanced-Lighting/Shadows/Shadow-Mapping
* https://learnopengl.com/Advanced-OpenGL/Framebuffers

## Changes over example code
* The ability to toggle shadowing effects.
* The ability to toggle post-processing effects.

## Running the implementation
* Navigate the Solution Explorer to path:

    `Solution -> 05.advanced_lighting -> 03.shadow_mapping_and_post_processing`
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
The numeric keys **1-3** are used to select shadow-mapping algorithms:
* **1** _Toggle shadow-mapping (off by default)_: There will be a couple graphical anomalies (bugs) present initially.
The anomalies can be removed by toggling the **2** and **3** keys detailed below.

    ![Shadow off](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/toggle_shadow_off.jpg)
    ![Shadow on](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/toggle_shadow_on.jpg)

* **2** _Toggle shadow acne (on by default)_: One of the bugs inherent in the original shadow-mapping
algorithm is called shadow-acne. The bug happens because of the discrete resolution of the depth buffer.
The bug is resolved by adding an offset to each calculation.

    ![Shadow acne on](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/cubemaps_and_reflections/shadow_acne.jpg)
    ![Shadow acne off](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/toggle_shadow_on.jpg)

* **3** _Toggle Depth-averaging (off by default)_: The shadow-mapping algorithm with the shadow acne fix
gives realistic results. However, a closer inspection reveals pixilated edges of the
shadows. The effect can be mitigated by running an averaging algorithm around the edges of the shadows.

    ![Depth averaging off](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/depth_averaging_off.jpg)
    ![Depth averaging on](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/depth_averaging_on.jpg)

Keys **8, 9, i, o, p, k and l** are used to select post-processing effects:

* **8** _No post-processing filter_: the scene is drawn without post-processing effects.

    ![No filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/toggle_shadow_on.jpg)

* **9** _Edge detection filter_: implemented like a sharpening filter, but more contrast is added between edges.

    ![Edge detection filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/edge_detection.jpg)

* **0** _Emboss filter_: an effect that makes details on flat surfaces seem raised.

    ![Emboss filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/emboss.jpg)

* **i** _Inversion filter_: RGB colors in the scene are inverted.

    ![Inversion filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/inversion.jpg)

* **o** _Blur filter_: edges are averaged and less defined.

    ![Blur filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/blur.jpg)

* **p** _Top-Sobel filter_: an edge detection filter that emphasizes horizontal edges more than vertical edges.

    ![Top-Sobel filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/top_sobel.jpg)

* **k** _Grayscale filter_: RGB colors are averaged and converted to a black and white spectrum.

    ![Grayscale filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/grayscale.jpg)

* **l (lowercase "L")** _Sharpen filter_: edges are more defined.

    ![Sharpen filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_lighting/shadow_mapping/sharpen.jpg)

