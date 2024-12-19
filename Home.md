1. What is Scribble2D?
2. How Does Scribble2D Work?
3. Why Scribble2D?

# What is Scribble2D?
Scribble2D is a client application platform that serves as a 2D rendering engine for Windows applications build on C++ and OpenGL. It has been created by myself (Mason Luna) for the express purpose of building personal projects that require a 2D renderer.

# How Does Scribble2D Work?
A Scribble2D client creates an Application class with a set of Layers sitting on a Layer Stack. While running, the Application iterates through each Layer on the stack each frame, drawing renderable Objects to the window.

# Why Scribble2D?
Unlike other rendering/game engines, Scribble2D exists for the sole purpose of drawing objects to the screen. It is built for users to have a head start at learning graphics programming and shader languages. If you're interested in learning OpenGL, consider looking into Scribble2D as a jumping off point.