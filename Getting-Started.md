# Getting Scribble2D
Scribble2D is an unreleased project, so if you'd like to use Scribble2D, you need to build it from the source code.

- **Downloading the Source Code**:
Clone the repository with `git clone --recursive https://github.com/Masonluna/Scribble2d`.

If the repository was cloned non-recursively, use `git submodule update --init` to clone the necessary submodules.

- **Building the Solution**:
In your project's root directory, run [GenerateProjects.bat](https://github.com/Masonluna/Scribble2D/blob/main/GenerateProject.bat) to build a Visual Studio 2022 solution. If you prefer another IDE, vs2022 can be replaced by [any IDE supported by premake](https://premake.github.io/docs/Using-Premake/).

# Hello, World!
The simplest Scribble2D application looks like this:

```cpp
#include <Scribble2D.h>

class ExampleLayer : public Scribble::Layer
{
private:
    Scribble::Renderer m_Renderer;
public:
    ExampleLayer()
        : Layer("Example")
    {}

    void OnUpdate(Scribble::Timestep ts) override
    {
        m_Renderer.DrawQuad(glm::vec2(200.0f, 200.0f), glm::vec2(35.0f, 35.0f), 0.0f, glm::vec3(1.0f, 0.0f, 1.0f));
    }
}

class App : public Scribble::Application
{
public:
    App()
    {
        PushLayer(new ExampleLayer());
    }
}

Scribble::Application* Scribble::CreateApplication()
{
    return new App();
}
```
This will render a pink 35x35 pixel square 200 pixels to the right of the left border and 200 pixels down from the top border. Inspecting the code, there are a few key points here worth breaking down:
- **Renderer Location**: In this example, the ExampleLayer object contains its own renderer. This is an example of the option to place a Renderer instance in each layer class, using the unique renderer instances to draw each layer. An alternative option would be to move m_Renderer to the App class, and pass in a reference to the renderer to each layer as needed.
- **No main function**: The client is not responsible for implementing main. Scribble2D implements main at [EntryPoint.h](https://github.com/Masonluna/Scribble2D/blob/main/Scribble2D-Core/src/Scribble2D/Core/EntryPoint.h). Instead, Scribble2D does not start to run any client code until `Scribble::CreateApplication()` is called. After that, `Run()` is called, so clients should think of `Run()` as their main function.
- **Scribble::CreateApplication**: `CreateApplication()` is an external global function that is expected to be implemented by the client. This is how the connection point thatScribble2D's engine uses to interact with the client. In this case, and in most cases, the only code needed here is to return a heap-allocated pointer to your child Application class.