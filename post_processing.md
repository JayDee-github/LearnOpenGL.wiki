# Framebuffers and Post-processing
This implementation applies post-processing techniques.

The scene is first rendered to a framebuffer as a screen-sized texture. The texture is edited with a variety of post-processing algorithms then rendered on a screen-sized quad.

The following post-processing effects are implemented:
1. **No filter**: the original scene is draw without post-processing effects.

    ![No filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_opengl/post_processing/no_filter.jpg)

2. **Inversion filter**: RGB colors in the scene are inverted.

    ![Inversion filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_opengl/post_processing/inversion.jpg)

3. **Grayscale filter**: RGB colors are converted to a black and white spectrum.

    ![Grayscale filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_opengl/post_processing/grayscale.jpg)

4. **Sharpen filter**: edges are more defined.

    ![Sharpen filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_opengl/post_processing/sharpen.jpg)

5. **Blur filter**: edges are less defined.

    ![Blur filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_opengl/post_processing/blur.jpg)

6. **Edge Detection filter**: implemented like the sharpen filter but more contrast is added between edges.

    ![Edge detection filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_opengl/post_processing/edge_detection.jpg)

7. **Emboss filter**: an effect that makes details on a flat surface seem raised.

    ![Emboss filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_opengl/post_processing/emboss.jpg)

8. **Top-Sobel filter**: an edge detection filter that emphasizes horizontal edges more than vertical edges.

    ![Top-Sobel filter](https://github.com/JayDee-github/LearnOpenGL/wiki/images/advanced_opengl/post_processing/top_sobel.jpg)

The code follows examples outlined in:
* https://learnopengl.com/Advanced-OpenGL/Framebuffers

## Changes over example code
* The ability to toggle between filters.
* Emboss and Top-Sobel filters.

## Running the implementation
* Navigate the Solution Explorer to path:

    `Solution -> 04.advanced_opengl -> 05.framebuffers_and_post_processing`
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
The numeric keys **1-8** are used to switch post-processing modes:
* **1** _No filter_
* **2** _Inversion_
* **3** _Grayscale_
* **4** _Sharpen_
* **5** _Blur_
* **6** _Edge detection_
* **7** _Emboss_
* **8** _Top-Sobel_

