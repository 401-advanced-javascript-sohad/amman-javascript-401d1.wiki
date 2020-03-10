
#  Redux - Additional Topics

* Simple
Includes utilities to simplify common use cases like store setup, creating reducers, immutable update logic, and more.

* Opinionated
Provides good defaults for store setup out of the box, and includes the most commonly used Redux addons built-in.

* Powerful
Takes inspiration from libraries like Immer and Autodux to let you write "mutative" immutable update logic, and even create entire "slices" of state automatically

* Effective
Lets you focus on the core logic your app needs, so you can do more work with less code




# What is MobX?

MobX is a battle tested library that makes state management simple and scalable by transparently applying functional reactive programming (TFRP). The philosophy behind MobX is very simple: Anything that can be derived from the application state, should be derived. Automatically


# How does MobX react work?

* MobX reacts to any existing observable property that is read during the execution of a tracked function.
* MobX tracks property access, not values.
* Examples.
* MobX only tracks synchronously accessed data.
* MobX only tracks data accessed for observer components if they are directly 



# How do you add a react to MobX?


This will require ejecting; if you'd rather not eject, you can use MobX's new decorators without decorator syntax as well.
* First, add mobx and mobx-react to your project.
* Then, create a directory where you can add your stores. 
* Now, create your first store.
* Connect your store to React. 
* Connect your components to MobX.