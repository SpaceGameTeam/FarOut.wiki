
# System

The system is the heart of FarOut. It manages the app window, as well as all Scenes. It is in charge of running the game loop and calling update and draw functions for active scenes. It includes functionality for you to add your created scenes to the game and change between active scenes.

# Scene

The Scene class is a base class from which all of your created scenes must inherit. The classes that inherit from Scene must override its update and draw functions.

# GameObject and ColliderObject

These two classes can be used to represent objects within a Scene. If you wish for a created object to feature collisions, you should inherit from ColliderObject when creating your class, and then add that object to the list of objects checked for collisions in the Scene. Otherwise you can use GameObject, or your own class.
