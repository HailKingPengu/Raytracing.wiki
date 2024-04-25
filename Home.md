# Ray tracing performance test
![Front Page](https://i.imgur.com/qnlQdAe.png)
## Description

Ray tracing is a rendering technique that uses the bouncing of individual light rays to accurately render images. It excels at specular and diffuse light reflections, because of the fact that it gathers light from a bouncing ray. The renderer, however, does not have great performance due to the high amount of calculations that need to be executed per pixel. The amount of calculations gets largely decided by two factors; rays per pixel and max number of bounces. 
Tracing a single ray per pixel produces a very noisy image so most often a single pixel casts multiple rays and averages the result. This goes at the cost of performance, however.
To achieve realistic lighting effects and reflections the rays bounce from surface to surface. The amount of times this can happen defines the light reflections but also strongly affects 
The performance also heavily relies on the composition of the scene, caused by factors such as sharp corners causing many small bounces and a lack of light affecting the image quality.

The prototype was based on a web series named [Ray Tracing In One Weekend (Shirley, 2024)](https://raytracing.github.io/books/RayTracingInOneWeekend.html), and [a video on ray tracing by Sebastian Lague (Lague, 2023)](https://www.youtube.com/watch?v=Qz0KTGYJtUk). The prototype was built in the Unity game engine.

Evaluation proposal: Implement Ray Tracing in Unity using compute shaders and compare the performance in FPS using different parameters for its properties.

Although the concept of real time ray tracing has been around for a long time, development sparked by hardware and algorithmic improvements (Friedrich, et al., 2006) , its use and development have become more widespread as graphics processors have gotten more and more capable (Whitted & Stich, 2019). 
 
## Bounces and ray counts in well lit scene

In a simple, well lit scene it was tested what impact of both the max bounce count and the ray count per pixel had on performance, at a 1920 by 1080 resolution.
 
![Well lit graph results](https://i.imgur.com/4gQd7IL.png)

### Analysis
The performance impact of reducing the rays per pixel is nearly linear, while the max number of bounces shows a sharp decline after 1 bounce and then evens out even towards 30 bounces. This can be explained by the program having to send out a set number of rays extra per frame, resulting in the complexity of the calculations being O(n). of course this is not exactly the case, as the frame has to be rendered to the screen and the CPU has to have its time to do operations, but the ray tracer itself follows this rule. Bounces don’t follow this rule, as they are dependent on the scene itself. A simple scene will have many rays bouncing out of bounds immediately and a more complex scene can have many corners for the rays to get stuck in.
In general the overall rendering speed prohibits 10 bounces per ray and above to realistically be used, as a framerate of 60 and below can be considered detrimental to the experience of a user.

![Well lit rendered image comparison](https://i.imgur.com/TMBf8Sz.jpeg)

Shown above is the visual result of a frame rendered with a set of values from the test performed.
It is visible that increasing the maximum number of bounces can significantly improve the visuals of a frame with few rays per pixels. A single bounce disallows the ray to take any colour after the first touch, resulting in black reflections and noise, so this is not enough for a satisfactory visual result. Moving up the amount of bounces brightens shadows and reflects colours between surfaces better. A value of 10 is where modifications stop having much of an effect.
With this in mind we can look at the values of rays per pixel, here we can see that a higher value consistently leads to less noisy visuals. Moving from a substantially noisy one ray to a comparably smooth 10 rays per pixel.
Overall, the middle ground of visuals and performance seems to lie at 5 rays per pixel and 10 bounces per ray. With this configuration the visuals are consistent and the performance remains good.

## Bounces and ray counts in complex dark scene

Next up, a scene with significantly less ideal circumstances. Environmental light is removed, replaced by several glowing balls, and more reflective balls are introduced into the scene. This scene was also rendered at a resolution of 1920 by 1080.
 
![Complex dark graph results](https://i.imgur.com/z15ZthZ.png)

### Analysis
As said in the analysis of the simple scene, the bounces have more impact on the performance of the renderer because the rays have more chances to bounce. In general this scene was harder to render too, the base performance of every number of rays per pixel being significantly lower than the simple well lit scene. The trend of performance decrease does remain the same for the rays per pixel.
 
![Complex dark rendered image comparison](https://i.imgur.com/fcwKfs5.png)

As seen in the renders above the quality of the renders has significantly decreased now that the light has been reduced. Another thing of note is that increasing the amount of bounces does not increase the visual fidelity of the rendered scene by much, compared to the simple scene where it is very effective.
In this scene the most effect comes from increasing the rays per pixel. Of course, the bounces per ray have to be above one to effectively render reflections, but in general for this scene it is preferable to keep them low as they have a significant impact on performance and minor impact on visual fidelity.
A good middle ground is at 5 rays and 3 bounces. This removes the extreme noise from the low ray renders but also keeps the performance at an acceptable level.

## Sources
Friedrich, H., Johannes, G., Dietrich, A., Scherbaum, M., Seidel, H.-P., & Slusallek, P. (2006, July 30). Exploring the use of ray tracing for future games. Retrieved from ACM Digital Library: https://dl.acm.org/doi/abs/10.1145/1183316.1183323
Lague, S. (2023, April 1). Coding Adventure: Ray Tracing. Retrieved from YouTube: https://www.youtube.com/watch?v=Qz0KTGYJtUk
Shirley, P. (2024, April 7). Ray Tracing in One Weekend. Retrieved from GitHub: https://raytracing.github.io/books/RayTracingInOneWeekend.html
Whitted, T., & Stich, M. (2019). In Ray Tracing Gems: High-Quality and Real-Time Rendering with DXR and Other APIs (p. 15). NVIDIA.

