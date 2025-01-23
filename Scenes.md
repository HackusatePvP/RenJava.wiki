# Scenes
Scenes are frames in a visual novel game. They typically contain a background image and character dialogue. In RenJava there are several types of scenes such as; 
- AnimationScene - Contains a video instead of an image which plays in the background.
- AutoPlayScene  - Automatically displays and runs the next scene after a set duration.
- ImageScene - Your standard visual novel scene. Background image and a textbox, both of which are optional.
- InteractableScene - A little more complex of a scene, does not automatically end.
- ChoiceScene - Contains choices for the player to select.
- InputScene. Contains an input field.

## RenScene and Story
In order to use and display the scenes you will have to create a story first. The `init()` function is then used to add scenes the story. I like to view stories as chapter and character events. Stories handle and map scenes to display and run them in the proper order. You will also have to map the story to the framework.

```java
public class MyStory extends Story {
    
    public MyStory(String id) {
        super(id);
    }
    
    @Override
    public void init() {
        // Inside this function you need to add your scenes to the story.
        this.addScene(RenScene scene);
   
    }
}
```

To register and map the story to the framework, simply create an object instance of the class.
```java
public class MyRenJavaClass extends RenJava {
    ...
    @Override
    public void createStory() {
        new MyStory("my-story");
    }
}
```

### RenScene API
There are also generic scene functions which can be used to control how the scene plays.
```java
    /**
     * Creates an event handler to execute when a scene starts.
     * @param sceneInterface Code to execute.
     * @return The modified RenScene.
     */
    public RenScene onStart(SceneStartInterface sceneInterface) {
        this.startInterface = sceneInterface;
        return this;
    }

    /**
     * Create an event handler to execute when a scene ends.
     * @param endInterface Code to execute.
     * @return The modified RenScene.
     */
    public RenScene onEnd(SceneEndInterface endInterface) {
        this.endInterface = endInterface;
        return this;
    }

    /**
     * Create an event handler to execute when a menu is built not rendered.
     * @param buildInterface Code to execute.
     * @return The modified RenScene.
     */
    public RenScene onBuild(SceneBuildInterface buildInterface) {
        this.buildInterface = buildInterface;
        return this;
    }
```

Here is some examples of how you can use these functions.
```java
ImageScene scene = new ImageScene("1", nar, "After some struggle and rolling out of the bed. I make my way into the town.");
scene.onEnd(event -> {
    // Prevents the engine from advancing to the next scene.
    event.setAutoPlayNextScene(false);

    // Start next story.
    RenJava.getInstance().getPlayer().startStory("next-story");
});
scene.onStart(event -> {
    // Start music to set the mood for the scene. Sometimes it is best to set music for when the story starts.
    RenJava.getInstance().getTracks().play("happymusic.mp3", true);
});
```


## ImageScene
Like said previously, the image scene is your standard VN scene. It contains an image and character dialogue. Note, both the image and dialogue can have null values.

![image](https://github.com/HackusatePvP/RenJava/assets/17661627/94bdcb79-e4a4-487b-a77d-936330a5e627)

## Creating an ImageScene
Below is the current API documentation which explains some of the parameters needed to create an ImageScene. All RenScene's need to be in a story to be properly rendered and handled by the engine.

```java
/**
* Creates an ImageScene object representing an image scene in the RenJava framework.
* An image scene is used to display an image and text associated with a character.
* Image scenes are typically used to present visuals and dialogue during gameplay or narrative progression.
*
* @param id        The ID used to identify the scene.
* @param character The character who is talking. Pass null if no character is talking in the scene.
* @param dialogue  The dialogue of the character. Pass null or an empty string if no one is talking.
* @param backgroundImage    The background image loader for the scene.
*/
public ImageScene(String id, @Nullable Character character, String dialogue, @Nullable ImageOverlay backgroundImage) {}
```

Some of the parameters can be handled to accept null. Character and ImageOverlay can be null.
```java
public void init() {
  // The Character parameter is null which means the textbox nor the dialogue will be rendered.
  addScene(new ImageScene("1", null, "Dialogue", new ImageOverlay("image.png")));

  // The image is null which will result in a black box being rendered instead.
  addScene(new ImageScene("2", character, "Dialogue", null));

  // The image was not specified so the engine will use the previous valid image.
  addScene(new ImageScene("1", null, "Dialogue"));
}
```

## Auto-Play Scene
UNDER CONSTRUCTION! ALL SCENES AND DOCUMENTATION WILL BE ADDED HERE SOON.