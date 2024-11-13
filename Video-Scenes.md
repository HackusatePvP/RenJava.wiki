# Video Scenes
Video scenes is the first animation implementation for the framework. They allow you to add pre-rendered animations in form of a scene. With the current state of JavaFX and even Java these have severe limitations.

## Terminology
Encoders: Encoders are the file format for media. Some media may have the same file extension but use techniques to play. H.264 and H.265 have the same file extension '.mp4' but H.265 is an updated version of H.264.

All media here are in the form of video files.

## Limitations
Video scenes can only support a couple encoders which are outdated. To make things worse, different operating systems support different encoders. 

Supported Encoders
* H.264 (AVC)
* H.265 (NEVC)
* VP6

The more supported encoder is H.264 but is outdated by the more commonly used HEVC. The issue with HEVC is it's not supported by Windows by default. I will be looking into other video libraries for better solutions. For now use H.264 and if you have media that is in a different format you can re-encode it using programs. ShutterEncoder is the one I use.