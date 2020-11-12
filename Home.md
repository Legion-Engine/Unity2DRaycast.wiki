Welcome to the Unity2DRaycast wiki!

# Relevance
Ray Tracing is on the rise as a new alternative to real-time rendering with accelerated algorithms and hardware.
Unity has been pushing the state of the art for 2D lighting in the past years with their 2D lighting solution.
In this prototype I tried to combine ray tracing with 2D lighting in order to create great looking 2D scenes.

# The Prototype

The prototype I created uses a custom Render pipeline based on Unitys SRP.
If you want to learn about SRP checkout [Cat Like Codings](https://catlikecoding.com/unity/tutorials/scriptable-render-pipeline/) tutorial on writing a costum SRP.
For the ray tracing I use a compute shader if you want to learn the basics of Unity compute shader ray tracing I suggest checking out [Three Eyed Ravens Tutorials](http://three-eyed-games.com/2018/05/03/gpu-ray-tracing-in-unity-part-1/).
For denoising I use an image effect shader to progressively sample (as suggested in by three eye raven) in addition I use an edge avoiding atrou blur in an compute shader.
If you want to get some insight into the basics of denoising I suggest checking out these two blog post on [Filtering](https://alain.xyz/blog/ray-tracing-filtering)   and on [Denoising ](https://alain.xyz/blog/ray-tracing-denoising).
 
# Setting up Unity 

If you want to checkout the repository and run unity you will probably get an error. In order to open the Unity project you need to setup Unity SRP.
Go to the [Unity Graphics Github repository](https://github.com/Unity-Technologies/Graphics) to clone the SRP source files. 
Make sure to use SRP version 8.x.
After cloning go find the manifest.json file in the Unity project packages folder and change the file path for "com.unity.render-pipelines.core" to the location of your cloned SRP source files.




