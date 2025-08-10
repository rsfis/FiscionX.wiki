# 5. Core
## The FiscionX::Core module and what is it for
This module is responsible of managing the main functions and everything else.

FiscionX works with the main namespace "FiscionX". You can access the FiscionX modules by it and its functions too.
Some global static variables are included in FiscionX::Core, which you can change the values or get them, like FiscionX::Camera and its variables (glm::vec3 position, float yaw, float pitch, glm::mat4 front, glm::mat4 left, glm::mat4 up and glm::mat4 right)

## Functions and Global Variables
```cpp
static int SCREEN_WIDTH, SCREEN_HEIGHT; - The screen width and height. Do not alter this variables during the execution time.

static GLuint shaderStatic; - Pre made shader for static models render
static GLuint shaderSkinned; - Pre made shader for skinned models render

static float NEAR_PLANE; - Camera near plane, the minimum distance camera can render polygons
static float FAR_PLANE; - Camera far plane, the max distance camera can render polygons
static float AMBIENT_LIGHT_INTENSITY; - Ambient light intensity
static glm::vec3 AMBIENT_LIGHT_SKYCOLOR; - Ambient light sky color
static glm::vec3 AMBIENT_LIGHT_GROUNDCOLOR; - Ambient light ground color
static float SHADOW_VIEW_RADIUS; - Max distance from camera a casted shadow can be rendered

static Camera Camera; - Camera. You can access its variables and functions freely

static AudioSystem AudioSystem; - Audio System. You can modify the listener position, right and up matrices

static std::vector<Sound> AllSounds; - Every sound vector
static std::vector<Model*> AllModels; - Every model vector
static std::vector<Light*> AllLights; - Every light vector

static float lastFrame; - The last frame time
static float deltaTime; - Delta Time
static int FPS; - Current FPS
static float lastFPSTime; - Last FPS Time

static void CreateAllShadowMaps(); - Creates all shadow maps for all lights instantiated.
static void RenderAllShadowPasses(glm::mat4 view, glm::mat4 projection, glm::mat4 viewProj); - Render the casted shadows
static void NewWindow(int width, int height, const char* window_label); - Creates a window
static void Set3DSettings(const unsigned int _SHADOW_WIDTH, const unsigned int _SHADOW_HEIGHT, const unsigned int _SHADOW_CUBE_SIZE, const float _SHADOW_VIEW_RADIUS, const float _NEAR_PLANE, const float _FAR_PLANE); - Define the 3D settings of the world
static void SetCursorMode(int mode); - Defines the cursor mode. You can put in 'mode' these definitions: FISCIONX_CURSOR_NORMAL, FISCIONX_CURSOR_DISABLED, FISCIONX_CURSOR_CAPTURED and FISCIONX_CURSOR_HIDDEN
static void ClockTick(); - Calculates deltaTime and poll events
static void SortModels(); - Sort the models order to draw correctly blend meshes
static void Terminate(); - Terminates the window and closes everything. Also do the garbage collecting.
```