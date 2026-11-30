# Entity::AddBuoyancyForce

This methods applies a buoyancy force to the object, for fluids.

## Syntax

- void **AddBuoyancyForce**(const [Plane](Plane.md) plane, const float density = 1.0f, const float viscosity = 0.1f)

| Parameter | Description |
|---|---|
| plane | fluid surface plane |
| density | fluid density |
| viscosity | fluid viscosity |

## Example

```c++
#include "Leadwerks.h"

using namespace Leadwerks;

int main(int argc, const char* argv[])
{
    //Get the displays
    auto displays = GetDisplays();

    //Create a window
    auto window = CreateWindow("Leadwerks", 0, 0, 1280, 720, displays[0], WINDOW_CENTER | WINDOW_TITLEBAR);

    //Create a world
    auto world = CreateWorld();

    //Create a framebuffer
    auto framebuffer = CreateFramebuffer(window);

    //Create a camera
    auto camera = CreateCamera(world);
    camera->SetClearColor(0.125);
    camera->SetPosition(0, 3, -8);

    //Create a light
    auto light = CreateBoxLight(world);
    light->SetRotation(45, 35, 0);
    light->SetRange(-10, 10);
    
    //Create a model
    auto model = CreateBox(world, 4, 0.25, 4);
    model->SetMass(1.0f);

    //Main loop
    while (window->Closed() == false and window->KeyDown(KEY_ESCAPE) == false)
    {
        model->AddBuoyancyForce(Plane(0, 1, 0, 2), 1.0f, 0.1f);
        world->Update();
        world->Render(framebuffer);
    }
    return 0;
}
```
