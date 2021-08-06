# Scene

Scene is a base class that all other scenes must inherit from. In general, scenes can be thought of as levels, menus, or rooms in your game. When you are creating one of these for your game you should create a class that inherits from Scene. Then you must override the update and draw functions present in the Scene base class. Here's what your header file might look like.

```
class MyScene : public Scene {
public:
	MyScene();
	~MyScene();

	void update(sf::Time dt);
	void draw(sf::RenderWindow& window);
};
```

## Update

Update is a base class function that you must override. This function will be called each time we travel through the game loop by the System class. Its argument, dt, is an SFML time object that provides the amount of time that has occurred since the last time we entered this function. You can use this to adjust movement calculations so that movement is not dependent on framerate. In most cases this just requires you to multiply any calculations by dt.asSeconds(). In this example, I've added a simple ship and view to MyScene. In my update function, I call the ship's update function and pass it dt, and then update the view's position to follow the ship. 
```
void MyScene::update(sf::Time dt) {
	ship.update(dt);
	view.setCenter(ship.getPosition());
}
```

## Draw

Draw is a base class function that you must override. This function will be called each time we travel through the game loop, and is responsible for drawing any objects that you want visible during this frame to the window, which is passed in. In most cases this will simply involve calling the draw function on any objects that are a part of your scene.

## When collisions have been implemented, this section will hopefully be updated

