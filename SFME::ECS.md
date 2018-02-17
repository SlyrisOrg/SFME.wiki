Welcome to the page of the SFME::ECS module

## Modules contents
*   [EntityManager](#entity-manager)
*   [How works the System](#system-work)
*   [SystemManager](#system-manager)
*   [Examples](#examples)

A complete example can be found [here](#example)

Include hierarchy can be found [here](#include-hierarchy)

---

<a id="system-work"></a>
### How works the System

SFME have 3 differents kinds of systems:

* **PreUpdate**: These systems are the first to be updated in the game loop, they are generally used to retrieve user input, or manage network events for example.
* **LogicUpdate**: These systems are the second to be updated in the game loop, they are generally used for game logic such as movement or collisions for example.
* **PostUpdate**: These systems are the last to be updated in the game loop, they are generally used for rendering or interpolation for example.

The pseudo code will look like this :
```cpp
    while(running) {
            updateSystems(SystemType::PreUpdate);
            _timeStep.startFrame();
            while (_timeStep.isUpdateRequired()) {
                updateSystems(SystemType::LogicUpdate);
                _timeStep.performUpdate();
            }
            updateSystems(SystemType::PostUpdate);
    }
```
This game loop is based on the gafferon on games tutorial: [Fix your timestep](https://gafferongames.com/game-physics/fix-your-timestep).

---

<a id="system-manager"></a>
### [SystemManager](https://github.com/SlyrisOrg/SFME/blob/master/SFME/ecs/SFME/ecs/system_manager.hpp)

<img src="https://image.noelshack.com/fichiers/2018/07/4/1518724039-sytemmanagerclass.png" width="75%" height="75%" />


This class will manage the **systems** of the entity component system. You will be able to `add`, `remove`, `retrieve` or `delete` systems through it.

The class is **templated** on the entity manager and she is a [receiver](https://github.com/SlyrisOrg/SFME/wiki/SFME::Mediator#receiver).

#### Class Signature
```cpp
template <typename EntityManager>
class SystemManager final : public sfme::mediator::Receiver<SystemManager<EntityManager>>;
```
---
#### Constructor
```cpp
SystemManager(sfme::mediator::EventManager &evtMgr, EntityManager &ettMgr) noexcept;
```
##### Parameters
* **evtMgr** The [event manager](https://github.com/SlyrisOrg/SFME/wiki/SFME::Mediator#event-manager) will be provided to the system when it is created.
* **ettMgr** The entity manager will be provided to the system when it is created.

<a id="update-doc-anchor"></a>
#### Member function : update
```cpp
void update() noexcept;
```
##### Notes
This is the function that will update your **systems**.
Based on the logic of the different kinds of [SFME systems](#system-work), this function will take care of updating your systems in the right order. If you decide to mark a system, it will be automatically deleted at the next loop turn through this function. The function will also release the entities marked through the function of the entity manager: sweepEntities.

##### Click [here](#update-anchor) for jump to example. 

---

<a id="create-doc-anchor"></a>
#### Member function: createSystem
<img src="https://image.noelshack.com/fichiers/2018/07/4/1518723161-systemcreatesystem.png" width="60%" height="60%" />

```cpp
template <typename System, typename ...Args>
System &createSystem(Args &&...args) noexcept;
```
##### Template parameters
* **System** Represents the type of system you want to load.
* **Args** Represents the arguments possibly necessary to the creation of the system.

##### Return value
Returns a reference to the loaded System.

##### Note
If the **system** is already loaded, it will be returned to you.
The **EntityManager** and the **EventManager** will be sent implicitly to the creation of each system.

##### Click [here](#create-anchor) for jump to example.

---

<a id="ed-doc-anchor"></a>
#### Member function: enableSystem

```cpp
template <typename System>
bool enableSystem() noexcept
```
##### Template parameters
* **System** Represents the type of system you want to enable.

##### Return value
* **true** Will return true if the system was successfully enabled.
* **false** Will return false if the system was successfully disabled or the system does not exist.

##### Click [here](#ed-anchor) for jump to example.

---

#### Member function: disableSystem
```cpp
template <typename System>
bool disableSystem() noexcept
```

---

<a id="include-hierarchy"></a>
### Include Hierarchy
<img src="https://i.imgur.com/CP0IzC6.png" width="100%" height="100%" />

---

<a id="examples"></a>
### Examples

#### SystemManager
* [update](#update-anchor)
* [loadSystems/createSystem/loadPlugin/loadPlugins](#create-anchor)
* [enableSystem/disableSystem/enableSystems/disableSystems](#ed-anchor)

---

<a id="update-anchor"></a>
#### update. Click [here](https://github.com/SlyrisOrg/SFME/blob/master/example/ecs/ecs_system_update_system.cpp) for jump to the source code. Click [here](#update-doc-anchor) for jump back to the function documentation.
```cpp
#include <SFME/ecs/ecs.hpp>
#include "ecs_common_example.hpp"

int main()
{
    //! Managers
    sfme::mediator::EventManager evtMgr;
    sfme::example::EntityManager ettMgr;
    sfme::ecs::SystemManager<sfme::example::EntityManager> systemMgr{evtMgr, ettMgr};

    //! System Loading
    systemMgr.loadSystems<sfme::example::system::PostUpdate,
        sfme::example::system::PreUpdate,
        sfme::example::system::Logic>();

    //! Game Loop
    for (int i = 0; i < 50000; ++i) {
        systemMgr.update();
    }
    return 0;
}
```

---

<a id="create-anchor"></a>
#### loadPlugin/loadPlugins/createSystem/loadSystems. Click [here](https://github.com/SlyrisOrg/SFME/blob/master/example/ecs/ecs_system_create_system.cpp) for jump to the source code. Click [here](#create-doc-anchor) for jump back to the function documentation.

```cpp
#include "ecs_common_example.hpp"

namespace fs = std::experimental::filesystem;

int main()
{
    sfme::mediator::EventManager evtMgr;
    sfme::example::EntityManager ettMgr;
    sfme::ecs::SystemManager<sfme::example::EntityManager> systemMgr{evtMgr, ettMgr,
                                                                     fs::current_path() / "example/systems"};

    //! Simple system creation
    systemMgr.createSystem<sfme::example::system::Logic>();

    //! Simple system creation with user data.
    systemMgr.createSystem<sfme::example::system::WithUserData>(1, 2);

    //! Multiple systems creation
    systemMgr.loadSystems<sfme::example::system::PostUpdate, sfme::example::system::PreUpdate>();

    //! Simple plugged system creation
    systemMgr.loadPlugin("sfme_ecs_foo_plugin_example");

    //! Multiple plugged system creation
    systemMgr.loadPlugins();
    return 0;
}
```
Expected output:
```
1 2
sfme::example::plugins::FooSystem::createSystem
1518859634113 [system_manager] debug: sfme_ecs_foo_plugin_example has been successfully loaded.
sfme::example::plugins::BarSystem::createSystem
1518859634124 [system_manager] debug: sfme_ecs_bar_plugin_example.dll has been successfully loaded.
sfme::example::plugins::FooSystem::createSystem
1518859634135 [system_manager] info: sfme_ecs_foo_plugin_example.dll system already loaded
```

---

<a id="ed-anchor"></a>
#### enableSystem/disableSystem/enableSystems/disableSystems. Click [here](https://github.com/SlyrisOrg/SFME/blob/master/example/ecs/ecs_system_enable_disable_system.cpp) for jump to the source code. Click [here](#ed-doc-anchor) for jump back to the function documentation.

```cpp
#include "ecs_common_example.hpp"

int main()
{
    sfme::mediator::EventManager evtMgr;
    sfme::example::EntityManager ettMgr;
    sfme::ecs::SystemManager<sfme::example::EntityManager> systemMgr{evtMgr, ettMgr};

    systemMgr.loadSystems<sfme::example::system::PostUpdate, sfme::example::system::Logic,
        sfme::example::system::PreUpdate>();
    systemMgr.update();
    systemMgr.disableSystem<sfme::example::system::PreUpdate>();
    systemMgr.update();
    systemMgr.enableSystem<sfme::example::system::PreUpdate>();
    systemMgr.update();
    systemMgr.disableSystems<sfme::example::system::PreUpdate, sfme::example::system::PostUpdate>();
    systemMgr.update();
    systemMgr.enableSystems<sfme::example::system::PreUpdate, sfme::example::system::PostUpdate>();
    systemMgr.update();
    return 0;
}
```
Expected output:

```
virtual void sfme::example::system::PreUpdate::update()
virtual void sfme::example::system::PostUpdate::update()
1518859548747 [system_manager] debug: PreUpdate has been disabled
virtual void sfme::example::system::PostUpdate::update()
1518859548748 [system_manager] debug: PreUpdate has been enabled
virtual void sfme::example::system::PreUpdate::update()
virtual void sfme::example::system::PostUpdate::update()
1518859548748 [system_manager] debug: PreUpdate has been disabled
1518859548748 [system_manager] debug: PostUpdate has been disabled
1518859548748 [system_manager] debug: PreUpdate has been enabled
1518859548748 [system_manager] debug: PostUpdate has been enabled
virtual void sfme::example::system::PreUpdate::update()
virtual void sfme::example::system::PostUpdate::update()
```
