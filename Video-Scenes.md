# Video Scenes
Video scenes is the first animation implementation for the framework. They allow you to add pre-rendered animations in form of a scene. With the current state of JavaFX and even Java these have severe limitations.

For a general overview of how scenes and stories work please go to this wiki [page](https://github.com/HackusatePvP/RenJava/wiki/Scenes).

### Terminology
Encoders: Encoders are the file format for media. Some media may have the same file extension but use different techniques to play. H.264 and H.265 have the same file extension '.mp4' but H.265 is an updated version of H.264.

All media here are in the form of video files.

## Limitations
Video scenes can only support a couple encoders which are outdated. To make things worse, different operating systems support different encoders. 

Supported Encoders
* H.264 (AVC)
* H.265 (NEVC)
* VP6

The more supported encoder is H.264 but is outdated by the more commonly used HEVC. The issue with HEVC is it's not supported by Windows by default. I will be looking into other video libraries for better solutions. For now use H.264 and if you have media that is in a different format you can re-encode it using programs. ShutterEncoder is the one I use.

## Creating a Video Scene
Creating a video scene is the same to most other scenes.
```java
public void init() {
  VideoScene scene = new VideoScene("id", "path/to/media.mp4", loop, fitToContainer);
  // The 'path to media' works the same way as images. All media must be inside of the 'media' directory.
  // If you want to the scene to loop pass true for the first boolean.
  // 'fitToContainer' makes the video scale to the window size. Useful if the video does not match the resolution of the game.
  VideoScene scene = new VideoScene("1", "vid.mp4", true, true);
  
  // Video scenes can also have dialogue.
  scene.setDialogue("This is dialogue inside of a video scene.");
  scene.setCharacter(character); // You need a character or the dialogue won't render.

  addScene(scene);
}
```

### Path
All media should be placed inside of the 'media' directory. You can create subfolders for better organization. For example, lets say you made an intro video, you can put this inside of `intro/intro.mp4'.
```
game
└───media
    └───intro
        │   intro.mp4
        │   ...
```

### Fit to Container
If passed to true, the video will be set to the window size. This is only useful if the video has a different resolution to the games resolution.

