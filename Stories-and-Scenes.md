# Intro
Scenes are a frame within a visual novel. They typically contain a background image, character image, and some dialogue. All scenes are map to a Story which manages how the scenes are displayed.

## Stories
To create a story you must create a class which extends story.
```java
public class IntroStory extends Story {

    public IntroStory(String id) {
        super(id);
    }

    @Override
    public void init() {
    }
}
```

The inti method is not the render function for the story. It can be easy to confuse how this method works. But essentially before a story can be rendered the engine must know what the story contains. The init object is incapable of inserting logic when rendering the scenes. Use the event system or `displayScene()` function to handle logic.

To add scenes to the story you must call the `addScene()` function inside the init. Scenes are map by insertion aka, first come are first served. 
```java
Character nar = HeroAdventure.getInstance().getCharacter("nar");
addScene(new ImageScene("1", nar, "It's time to wake up again.", new ImageOverlay("stories/intro/introbg.png")));
```

## Image Scene
Image scenes are the majority of visual novels. They can consist a background image and dialogue. They are flexable as to what they display, you can render a black screen by passing null to the imageOverlay parameter. You can also pass null to character which will skip rendering the textbox entirely.

All scenes have transitions but with limited capabilities at the moment.

## AutoPlay Scene
These scenes will automatically start the next after a certain period of time. They work just like image scenes.

## Choice Scene
Under construction. (This wiki is not done as the project itself is in early development. If you need assistant please make an issue and I will do my best to help.)