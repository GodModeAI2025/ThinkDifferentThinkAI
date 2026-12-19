---
folge: 71
titel: "Cinema on tokens: How single AI clips become a whole film"
bildtitel: "Scene by scene"
kicker: "Feature article on the episode"
podigee: "https://think-ai.podigee.io/71-kino-auf-token"
---

# Cinema on tokens: How single AI clips become a whole film

*A birthday film several minutes long, with a narrator, music and consistent characters, for around 60 euros. The trick is not the best video model but the preparation.*

By Mark Zimmermann

Jens recently showed me a film he had built with AI. Several minutes long, with characters that look the same from scene to scene, a voice-over narrator and music underneath. 24 hours later we were sitting in the studio recording this episode. I can't draw, my father can confirm that, he helped me often enough at school. That is exactly why I wanted to know how to make something like this without burning tokens for nothing.

In episode 71 Jens explains how his workflow has grown over several films. In recent weeks he has produced many birthday videos, and every mistake taught him something. The result is a guide that sounds more like film production than prompting.

> **In brief**
>
> - Video models such as Seedance or Kling now generate clips of 15 seconds and more. Not long ago it was six to seven.
> - Platforms like Krea bundle many image and video models under one interface, with a video editor and a node editor similar to n8n.
> - Still images cost a fraction of a video. If you design scenes as images first and use the end frame of one clip as the start frame of the next, you save money and gain consistency.
> - Jens lets Claude work through Krea's MCP interface: story, characters, storyboard, script, narrator and a motion storyboard for the camera.
> - A film of around ten minutes cost him about 60 euros and two and a half hours this way. An earlier film without this preparation cost 200 euros.

## From flip book to 15-second clip

A video is a fast sequence of images. For me that used to be a flip book, today you ask the AI for the dancing stick figure. The choice of models is large: Seedance, Kling, Minimax, Google has one too. There are also specialised models that produce illustrations rather than photorealistic scenes, for example. Some models refuse tasks that others carry out without question. Upload a photo of a famous actor and the guardrails kick in.

Among image models, Google's Nano Banana changed a lot because text in images became reliably readable for the first time. According to the demos, the new version can split images into layers, so you can move only the background, only the glasses or only one person, including a matching shadow. Jens has not tried this himself yet. For good taste, he says, you still need a human who tells the AI what looks good.

With video, length has grown most. In the beginning the models delivered six to seven seconds that you had to stitch together laboriously. Today 15 seconds and more are common, and the models keep characters, backgrounds and action consistent over longer stretches.

## Boxes, lines and our covers

If you don't want to subscribe to every model separately, you end up with platforms like Krea or Higgsfield. They offer several models from different providers plus tools with a graphical interface. Krea has a Motion Studio that looks like a simple video editor, with separate audio tracks and individual clips. There is also a node editor. I picture it as boxes: you load an image into a box and write an instruction into it, then drag a line from its output to the input of the next box. This creates a chain that works step by step, similar to a workflow in n8n.

Our podcast covers are made exactly like this. Jens drops our list of keywords for the episode into a text node, a language model derives image ideas from it and passes them to several image models. They receive reference images: Mark on the left, Jens on the right, the logo at the bottom, the title at the top. Five or six drafts come back, and we pick one.

## Swapping faces, transferring motion

The easiest start is ready-made templates. Someone rides a jet ski or dances, you upload a photo, and the AI swaps the person. Because the motion is already given, the model has little to invent, and the results are good. With me, however, the face swap often keeps the head shape of the original. You can tell it is meant to be me, but you see the actor from the template more. Jens' tip: two or three reference images instead of one. In a football video he had his mother dribble this way, complete with her jacket. The fact that the AI also added her as a defender shows that a quick attempt isn't always gold.

A second tool has been known in the film industry for a long time: motion transfer. Instead of recording actors with tracking markers in front of a green screen, you film yourself with your phone. Jens climbs over a chair, and the model turns it into a stiff-legged robot performing exactly the same movement. The book in his hand becomes a magic wand. The movements look very natural as a result.

## Still image first, then the clip

The most important money-saving tip is simple: rendering one image is much cheaper than 24 frames per second. If you need one minute of film from four clips, design the key scenes as still images first. The end frame of one clip is the start frame of the next. In between, describe what should happen as precisely as possible. If you only write "do something", don't be surprised by wild camera moves.

Jens no longer works in the web interface for this but lets Claude work through Krea's MCP access. In the desktop app he has set up a project folder in which Claude knows it works with Krea. Each film gets a new chat and a shared folder with reference images. He only rarely needs the Krea window, for example for high-resolution export, which in his experience the interface does not offer.

> ### From spaghetti to short film
>
> In March 2023 a clip went around the world that was supposed to show Will Smith eating spaghetti. It was generated with the open model ModelScope from Alibaba's DAMO research lab. The 20-second silent film consisted of ten separately generated two-second segments, with distorted faces and noodles that looked like mush. Since then the clip has served as an informal test for AI video. Today Krea provides a hosted MCP server at api.krea.ai/mcp. Agents such as Claude, ChatGPT or Cursor can use it to list models, generate images and videos, create audio and run node workflows. According to Krea, the models available include Seedance 2.5 with clips of up to 30 seconds, Kling 4.0, Veo 3.1 and Wan 3.0. You sign in with your own Krea account, and usage is billed through your Krea plan.

## Working like a film crew

On a real film someone writes the script, someone designs the characters in every possible pose, and before a set is built, sketches hang on the wall. That is how Jens works now. With Claude he first discusses the story: a team film, a birthday film, what should be emphasised at the end, which characters appear. Then they define the characters. Claude generates first character images and a style image through Krea, for example a Christmas landscape. Three to five prompts are enough to settle the rough style.

Next comes the storyboard. Jens has all scenes drawn on a single image, with a name for each scene. This saves tokens and files. In parallel Claude writes the script with scene numbers and the narrator's text. In the artifact view Jens can comment directly on a scene that was misunderstood. ElevenLabs is also connected through Krea, so Claude has the narrator texts voiced right away. With German texts it pays to listen carefully, because many good voices come from English and struggle with German names.

On his first attempt Jens then had the clips rendered directly. Some camera moves were surprisingly good, but one group walked down the mountain while the other walked up. That is why he now also has a motion storyboard made: black-and-white sketches with arrows for movement and notes on where the camera pans. For the transitions he specified one camera move and asked Claude to design similar ones.

Then Jens had to leave for training. He told Claude it now had everything and should finish. When he came back, there was a film several minutes long, with music and narration. There were a few errors: a person walks through the wall of a house, a shovel appears in a spot where it wasn't before. For his purpose it was an impressive result. He spent another hour and a half on rework, about two and a half hours in total. By his rough calculation the film cost about 60 euros at Krea. An earlier film, where he had rendered each clip directly and regenerated it when he didn't like it, came to 200 euros.

## Editing via computer use

When the clips were assembled, there were small frozen frames between them. Claude wrote itself a small tool that checks whether nothing changes from one frame to the next. I take a different route for this part. Years ago I bought Final Cut when it still had a one-time price, opened the program and closed it again because it was too complicated for me. For a project of my own I put Claude on it via computer use. The AI sees the screen, moves the mouse, clicks and types. It created the audio and video tracks, set transitions and found a frame error where a clip ran a few milliseconds too long at the end. It isn't faster than a human yet, but it is quite accurate.

## Conclusion

AI video is no longer a gamble if you treat it like a production. The expensive steps come at the end, the cheap ones at the beginning: story, characters, style, storyboard, script, motion sketches. If you stick to this order, you render less twice and get characters that stay the same throughout the film.

Two rules apply here, just as with software. Nothing without the consent of the people who appear in the film, and nothing that gets you into legal trouble. Within these limits, things emerge that I would never have managed without AI. If such a film puts a smile on someone's face or honours the work of a team, 60 euros are well invested. It is still handmade, just prompted by hand.

---

The full episode: [Kino auf Token](https://think-ai.podigee.io/71-kino-auf-token)
All episodes with full transcripts: [Think Different. Think AI. Archive](https://thinkdifferentai.de/)
