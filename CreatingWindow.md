# 3. Creating a Window
Here is a example of a simple window using FiscionX:

```cpp
#include "FiscionCore.h"

void update() {
    FiscionX::Core::ClockTick();

    float camVel = FiscionX::Core::Camera.speed * FiscionX::Core::deltaTime;
    if (FiscionX::Input::GetKeyPressed(FISCIONX_KEY_W) == true) FiscionX::Core::Camera.position += FiscionX::Core::Camera.front * camVel;
    if (FiscionX::Input::GetKeyPressed(FISCIONX_KEY_S) == true) FiscionX::Core::Camera.position -= FiscionX::Core::Camera.front * camVel;
    if (FiscionX::Input::GetKeyPressed(FISCIONX_KEY_A) == true) FiscionX::Core::Camera.position -= FiscionX::Core::Camera.right * camVel;
    if (FiscionX::Input::GetKeyPressed(FISCIONX_KEY_D) == true) FiscionX::Core::Camera.position += FiscionX::Core::Camera.right * camVel;
}

void draw() {
    glm::mat4 view = FiscionX::Core::Camera.GetView();
    glm::mat4 projection = glm::perspective(
        glm::radians(FiscionX::Core::Camera.fov),
        (float)FiscionX::Core::SCREEN_WIDTH / FiscionX::Core::SCREEN_HEIGHT,
        FiscionX::Core::NEAR_PLANE,
        FiscionX::Core::FAR_PLANE
    );
    glm::mat4 viewProj = projection * view;

    FiscionX::Core::RenderAllShadowPasses(view, projection, viewProj);
    FiscionX::Core::Draw::ClearBackground(0.1f, 0.1f, 0.1f, 1.0f);
    FiscionX::Core::SortModels();

    //Your draw function

    FiscionX::Core::Draw::SwapBuffers();
}

int main() {
    FiscionX::Core::Set3DSettings(4096, 4096, 4096, 15.0f, 0.01f, 100.0f);
    FiscionX::Core::NewWindow(1280, 720, "FiscionX");

    FiscionX::Core::CreateAllShadowMaps();

    while (!glfwWindowShouldClose(FiscionX::Core::Window)) {
        update();
        draw();
    }
    FiscionX::Core::Terminate();
    return 0;
}
```

FiscionX works with the main namespace "FiscionX". You can access the FiscionX modules by it and its functions too.

The modules are:
- FiscionX::Vector3
- FiscionX::Math
- FiscionX::Input
- FiscionX::UI
  - FiscionX::UI::Image
  - FiscionX::UI::Text
  - FiscionX::UI::Video
- FiscionX::Model
- FiscionX::Light
- FiscionX::Physics
  - FiscionX::Physics::Shape
  - FiscionX::Physics::Rigidbody
  - FiscionX::Physics::Vehicle
- FiscionX::Camera
- FiscionX::Sound
- FiscionX::Core

Some global static variables are included in FiscionX::Core, which you can change the values or get them.