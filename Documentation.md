There is nothing like a 'documentation'. The code itself is self explanatory but nonetheless, below is the gist.

## Table of contents
- [Architecture](#architecture)
- [Config files](#configuration-files-)
- [Hello world](#hello-world)
- [File architecture](#file-architecture)
- [Writing your own components](#writing-your-own-components)
    - [Setup your own serializer](#setup-your-own-serializer)
    - [Compose your scene](#composing-a-scene)
- [Useful links](#-useful-links)

## Architecture

The overall system is managed by various **Manager** composed by the **Application**

The architecture is divided in several parts :

- **Application** orcherstrating the entire application
- **ECS** managing _entity, component and system_ related part
- **Serializer** responsible of deserialization and serialization of the program state (configuration, scenes, ...)
- Managers :
  - **EventManager** polled by the **Application** each frame and manage event queue, callbacks, ...
  - **ResourceManager** manages resources that can be shared across the entire program i.e between systems and scripts
  - **SceneManager** manages scene update and scene rendering

## Configuration files :

Configuration files are written in _YAML_. We have :

**Application configuration describing the application overall**

```YAML
# app.cfg

Title: My application
Size: [800, 600]
Flags: [resizable, centered]
FPS: 60
Scenes:
  - main
```

**Scene configuration**

Scene files can be edited at run time enabling hot reloading for your application.

```YAML
# main.scn

Name: main
Systems:
  - PhysicSystem
Entities:
  - TagComponent:
      Tag: main camera
    CameraComponent:
      BackgroundColor: [22, 22, 30, 255]
  - TagComponent:
      Tag: sprite
    TransformComponent:
      Position: [0, 0]
    SpriteComponent:
      Texture: spritesheet.png
      FramesNumber: [11, 1]
      Frame: 0
    SpriteRendererComponent:
    FollowMouseBehavior:
```

### Intellisense and IDE integration

You can install **YAML** extension by RedHat in _VSCode_. Schemas for the described files above can be found [here](https://github.com/acf-patrick/entix-files-schema).

## Hello world

> That's all theory but how to setup something that can be run ?

Well there has to be an entry point. Should have started there but here is our `hello world`

```C++
#include <core.h>

using namespace entix::core;

class CustomHook : public ApplicationHook {
    EventListner _eventListener;

    void startup() override {
        _eventListener.listen(Input::Event::QUIT,
                              [] { Application::Quit(); });
    }
};

int main(int argc, char *argv[]) {
    Application::setup<CustomHook>();
    return entix::main(argc, argv);
}
```
> WTF is going on ? 

Our `CustomHook` does exactly what you think it should do. We can inject a behavior at startup and cleanup through the `ApplicationHook` interface and register it with the `Application` class.
```C++
Application::setup<CustomHook>();
```
 You are not supposed to instantiate neither of those classes by yourself, hopefully we have attribute and method scopes in C++.
And finally we are calling the `main` function provided by the framework, thus spawning our application.


Now let's talk about the content of our "hook". An `EventListener` is, as you may have guessed, an event listener 🤯 Its main method `EventListener::listen` take a string as a parameter, which is flexible so you can pass your own event tag, and a function that will be called when the given event (defined by the tag) is polled.
There are predefined events inside `entix::core::Input::Event::`, reserved and used by the system.

> How to build that thing ? 

First of all, you should have used the [template](https://github.com/acf-patrick/entix-template/). Compiling and running is easy-peasy lemon squeezy 🍋

```bash
mkdir -p build && cd build
cmake ..
cmake --build . 
```

## File architecture
You should organize your code according to the [template](https://github.com/acf-patrick/entix-template). Otherwise you have to specify in the CMake script where do you want to put your assets.
```
project folder
├── external
├── assets
|   ├── scenes
│   │   └─ main.scn
|   └── app.cfg
└── src
    └── main.cpp
```

## Writing your own components
Let us just draw a square at the center of the screen. We will need the actual data representing the square and a script that will render our square.

As long as you keep your source files into the `src` folder, everything should be compiling just fine. You can edit the CMake script for your own need if you want to organize your files otherwise.

```C++
// src/square.h

#ifndef SQUARE_H
#define SQUARE_H

#include <SDL.h>

struct Square {
    int side;
    SDL_Color color;
};

#endif // SQAURE_H
```
There we have our square. Now we need to specify how a square is drawn. For that we will need a [script](https://github.com/acf-patrick/Entix/blob/dev/src/ecs/components.h). `entix::ecs::Script` is like the `MonoBehavior` interface in Unity. It provides several hooks and the one that we need is the `Render` method called when each rendering is performed.

```C++
// src/square_renderer.h

#ifndef SQUARE_RENDERER_H
#define SQUARE_RENDERER_H

#include <core.h>
#include "./square.h"

class SquareRenderer : public entix::ecs::Script {
    Square _square;

    void onAttach() override {
        _square = get<Square>();
    }

    void Render() override {
        entix::core::RenderManager::Get()->submit([&](SDL_Renderer* renderer) {
            SDL_SetRenderDrawColor(renderer, _square.color.r, _square.color.g, _square.color.b, _square.color.a);

            const auto& position = get<entix::ecs::component::Transform>().position;

            SDL_Rect rect = {
                .x = (int)position.x,
                .y = (int)position.y,
                .w = _square.side;
                .h = _square.side;
            };
            SDL_RenderFillRect(renderer, &rect);
        });
    }
};

#endif // SQUARE_RENDERER_H
```

> ⚠️ Be aware of how lifetime works in C++ before capturing anything into the lambda function.

The framework does not enforce any naming convention for your files but it is recommended to use snake_case.

> What is happening inside the `Render` method ? 

- Since our square data won't change over time, we are caching that value into an attribute when attaching our script to its entity `onAttach`
- We are supplying a render function to the `RenderManager` that will be polled every frame. 

Now we need to make sure that the whole system is aware of those types we have created.

### Setup your own serializer

`Serializer` is the base class for serialization and deserialization which provides several methods for serializing/deserializing scenes and entity. We only to attach `Square` and `SquareRenderer` when we encounter those strings into the yaml content.

We are using [yaml-cpp](https://github.com/jbeder/yaml-cpp) for yaml IO. The library is pretty lightweight and easy to use. 

```C++
// src/custom_serializer.h

#ifndef CUSTOM_SERIALIZER_H
#define CUSTOM_SERIALIZER_H

#include <core.h>

class CustomSerializer : public entix::core::Serializer {
    void deserializeEntity(YAML::Node& node, entix::ecs::Entity& entity) override {
        // ⚠️ Dont't forget to call base implementation
        entix::core::Serializer::deserializeEntity(node, entity);

        if (node["Square"]) {
            Square square = {
                .side = node["Square"]["Side"].as<int>(),
                .color = node["Square"]["Color"].as<SDL_Color>();
            };

            entity.attach<Square>(square);
        }

        if (node["SquareRenderer"])
            entity.attach<SquareRenderer>();
    }
};

#endif // CUSTOM_SERIALIZER_H
```

Another way to create the square is by defining a constructor taking directly the required initialization data as arguments, just for convinience. Something like :

```C++
// ...

struct Square {
    int side;
    SDL_Color color;

    Square(int side, const SDL_Color& color)
        : side(side), color(color) {}
};
```
then 
```C++
// ...

if (auto square = node["Square"]; square) {
    entity.attach<Square>(square["Side"].as<int>(), square["Color"].as<SDL_Color>);
}
```

`yaml-cpp` does not know anything about custom types or SDL types like `SDL_Color`. If you want to serialize directly your type you need to implement `operator<<` with `YAML::Emitter` and your type ; and for deserialization you will need to write a specialization for the `YAML::convert` trait.

For the sake of example, below is the implementation for `SDL_Color` :
```C++
template <>
struct convert<SDL_Color> {
    static Node encode(const SDL_Color& rhs) {
        Node node;
        node.push_back(rhs.r);
        node.push_back(rhs.g);
        node.push_back(rhs.b);
        node.push_back(rhs.a);
        return node;
    }

    static bool decode(const Node& node, SDL_Color& rhs) {
        if (!node.IsSequence() or node.size() != 4) return false;

        rhs.r = node[0].as<Uint8>();
        rhs.g = node[1].as<Uint8>();
        rhs.b = node[2].as<Uint8>();
        rhs.a = node[3].as<Uint8>();

        return true;
    }
};


YAML::Emitter &operator<<(YAML::Emitter &out, const SDL_Color &color) {
    out << YAML::Flow;
    out << YAML::BeginSeq;
    out << (int)color.r << (int)color.g << (int)color.b << (int)color.a;
    out << YAML::EndSeq;
    return out;
}
```

With those specializations set, we can simply write :
```C++
YAML::Node node = YAML::Load("[255, 255, 255, 255]");
SDL_Color color = node.as<SDL_Color>();

color.g = 0x10;

YAML::Emitter emitter;
emitter << color;
```

> With our building blocks defined, we can now write our scene.

### Composing a scene
Name your scene file as the name of the scene itself but in snake case.
```yaml
# main.scn

Name: main
Entities:
    - Square:
        Color: [255, 0, 0, 255] # RED
        Side: 100
    - SquareRenderer:
    - TransformComponent:
        Position:
            - WINDOW_WIDTH/2 - 50
            - WINDOW_HEIGHT/2 - 50
```

and then we refer to our scene inside our application :
```yaml
# app.cfg

Title: My application
Size: [800, 600]
Flags: [resizable, centered]
FPS: 60
Scenes:
  - main
```

For `TransformComponent.Position`, you can refer to normalized coordinates and window size itself using the function `normalizedWindowCoords` or constants `WINDOW_WIDTH` and `WINDOW_HEIGHT`

### 💡 Useful links
- Check out the [examples](https://github.com/acf-patrick/entix-examples) for in depth use-cases 
- Setup your project using this [template](https://github.com/acf-patrick/entix-template)

#### 📑 TODO
- Querying entities
- Using systems :
    - Using `PhysicSystem`
    - Writing custom systems
- Using tasks:
    - Writing custom tasks :
        - sequential
        - asynchronous
    - Deserializing a task
- Using camera while rendering
- Rendering video out of a scene