  [![](https://media.forgecdn.net/attachments/description/null/description_b25c8ebb-622b-44bc-84fd-23e0eed853f4.png)](https://www.youtube.com/@henderson_590)  [![](https://media.forgecdn.net/attachments/description/null/description_cdb59f6c-528c-425a-ba05-9ba5f4427d37.png)](https://discord.com/invite/zkJNJET6p4)  [![](https://media.forgecdn.net/attachments/description/null/description_01f590ca-2954-477a-85e1-213dedd64081.png)](https://www.curseforge.com/members/henderson_590/projects)

***

![image](https://media.forgecdn.net/attachments/description/null/description_38c35150-f063-4b92-8b5a-5d96b0ca1011.png)

# **Immersive Bowling Animation Packs is a mod that lets players create and upload their own custom celebration animations for Immersive Bowling.**

### When creating an animation pack, it needs to follow specific guidelines to ensure it renders correctly in Minecraft and can be used. A simple creator guide for making custom packs is below.

 

### **It's a lot, so be prepared to read! I will make an in-depth tutorial explaining everything in more detail soon; please be patient, I am a one-man band!**

***

# **Immersive Bowling - Animation Packs Creator Guide:** undefined

## **_How to make your own celebration animations, install them, and share them with the community._**

1.  **_What you're making:_** _An animation pack is a folder of PNG images. Each animation is a PNG sequence: frame 1, frame 2, frame 3, and so on, like the pages of a flipbook. When you bowl, the mod plays the animation on the lane screens. You can make animations in almost any software, export them as numbered PNG files, add one small text file that describes the pack, and drop it into the game. No coding or editing of the mod is needed. A pack can contain up to 24 animations; for example, a different one for strikes, spares, splits, and gutter balls._
2.  **_The 5-minute quick start:_** _Create a folder with the title of your animation pack. Inside it, create another folder called animations, and inside that, a folder with the title of your animation._
3.  _Put your numbered PNG frames in the folder named after your animation. (frame\_001.png, frame\_002.png, …)._
4.  _Create a text file called_ **_pack.json_** _in the root folder of your pack with this content:_ 
    
    ```
    { 
        "format": 1,
        "name": "Animation Pack Template",
        "author": "Your Name",
        "description": "A template for creating animation packs.",
        "version": "1.0.0"
    }
    ```

    | key | meaning | default |
    |---|---|---|
    | `fps` | frames per second (1-60) | 12 |
    | `loop` | repeat, or hold the last frame | true |
    | `duration` | how long it shows, in ticks (20 = 1 s) | 90 |
    | `label` | also draw the text label (STRIKE! etc.) | true |
    | `weight` | chance when several animations match equally (1-10) | 1 |
    | `priority` | higher beats lower among matching animations | 0 |
    | `when.events` | `none gutter split spare strike turkey perfect`; leave out for "any roll" | any |
    | `pins_knocked` / `pins_left` / `ball` | only when the roll is in this range | any |
    
5.  _Zip all of the files in your root folder,_ **_(DO NOT USE 7-Zip or any other zipping software to create your ZIP folder. Use only the integrated ZIP feature in the Windows File Explorer! Using any other software will not encode the ZIP file correctly for the mod and will not load in the mod),_** _or leave it as a folder if you want to go with the advanced version. (Check the video in the mod description or watch the video posted on my YouTube channel for more information)_
6.  _In Minecraft, press K (or use the Animation Packs button above the Bowling Terminal), then drag the zip or folder onto the window._
7.  _Press "Use" next to your pack, go bowl, and test out your pack. Your finished folder looks like this: pack\_name/ pack.json, icon.png (optional thumbnail), animations/ animation\_name/ animation.json (optional settings), frame\_001.png frame\_002.png, etc. spare/ frame\_001.png, etc._

 

### **_A complete working example (neon\_demo\_pack) and more detailed guide is available via the MediaFire link found here: [Immersive Bowling Animation Pack - Creator Guide](https://www.mediafire.com/folder/6w1vxd45e2xed/Immersive_Bowling_Animation_Pack_-_Creator_Guide)
. Copy it and swap in your own frames to follow along with me in the video and learn faster._**

***

# **_Specifications:_**

**_Size and limits:_** _These limits keep packs small, fast to download, and easy on players' graphics cards. The game and the Community server both enforce them._ **_Limit Frame size:_** _8x8 to 320x160 pixels._

**_Frames per animation:_** _1 to 120_

**_Animations per pack:_** _1 to 24_

**_Size of one frame file:_** _1 MB_

**_Total pixels in a pack:_** _16 million (width x height x frames, added up over all animations)_

**_Zip size (needed to share in the Community Tab):_** _8 MB_

**_Animation folder names:_** _Lowercase letters, digits, \_ and -, up to 32 characters_

**_Pack name:_** _2 to 40 characters_

**_Description:_** _Up to 200 characters_

**_Every frame inside one animation must be exactly the same size._** _Different animations in the same pack can use different sizes._

**_Which resolution should I use?_** _The lane screens are wide, roughly 2:1. Frames are drawn at the screen's aspect ratio, so a frame with a very different shape may look stretched or leave empty space. Test it in game._

**_Look Good sizes:_**

*   _Chunky pixel art: 64x32, 96x48, 128x64_
*   _Detailed / hand-drawn / 3D: 192x96 or 256x128 (a great balance)_
*   _Maximum detail: 320x160 (use fewer frames)._

_The game shows pictures with crisp, sharp pixels and does not smooth them. That is perfect for pixel art. For painted or 3D art, export at the final size from your software instead of making a huge image and hoping it shrinks nicely. Very thin lines and tiny text can look jagged when scaled._

**_Counting your pixels:_** _Multiply width x height x number of frames for each animation, then add them up. It must stay under 16,000,000._

**_Animation Pixels:_** _192x96, 24 frames: 442,368; 256x128, 48 frames: 1,572,864; 320x160, 120 frames: 6,144,000. So a pack of 8 animations at 256x128 with 48 frames each is about 12.6 million pixels, which is fine. Two maximum-size animations would already use most of the budget. In memory, each pixel costs 4 bytes while the pack is active, so a pack at the limit uses about 64 MB of graphics memory. Smaller is friendlier to players with older computers._

**_Staying under 8 MB:_** _Only the 8 MB zip limit matters if you want to share on the Community tab. If you go over:_

*   _Use fewer frames and a lower fps (12-16 fps looks smooth for most animations)._
*   _Use a smaller frame size._
*   _Reduce the number of colors (indexed or palette PNGs are much smaller), especially for pixel art._
*   _Run your frames through a PNG optimizer such as oxipng or TinyPNG._ 
*   _Skip frames where nothing changes, and hold them with a slower FPS or a longer duration instead._ 

***

**_Making the frames:_**

_You need a PNG sequence with transparency (RGBA). Transparent areas show the screen behind your animation, so a glowing effect or a floating logo works well. Name frames with matching numbers, ideally zero-padded: frame\_001.png, frame\_002.png, and so on. The game sorts numbers correctly (frame\_2 comes before frame\_10), but padding is the safest habit. Only .png files in the animation folder are used. Use only letters, digits,_ \-, and . in file names.

**_Blender:_** 

1.  _In Render Properties, Film, turn on Transparent._ 
2.  _In Output Properties, set File Format to PNG and Color to RGBA._ 
3.  _Set the output path to your animation folder, for example, my\_pack/animations/strike/frame_.
4.  Set the resolution (for example 192x96, at 100%) and the frame range, then choose Render, Render Animation.

 

**After Effects:**

1.  Make a composition at the final size (for example, 192x96).
2.  Add it to the Render Queue, then click Output Module.
3.  Set Format to PNG Sequence and Channels to RGB + Alpha.
4.  Name the output frame\_\[#####\].png style, or rename afterward. Render.

 

**Aseprite:**

1.  Draw on a transparent canvas using the timeline. Use File> Save As and choose a PNG file name. Aseprite offers to save every frame as a separate numbered file. Rename them to frame\_001.png, frame\_002.png, and so on if needed.

 

**Krita:**

1.  Use Animation, Render Animation, choose Image Sequence, set the file type to PNG, and keep the transparency option on.

 

**Photoshop:**

1.  Use the Timeline, then File > Export > Render Video, and choose Photoshop Image Sequence with PNG.  

 

**Procreate and other apps with no PNG sequence export:**

Export the animation as a video or GIF, then convert it with the free tool **FFmpeg**. Converting a video or GIF with FFmpeg:

```
ffmpeg -i input.gif -vf "fps=16,scale=192:96:flags=neighbor" frame_%03d.png
```

Use flags=neighbor for pixel art and flags=lanczos for smooth art. The menu names above are from common versions and may differ slightly in yours. GIFs only support on-or-off transparency, which can leave rough edges. If you can, export a video with an alpha channel (such as ProRes 4444 or WebM with alpha) instead, or render PNGs straight from your animation software.

***

**Tips for good-looking frames:**

*   Export straight (non-premultiplied) alpha if your software asks. Otherwise, you may see dark or white outlines around glowing edges.
*   Leave a small empty margin around your artwork so nothing is cut off at the screen edge.
*   Keep the animation readable at a glance. People see it for a few seconds while bowling.
*   Make the first and last frames match to achieve a smooth loop.
*   Big bold shapes and strong colors read better than tiny detail.

***

  [![](https://media.forgecdn.net/attachments/description/null/description_b25c8ebb-622b-44bc-84fd-23e0eed853f4.png)](https://www.youtube.com/@henderson_590)  [![](https://media.forgecdn.net/attachments/description/null/description_cdb59f6c-528c-425a-ba05-9ba5f4427d37.png)](https://discord.com/invite/zkJNJET6p4)  [![](https://media.forgecdn.net/attachments/description/null/description_01f590ca-2954-477a-85e1-213dedd64081.png)](https://www.curseforge.com/members/henderson_590/projects)

***
