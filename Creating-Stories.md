# Story
Story is a object that contains a sequence of events aka scenes. There are multiple types of scenes such as image, animations, and interactable scenes. A story just orders all of these scenes into one object.

## Creating a story
RenJava comes with a function called `createStory()` inside this function is where you create your game in order from start to finish. You can use object orientated programming to better organize this so your whole game isn't coded inside one function class. First you need to create a class that extends Story and then intialize the class inside the main function `createStory()`
```java
public class ExampleStory extends Story {
    public ExampleStory(String id) {
        super(id);
    }
}
```
The id of the story is very important especially when coding events and choices later down the road. The id should be simple and easy to remember but each story must have a unique id. 
```java
@Override
public void createStory() {
    ExampleStory story = new ExampleStory("example"); // From this point forward you cannot make another story with the name "example".
}
```
Next we can add scenes to the story. (Note you will not have these assets and you will have to replace images I use with ones of your own.). You can also define characters variables that were created earlier in the `createBaseData()` function. In the example below we will create a simple image scene that contains a character and their dialogue, this is the most common type of scene is visual novels. 
```java
// Define character(s). You can define all characters here as long as they were created above.
MainCharacter mc = new ExampleMainCharacter("ren", "Ren", Color.PINK);
ExampleStory story = new ExampleStory("example"); // From this point forward you cannot make another story with the name "example".
ImageScene scene = new ImageScene("example-scene-1", mc, "Hell my name is Ren.", new ImageLoader("story/intro/background1.png"));
```
In the image scene we are introduced to a new object called `ImageLoader`. Image loader will load any image inside of the `images` directory inside the `game` folder. 
![image](https://github.com/HackusatePvP/RenJava/assets/17661627/fa82c3be-f6f2-40c3-8a02-2b04406d6efa)

You can also make sub directories inside the images folder. 

![image](https://github.com/HackusatePvP/RenJava/assets/17661627/226cc203-4fb3-4982-b9c1-3be9118ba904)

Image loader is a very important util and one that you will use frequently. Next you need to add the scene to the story, keep in mind the story will be ordered by insertion.
```java
story.addScene(scene);
```
Let's take a look at how ordering works for the visual learners.
```java
MainCharacter mc = new ExampleMainCharacter("ren", "Ren", Color.PINK);
ExampleStory story = new ExampleStory("example"); // From this point forward you cannot make another story with the name "example".
ImageScene scene1 = new ImageScene("example-scene-1", mc, "This is the first scene as it was added to the story first.", new ImageLoader("story/intro/background1.png"));
story.addScene(scene1); // Adds the first scene
ImageScene scene2 = new ImageScene("example-scene-2", mc, "This is the second scene because it was added to the story after the first scene.", new ImageLoader("story/intro/background1.png"));
story.addScene(scene2); // Adds the second scene
ImageScene scene3 = new ImageScene("example-scene-3", mc, "This is the last scene as it was the last scene to be added to the story", new ImageLoader("story/intro/background1.png"));
story.addScene(scene3); // Adds the last scene.
```
Make sense? Well hopefully as its a very important concept to understand.

## Story routes
This is the most tricky part of stories. RenJava doesn't handle from story to story automatically and you will have to dictate what route your players will take. RenJava provides story events to make it easier to control.
```java
// Lets assume we have the original story setup from above (not the ordered scene part).
story.onEnd(event -> {
    // This is called when the player moves on from the last scene of the story. When the player does this the Story comes to an end and you will either have to end your game or bring them to a new story.
});
```
For this example lets say we have two stories IntroStory and ChapterOneStory. When the player ends the intro we advance them to chapter 1.
```java
introStory.onEnd(event -> {
    chapterOneStory.start(); // Starts the chapter 1 story.
});
```
There is way more you can do with these events such as achievements quest completions and so on. The main goal of RenJava is not to limit you on what you can do, think big. There is a few more story events you can call the next bug one being the `onStart()`.
```java
chapterOneStory.onStart(event -> {
    // Called when the chapter one story's first scene is displayed. 
});
```
