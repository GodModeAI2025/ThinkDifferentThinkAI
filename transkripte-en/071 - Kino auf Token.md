---
title: "Kino auf Token"
episode_index: 71
published: "Sat, 19 Dec 2026 10:14:00 +0000"
duration: "2897"
page_url: "https://think-ai.podigee.io/71-kino-auf-token"
image_url: "https://images.podigee-cdn.net/0x,shyIJpDKqdAwSB0_wtb4gEUv0X09gfPb-E_l0tVojHW4=/https://main.podigee-cdn.net/uploads/u73317/e4b306ba-10a6-4a19-8b9f-0e924f4e6bb2.png"
audio_url: "https://audio.podigee-cdn.net/2676082-m-2d373b037060a7868bcb03f658a0aaf2.mp3?source=feed"
guid: "482f5fc643feee6e074cda196c0d1adb"
source_feed: "https://think-ai.podigee.io/feed/mp3"
whisper_model: "medium"
language: "en"
language_probability: "1"
transcribed_at: "2026-12-19T11:18:46+00:00"
translated_from_language: "de"
translation_provider: "claude"
translation_model: "claude-sonnet-5-5"
translated_from_file: "transkripte/071 - Kino auf Token.md"
translated_at: "2026-12-19T11:19:52Z"
---

# Kino auf Token

**Published:** Sat, 19 Dec 2026 10:14:00 +0000
**Duration:** 2897
**Web player:** https://think-ai.podigee.io/71-kino-auf-token
**Cover:** https://images.podigee-cdn.net/0x,shyIJpDKqdAwSB0_wtb4gEUv0X09gfPb-E_l0tVojHW4=/https://main.podigee-cdn.net/uploads/u73317/e4b306ba-10a6-4a19-8b9f-0e924f4e6bb2.png
**Audio:** https://audio.podigee-cdn.net/2676082-m-2d373b037060a7868bcb03f658a0aaf2.mp3?source=feed

## Beschreibung

KI-Videos vom Storyboard bis zum Schnitt: Workflow, Tools und was die Tokens kosten
Mark und Jens sprechen über KI-Videos, die kurz vor Weihnachten als Geschenk entstehen. Am Anfang steht die Frage, wie weit die Videomodelle heute sind und welche Tools sich lohnen. Genannt werden unter anderem Seedance, Kling und Minimax, dazu Krea als Oberfläche, in der Claude die Arbeit steuert.

Der Schwerpunkt liegt auf dem Workflow. Einzelne Clips sind schnell gemacht, aber aus vielen Clips entsteht erst dann ein Ganzes, wenn Bilder und Übergänge zusammenpassen. Mark erklärt, wie er mit Startbildern arbeitet, die aus dem Endbild des vorherigen Clips entstehen, und warum ein Storyboard die Zahl der Renderläufe senkt. Bei Bildmodellen kommt Nano Banana von Google zur Sprache, mit dem sich Bilder und Texte in Bildern gezielt ändern lassen.

Der zweite Teil dreht sich um Kosten. Ein Videoclip frisst viele Tokens, und wer einen Clip nach dem anderen neu rendert, weil ihm der Schnitt nicht gefällt, zahlt doppelt. Mark nennt einen Richtwert für einen zehnminütigen Clip, der Ausgang ist aber sein eigener Eindruck und nicht gemessen.

Kapitel:

00:00 — Begrüßung und Anlass: Weihnachtsvideos
01:00 — Stand der KI-Videogenerierung
02:20 — Modelle: Seedance, Kling, Minimax
04:17 — Bildmodelle: Nano Banana
07:00 — Referenzobjekte und Konsistenz
12:28 — Storyboard als Eingabe
18:39 — One-Shot-Clips und ihre Grenzen
20:02 — Startbild aus dem Endbild des Clips davor
26:07 — Gesamtkunst statt Einzelclips
31:02 — Storyboard mit beschriebenen Szenen
36:02 — Drehbuch, Storyboard, Motion-Storyboard
38:08 — Tokenwert und Kosten eines Clips
42:11 — Schnitt in Final Cut per Computer-Use
46:21 — Ausblick und Verabschiedung

Think Different. Think AI. mit Mark Zimmermann und Jens Scharnetzki.

Hören: Apple, Spotify, YouTube, RSS
https://think-ai.podigee.io

Transkripte und Artikel zu allen Folgen
https://thinkdifferentai.de

Neue Folge zuerst im WhatsApp-Kanal
https://whatsapp.com/channel/0029VbDJ4ZlGufIrpquad004

Wenn euch die Folge was gebracht hat: einmal bei Apple bewerten. Das entscheidet, ob jemand Neues uns findet.
https://podcasts.apple.com/de/podcast/think-different-think-ai/id1828021699

Feedback und Gäste: über die Show-Seite.

## Transcript

**[00:00:00]** Welcome to Think Different. Think AI., the podcast with Mark and Jens.

**[00:00:07]** Two tech-loving minds who don't just talk about artificial intelligence, but live it.

**[00:00:14]** Here you'll find clear context, real practical insights, and a fresh look at what's possible.

**[00:00:20]** Understandable, critical, and always with a wink.

**[00:00:24]** AI to think about, to smile about, and above all to join the conversation.

**[00:00:33]** Welcome to Think Different. Think AI. I have to tell you something: Jens is here, but it's not just that Jens is here. Jens showed me something the other day, and it spontaneously led us to sit down 24 hours later and do an episode on our topic. Jens, nice to have you here. And what is the topic?

**[00:00:51]** The topic of video generation with AI, because it's very much Christmas time, and for me it's also the autumn season,

**[00:01:00]** with lots of birthdays above all, and this year I produced a great many AI videos over the last few weeks.

**[00:01:08]** And in doing so I adjusted my workflow a bit, and the AIs have gotten better too.

**[00:01:12]** And when I showed you something yesterday that I had quickly created, we thought,

**[00:01:16]** oh, that would be another nice episode we could do, to explain a bit to you

**[00:01:21]** what the state of things is around AI video generation.

**[00:01:26]** What are the things you can do there? What features are there?

**[00:01:28]** What should you pay attention to when you do it?

**[00:01:31]** So that, in principle, no unnecessary tokens, for example, get burned

**[00:01:36]** and nice things come out in the end.

**[00:01:38]** And we can talk a bit about that today.

**[00:01:41]** And after you showed me that yesterday, we deliberately

**[00:01:45]** and spontaneously decided, we more or less

**[00:01:48]** gave in to our long-standing plan, namely that shortly before Christmas we also want to make

**[00:01:53]** gifts for the last-minute Christmas shoppers under the

**[00:01:57]** tree. Namely those who say, damn it, is it Christmas again already?

**[00:02:00]** Is the year over again already? I have nothing for my loved ones. And let me put it

**[00:02:04]** this way: I can't paint. I'm happy to greet my father, who knows that. He helped me

**[00:02:08]** a lot back in the day during my school years.

**[00:02:10]** My artistic abilities are terrible too. I greet my wife,

**[00:02:14]** yes, she can certainly judge that, because she does it

**[00:02:16]** professionally, and you can perhaps also assess it for once.

**[00:02:19]** Now, I'm perhaps not the artist under the tree with what we're discussing today,

**[00:02:23]** but I have definitely, in the spirit of AI, democratized us

**[00:02:27]** Capabilities, possibilities, and maybe you have possibilities too, to do things

**[00:02:32]** with the AI systems of our choice, and which topic block do we want to start with?

**[00:02:39]** Let's first get a light overview of what

**[00:02:41]** video generation with AI actually is, what

**[00:02:44]** options there actually are. Maybe start there, what should I say? Yes, out there, one or the other of you may

**[00:02:49]** have already heard of different AI video generation models. There's

**[00:02:54]** something like Seedance, for example. Then there's Kling, Minimax, Veo 3,

**[00:03:00]** exactly, things like that. Google has one out as well. So there are different ones,

**[00:03:04]** that's maybe also important to mention again. There are actually still, even though you

**[00:03:08]** always have the feeling that the big AIs can do everything, there are also very,

**[00:03:12]** very many LLMs in the medical field, but here in this case in the video editing field,

**[00:03:17]** that are specially trained to edit and cut videos, so to speak.

**[00:03:23]** They're trained with data for that, so that afterwards they can actually do things

**[00:03:28]** like what I experienced last week.

**[00:03:31]** As an example, of how you notice the difference a bit,

**[00:03:37]** one AI or another may possibly be a bit difficult

**[00:03:40]** about the question of what you're planning. We have a few cases, maybe, that I

**[00:03:43]** see from mine, you perhaps a bit from yours. And where one AI or another

**[00:03:46]** says, I wouldn't do that, and simply says stop, whether that

**[00:03:50]** is justified or unjustified, we'll get to later. And some other

**[00:03:53]** AI systems are also specialized in such a way that they

**[00:03:56]** don't, for example, make videos for you in the completely normal style, like we

**[00:04:01]** know it when we explore the world outside, nice and colorful and everything,

**[00:04:04]** so super real, yes, nature is incredibly high-resolution, but instead show it to you more as an

**[00:04:11]** illustration. There are special models for that. And especially with the image models, yes,

**[00:04:17]** a video is a sequence of images. An image model alone is also

**[00:04:22]** very much, especially, in a state of upheaval. Not long ago I still liked using the Qwen image model

**[00:04:28]** on my computer, because it painted nice images. To be honest, I also

**[00:04:33]** liked using the uncensored model. So a model that is, so to speak, freed from the guardrails

**[00:04:38]** and when you ask it to do something, it then basically doesn't

**[00:04:42]** puts it there and says, nah, I'm not doing that, no, but that it also does it for the

**[00:04:46]** personal, private, small scale, for your loved ones, let's say. And there,

**[00:04:52]** for example, the new NanoBanana has also just come out from Google. I always think

**[00:04:56]** of the Minions. Banana! But at that point NanoBanana back then was with

**[00:05:01]** the Nano Banana was a model that for the first time brought text generation to the masses,

**[00:05:07]** so that texts looked like text, so that you could read it. Today we brought examples like that,

**[00:05:12]** like I take a photo of the kitchen and say, write me English vocabulary for it, and

**[00:05:16]** then English vocabulary was written for it, or change text in an image and things like that.

**[00:05:19]** And now Google has apparently outdone itself again with the new Nano Banana.

**[00:05:24]** Why do I say apparently? I haven't really tried it out yet,

**[00:05:28]** but what I've seen is that it now apparently also breaks images down into layers for you.

**[00:05:33]** And in such a way that you can also say, okay, fine, I'll change only the background, only

**[00:05:38]** the foreground, only the glasses, only the face, only the person at the front left, and

**[00:05:42]** that you can also move content around, and that then, for example, shadows

**[00:05:46]** and the like are adjusted too.

**[00:05:47]** And I think that alone, if you look at it in the demos, is once again

**[00:05:53]** incredible, how good it's getting, because in the past you needed Photoshop and used it to

**[00:05:57]** somehow, I don't know, work with layers, and then you'll probably still need

**[00:06:02]** Photoshop today for good taste, or you'll somehow need good taste

**[00:06:05]** to tell the AI what good taste is. But the fact that you can now say, okay, fine,

**[00:06:10]** we're here now, for example, imagine you're in a room, a table, a sort of

**[00:06:13]** assembly hall, somehow a whiteboard, who knows what, and you go over and say you want

**[00:06:17]** to take a photo now, and for the photo the things shouldn't be retouched out,

**[00:06:21]** which we already know, but moved around, so that it makes a professional impression.

**[00:06:24]** So that's actually, you get a lot of possibilities there now, which it handles.

**[00:06:29]** What has also happened in recent years is that these video-generation AIs have become more and more comprehensive in that context.

**[00:06:39]** But also the point that at the beginning they naturally only produced very short videos,

**[00:06:43]** so around 6-7 seconds long, and then you had to cut them together; the length keeps getting longer.

**[00:06:49]** So, the length of what the AI can produce,

**[00:06:55]** now reaches 15 seconds or sometimes even longer.

**[00:06:58]** That means it can basically take complex movements, motion sequences and everything, and then work them in

**[00:07:03]** and it doesn't just produce short snippets anymore, but already longer topics.

**[00:07:07]** And since then it's become more exciting to also say,

**[00:07:09]** okay, if I want to produce a short film now,

**[00:07:13]** which might be ten minutes long, like that example film I showed you,

**[00:07:17]** I no longer have to produce dozens, hundreds of little snippets, but rather

**[00:07:22]** the AI can already hold longer contexts very, very well, and a

**[00:07:27]** truly consistent character fidelity, consistent background images, storyline and things like that, it can do all of that.

**[00:07:34]** I don't remember anymore which model that was, but the Kling was,

**[00:07:37]** I'd actually have to get back to you on that, no, what you know,

**[00:07:40]** that you can define up to 50 reference objects, which then appear consistently throughout the films.

**[00:07:46]** Yes, and 50 reference objects, that doesn't just sound like a lot, but I'd say

**[00:07:51]** for home use, you can get 50 together. So that's a lot.

**[00:07:57]** That means that already works very well, and Kling is also a good

**[00:08:00]** keyword, with which I've now made, for example, many of these birthday

**[00:08:04]** You could say, I've always said so.

**[00:08:05]** Exactly, Kling really delivers, in my opinion, for me

**[00:08:09]** personally, very, very good results at the moment. Maybe we can go into

**[00:08:14]** a bit of a tool setup? Exactly, a tool setup, and how can you actually do that,

**[00:08:19]** in part? Of course, you could go ahead and say, I'll download

**[00:08:23]** and run it locally too, it just takes a bit longer, the video AI. Use it on

**[00:08:30]** various websites, there are things like X-Feld or Krea, those are, well, what do you

**[00:08:37]** call them, they're just aggregators, which basically offer you several video AIs,

**[00:08:42]** from different providers, and a kind of toolset on top of that, because if I now, for example,

**[00:08:52]** tell an AI, let's take a simple example with two, I want two videos,

**[00:08:57]** which have each been rendered, to be cut together with certain prompts, then that's

**[00:09:03]** again almost like a prompt that I give the AI again: do this,

**[00:09:06]** cut this together.

**[00:09:08]** What these providers do is provide us humans with tools again,

**[00:09:14]** which have a graphical user interface, where I can then also do these things by hand.

**[00:09:19]** For example, there's now a motion study in Craya.

**[00:09:22]** It actually looks like a simple video editing tool.

**[00:09:26]** I have a separate audio track, can add multiple audio tracks, can insert video clips,

**[00:09:31]** whether they're directly rendered or video clips that I recorded privately.

**[00:09:36]** that doesn't matter, it can do that again, I can upload the level, I can

**[00:09:38]** use it like a video editor. Or there's a node editor, like you know from the

**[00:09:43]** N8n workflow topics, where I say, okay, there are different workflows that

**[00:09:48]** I have, and then maybe in one workflow I want, for

**[00:09:51]** example, to first generate an image of my character, which then gets passed on to

**[00:09:55]** the next node for video generation, and then I can

**[00:09:58]** just select, oh, now I'd like to use Nano Banana, Video

**[00:10:01]** Kling, blah blah blah, Seedance or something else, depending on

**[00:10:05]** which delivers the best results for me, and I can put it together like that.

**[00:10:09]** No, there are different providers out there. I would put it together,

**[00:10:11]** and maybe try to visualize it a bit.

**[00:10:14]** A little advertisement at this point. If you want to do this, get yourselves

**[00:10:18]** a course from Jens and Scharnetzky. No, just kidding, we don't monetize.

**[00:10:22]** So, node, I'd say, imagine a box. In that box

**[00:10:28]** you can load in files and write in commands, and then

**[00:10:31]** something happens in that box. Very simplified, put simply, and

**[00:10:34]** overlapping. And then you have a box where you say, take the image I uploaded,

**[00:10:38]** and turn it into a line drawing or pull out the face. Or I don't know, that's missing

**[00:10:43]** for me. And then this box, simplified, has a little button, a little bubble,

**[00:10:47]** a little circle. Maybe it says Output on it. And then you can draw lines

**[00:10:51]** to another box. That means you drag the output of one into the input

**[00:10:55]** of the other. And then you can say, okay, the new input is now not an

**[00:10:58]** image uploaded by me, but the result from the previous box. And then

**[00:11:02]** you keep processing it further. These boxes now have multiple inputs and multiple outputs

**[00:11:06]** with various this and that and general and adjustment options. From that side, this should be

**[00:11:10]** just an attempt to explain. And with N8n it's down to the programming of the N8n

**[00:11:16]** Workflows optimized. And these graphics tools are more geared toward image editing.

**[00:11:21]** For image editing, yes. And now maybe another example, our

**[00:11:25]** cover. We make that with a node setup that we created in Krea,

**[00:11:30]** where basically we go in and say, aha, there's a first node, for example,

**[00:11:35]** a text input field, where I basically just drop in what Mark and I wrote as the script

**[00:11:41]** for an episode, and then a text LLM interprets it. That can be a fable,

**[00:11:48]** it can be more, that doesn't matter, I can choose that there too, also via

**[00:11:51]** Krea, so it can also address the normal text LLMs there, interpret that,

**[00:11:56]** assess what images it would generate from it, and then pass that on

**[00:12:01]** within this tool to the next node, which is

**[00:12:06]** an image generation node. There I simply have three or four, and they take

**[00:12:10]** the text input and reference images, which I

**[00:12:14]** also connect via nodes with these connection lines, as Mark just

**[00:12:17]** explained, to these image-generation AI nodes, and I feed them in.

**[00:12:22]** Basically everything comes along, and so the image generation AI knows that today's topic is such and such.

**[00:12:27]** It should always look like this, with Mark always on the left and Jens on the right.

**[00:12:31]** Basically 'Think Different. Think AI.' should be at the bottom and the podcast title at the top, and it generates that.

**[00:12:36]** And then I just have it like this, then Mark and I take a look, because we've set up five or six output image generations,

**[00:12:42]** so that you can say, okay, five or six AIs automatically kick in each time to generate the right image.

**[00:12:50]** and then we can basically just make a selection to pick one of them.

**[00:12:53]** So these are the kinds of things offered in these image and video generation tools,

**[00:12:58]** to give you a somewhat visual way of working with it,

**[00:13:03]** to create references, maybe to feed in input,

**[00:13:07]** like a storyboard, for example, when you generate video, but I'll get to that shortly.

**[00:13:12]** I was just about to say a transition, but first a note:

**[00:13:15]** you haven't just heard a spoiler, so when we say,

**[00:13:17]** upload script. That's not the word-for-word transcript of our conversation today,

**[00:13:20]** but just the bare collection of notes on the topic, along the lines of

**[00:13:25]** which link did we want to mention, which study did we

**[00:13:28]** maybe as a title. Yes, but that's quite enough for the system,

**[00:13:32]** if you say, okay, you want to have the cover. And maybe at this point

**[00:13:36]** one more small note on our own behalf. This morning I just

**[00:13:39]** looked at the statistics again. We have a lot of people who listen to us via the

**[00:13:42]** RSS feed or the website. If you don't have a podcast player

**[00:13:47]** of your choice yet, we can also do an episode about podcast players sometime. But it

**[00:13:51]** will definitely be worth subscribing, because then you'll find out much

**[00:13:54]** more easily when there's something new. Now we have these images, yes, and we have

**[00:13:58]** already told you, images are a large collection of pictures,

**[00:14:02]** could become a video. For me, that used to be a flip book. So, you had it

**[00:14:07]** in your hand here and quickly flipped through it and saw a

**[00:14:09]** stick figure dancing. Today you wish for, for example, such a

**[00:14:13]** stick figure from the AI, and some systems, no matter whether you're a creator or

**[00:14:17]** I really like using Kling AI, Higgsfield or what's it called? There you can also work with

**[00:14:23]** different methods, you give it an image and say what

**[00:14:26]** should happen, and then something happens with the image, along the lines of, I make

**[00:14:30]** a photo of Jens and then I give it to the system and then Jens is supposed to

**[00:14:34]** run away. That's the moment when these AI systems sometimes also

**[00:14:37]** say, I won't do that, because if I depict a Jens, Jens is not yet

**[00:14:40]** a, we need to work on the podcast, a person of fame, but if I upload someone

**[00:14:45]** like, I don't know, Robert Downey Jr., then it says, ah, it could be that this is now

**[00:14:50]** maybe, so that's a real protective mechanism. At this point, models that have guardrails or not may

**[00:14:55]** differ. But never mind, yes, so

**[00:15:01]** the simplest case is, you basically give the AI the task, animate this image for me, and

**[00:15:05]** it gives a bit of direction, and then you get a 15, 30 second clip of Jens again,

**[00:15:10]** playing volleyball, jumping rope, in the room with the flip jump and in the side face hub

**[00:15:15]** recording a podcast. Exactly. And that's sometimes an exciting topic, where you

**[00:15:21]** say, you could prompt that now, and then these days an ever

**[00:15:25]** better result would come out, because the AI knows what volleyball looks like and all these things

**[00:15:29]** does it pretty well. Remember Will Smith eating spaghetti.

**[00:15:32]** The spectacle is wild, that was a video that was online back then, and it was terrible.

**[00:15:38]** By now I'd say your good, has both table manners and copyright protection, but whatever.

**[00:15:44]** That's basically how it is, it works too, I'd still say it's okay-ish.

**[00:15:49]** So if you prompt something like that and say, I'll get a great video out of it and it looks awesome, yeah, that can work, but it doesn't have to, honestly.

**[00:15:59]** The tools always offer such nice video templates.

**[00:16:07]** But if you have to play around with it for the first time, or want to, as Mark just described,

**[00:16:11]** then it just makes sense to go into a tool like that.

**[00:16:14]** There you have things like face swap or something like that.

**[00:16:17]** There are pre-made videos there.

**[00:16:19]** We know that, it can do that too, right?

**[00:16:21]** Yes, exactly, there are all kinds of them.

**[00:16:23]** There are pre-made videos like, I don't know,

**[00:16:25]** someone sitting on a jet ski, dancing around with some dancers or something else, and if you just upload a reference image, the photo of the person you want to see in the video, then you get really, really good results.

**[00:16:39]** Because then, basically, the scope the AI has to work within is rather smaller. Basically it only has to make sure that, for this one person, the head is swapped; the rest of the movements are all already there and given as a template, and that's why it can do it really, really well.

**[00:16:54]** I need a tip from you on this.

**[00:16:56]** Now I'm curious whether you can help me.

**[00:16:57]** Otherwise I'll take it to the community.

**[00:17:00]** Imagine, it doesn't matter where it's from.

**[00:17:02]** You have a film sequence that is ten seconds long.

**[00:17:05]** And there's a person in it and you now want to swap the face.

**[00:17:09]** What I notice is that I very often get the face swapped

**[00:17:13]** as far as the appearance of the face goes.

**[00:17:16]** But the facial musculature, the head shape sometimes stays very...

**[00:17:24]** What do you mean sometimes? For me very often it stays like the original, which means that on the one hand you see,

**[00:17:29]** oh look, that's supposed to be Mark, but on the other hand, since the name has already come up,

**[00:17:34]** it looks more like Robert Downey Jr., and anyone who knows me knows that I have very little in common with Robert Downey Jr.,

**[00:17:38]** but when you throw it into the AI, that's what happens. It would happen like that,

**[00:17:42]** I'd put it. And at this point, so that people can picture it,

**[00:17:46]** any idea which systems are better at this point? I tried it with Kling once

**[00:17:50]** and the like. It's always kind of difficult.

**[00:17:54]** I can't say it wrong now, but I did it with Kimi on Creama, there it was

**[00:18:02]** also a face-swap topic. That worked wonderfully and got even better

**[00:18:06]** if you always include two or three reference images as well. That means you say, okay,

**[00:18:09]** it's not just one picture, there are two or three. Then it worked very well

**[00:18:12]** for the whole person to be swapped out cleanly. In my case I had that,

**[00:18:17]** it also worked with Paten, I used that too. There was a football dribbling video from some

**[00:18:22]** original football scene, and you could basically do a person swap there, and in

**[00:18:28]** this case I had uploaded two or three pictures of my mother, and this young man who was

**[00:18:34]** playing football was then actually my mother completely, with clothes and everything,

**[00:18:38]** the jacket that was visible in the photo was swinging around. So it really

**[00:18:41]** worked very, very well to swap out that entire person and for it not to be somehow

**[00:18:45]** awkward. Except, of course, that my mother, I've never seen my mother be able to play football

**[00:18:49]** that well. But that was pretty awesome. But here too, again,

**[00:18:56]** a little something from the Nickes. Still, there were also defenders and things like that in

**[00:19:00]** this video. The AI still managed to render my mother

**[00:19:04]** once more as a defender too. So it got a bit wild with the teeth,

**[00:19:08]** because my mother then showed up several times in the teeth. So not everything is gold right away that

**[00:19:12]** glitters, when you just do a one-shot sometimes in these tools and create a little

**[00:19:18]** clip. You've now named some footballers anonymously, I

**[00:19:22]** just gave the example of an actor, yes, coming soon Doomsday,

**[00:19:25]** looking forward to the cinema screening. As I said, we're not franchised,

**[00:19:30]** we don't get any money from that side, we could name all the brands,

**[00:19:32]** what they are, it doesn't matter at this point, it gets us nothing.

**[00:19:35]** But if you still see those distinctive facial features of the actor and know

**[00:19:41]** how Tony Stark and whatever runs around here from Marvel, then you definitely notice at least a

**[00:19:45]** difference between him and me. You can maybe picture that. So, the topic of

**[00:19:49]** face swap. But there's a bit more. I mean, face swap means, okay,

**[00:19:53]** I take, I don't know, a video from somewhere or an image from somewhere and swap

**[00:19:56]** something out. But with that, I'd say, I haven't yet done justice to the creativity I talked about earlier,

**[00:20:00]** last time still as an image, now with video. What

**[00:20:06]** else cool can we do with the simplest means for a nice Christmas video?

**[00:20:11]** What is often done, when you're thinking in the direction of, I'd like to now,

**[00:20:16]** we mentioned this earlier, with the AI camera clip renderers, which is a tried-and-tested

**[00:20:21]** method, for example, if I want a longer video, is that I

**[00:20:25]** give the AI, so to speak, a start frame and an end frame. But then of these sequences,

**[00:20:30]** not of the whole film, but of sequences. That means, if I say now, I'd like to

**[00:20:35]** have maybe one minute and have to somehow cut it together from four clips,

**[00:20:38]** then it's a smart idea to first use an image-generation AI, and maybe,

**[00:20:45]** I'll come back in a moment to a better workflow for this, actually,

**[00:20:47]** where you bring in other AIs, to think about what these

**[00:20:51]** four, five, six individual shots that I want in this video could look like, and

**[00:20:55]** generate those for me first as still images. That makes sense for several reasons,

**[00:21:00]** first of all I save tokens. Because rendering one image is much cheaper than having the AI render 24 frames per second.

**[00:21:06]** So video generation also eats up a very, very large number of tokens. You have to

**[00:21:11]** be careful. That means taking a step back and first making yourself a few still images,

**[00:21:18]** then giving these still images to the AI and saying, okay, this is the end frame

**[00:21:24]** of one clip, and it's the start frame of the next clip. That way I can have, for example,

**[00:21:28]** very high consistency. That's a very, very tried-and-tested method that's currently

**[00:21:31]** being used, that you simply work with start and end frames like that, to define what the AI

**[00:21:37]** should then do and where this film snippet that I have should perhaps also end

**[00:21:41]** in the shot. Good, and the end of one is the beginning of the next. And from that angle I can

**[00:21:48]** well imagine that the AI, well, 'imagine' – I've already experienced it myself –

**[00:21:52]** can do a lot with a start and end frame if you describe the scenes in between and don't

**[00:21:56]** just say 'do something', because then you shouldn't be surprised if wild camera moves

**[00:22:00]** or whatever happen, but instead you describe it as well as possible.

**[00:22:04]** What else can be described is also this, sorry, what

**[00:22:09]** I often do in the... By the way, that's our watermark, Heuspern, so that you know

**[00:22:15]** it's real and regular. So, moving on. What has often also

**[00:22:19]** of course long been known in the film industry, what in the

**[00:22:24]** and that it hopefully gets used, recognizes all these green-screen things,

**[00:22:27]** where actors with dots stuck on them hop around in front of the wall

**[00:22:32]** and then afterwards, essentially in post-production, the 3D rendering is done around it.

**[00:22:38]** This method where I say I record something and capture a motion

**[00:22:44]** and then essentially the actor, who is slowly walking through the room,

**[00:22:48]** behind which is the big orc or the dragon flying around somewhere.

**[00:22:53]** That means this motion transfer topic is also a private tool for achieving very, very good results.

**[00:22:57]** So I can say, if I now tell the AI I want to render a slightly stocky robot climbing over a chair,

**[00:23:07]** then I could simply have Mark film me climbing over the chair.

**[00:23:13]** I then give this video as a reference motion, again simply in the respective AI tools, which is relatively easy,

**[00:23:20]** I include that, and then, I also describe, now I want, I don't know, a metallic-looking Tesla bot or T800 or whatever, right.

**[00:23:30]** And then that works very, very well. These motions can then be transferred wonderfully, and that way you get a very natural movement.

**[00:23:38]** I can take that further, I can also do it with objects, so that I say, okay, the chair or the big, I don't know,

**[00:23:47]** Turn the computer or the book I'm holding into a, at that spot

**[00:23:52]** there should be a little magical, whatever, lightning-bolt thing, or something like that.

**[00:23:57]** And exactly like that, that's the joke, mumbled, yes, always the magical, it's a bit like

**[00:24:02]** writing it mumbled.

**[00:24:03]** When you actually have to be creative, it just doesn't work right now.

**[00:24:05]** Anyway, whatever it is, you can imagine, these objects too,

**[00:24:07]** that I'm holding in my hand, essentially I can say, okay, from this object

**[00:24:10]** please make, I don't know, a magic wand or whatever that robot

**[00:24:14]** needs at the moment.

**[00:24:15]** Anyway, these are things that work well, this motion transfer topic.

**[00:24:20]** You've maybe already seen that now and then in videos, when you

**[00:24:25]** go, adjusted like a T800 tennis game, then it's, I mean, we're recording this

**[00:24:32]** still in 2026, who knows what, where the things you can't do yet are,

**[00:24:36]** but with the current state of the technology, not real, then it's through this kind of

**[00:24:40]** AI accordingly.

**[00:24:42]** So there are lots of things you can do.

**[00:24:45]** If you want to play around with the topic of video, then

**[00:24:49]** I think the smartest way is to create a free account

**[00:24:52]** once with one of these providers.

**[00:24:54]** Although you also quickly hit your limits there.

**[00:24:55]** With the free ones, you can't really put the family film in.

**[00:24:59]** No, you can't do that.

**[00:25:00]** But you can at least try it out,

**[00:25:01]** to get a feel for how it works.

**[00:25:04]** Do you do this through those Nano... Kling... tools and so on, via the web interfaces,

**[00:25:07]** or do you use skills for Claude Code and so on?

**[00:25:10]** So, a mix?

**[00:25:12]** I did it through the web interfaces for a while.

**[00:25:16]** But for a while now I've actually been using the MCP server connection, for example from Krea.

**[00:25:21]** I made that available to Claude.

**[00:25:24]** And when I make a film now,

**[00:25:28]** I've created a project folder in Claude where Claude knows that I basically want to work with Krea,

**[00:25:33]** and in that project folder I create a new chat for each new film,

**[00:25:37]** and I give it access to a folder on my computer, in which it can then find reference images if needed,

**[00:25:43]** whether those are from my mother or from other situations, which it is then allowed to read.

**[00:25:48]** And Claude then controls Krea; I only go into Krea some of the time,

**[00:25:54]** because there are sometimes things like exporting in high resolution

**[00:25:58]** that aren't enabled via the MCP interface, so then I have to do something manually.

**[00:26:02]** So that means Claude prepares things for you, and just for the listeners,

**[00:26:06]** You don't mean Claude Code, you mean Claude Code.

**[00:26:09]** I mean Claude, let me think, I just use it.

**[00:26:13]** We recently had an episode on this, I don't even remember anymore.

**[00:26:15]** I just use my Claude Desktop application these days,

**[00:26:19]** and I no longer consciously switch to Code or Cowork or anything else,

**[00:26:23]** but just start the chat from my project folder.

**[00:26:28]** Do you maybe have another tip, and I'd personally be interested in this too:

**[00:26:33]** If I make several videos now, I may run into different problems,

**[00:26:38]** because I don't want to make several videos just because I'm into it,

**[00:26:42]** made up of lots of 15-second individual clips, but I want an overall work of art.

**[00:26:45]** And we've now gotten the idea of the overall work of art, okay, you can make a storyboard like that

**[00:26:50]** and then the images, and maybe you give it something to work with during the 15, 30 seconds it renders per scene.

**[00:26:56]** But are there also ways to, let's say, control motion better

**[00:27:00]** behind these images, and is there also the possibility, let's say, to wish for its

**[00:27:06]** overall work of art? Because if I say, okay, now I don't want any

**[00:27:09]** idea, yes, I'd like to shoot 60 seconds in tribute to the

**[00:27:14]** work performance of my team. I'm doing this Hanes construction thing and so on, and now

**[00:27:19]** I'd like to make 60 seconds. Never mind whether I put pictures of the

**[00:27:22]** people in, or of course always with their consent, obviously, or with

**[00:27:26]** or generated images, I might want to have a 60-second film like that.

**[00:27:30]** And then on the one hand I have the chance to say, I'll make the sequences myself.

**[00:27:35]** So a 60-second film is made of 15, 30 seconds, so maybe you understand a little bit

**[00:27:40]** what I'm getting at. How can I make this overall work of art even better,

**[00:27:45]** support it better? Do you have a few more tips on that?

**[00:27:47]** Of course. Then let's, so a little bit, let me start from my

**[00:27:53]** tell about, which has also grown through two, three, four iterations of different films

**[00:27:58]** that I've made over the last few weeks. And I'll just jump

**[00:28:01]** straight to the end and tell you about a few fails that I had with the

**[00:28:05]** earlier videos. Which is a good way to do it. Earlier we already touched a bit on the topic of scribbling

**[00:28:08]** and a bit on the topic of

**[00:28:12]** motion transfer, and looked at why filmmakers, because actually

**[00:28:18]** a filmmaker, if a filmmaker...

**[00:28:19]** and glue. Not quite anymore, but... The last film that ran in IMAX, doesn't matter either.

**[00:28:27]** Doesn't matter either. Then... So a film like that, when it's produced. There's of course someone

**[00:28:33]** who writes a screenplay. There's someone who thinks up the character traits of the characters.

**[00:28:40]** There's someone who then thinks up what these characters look like individually. Who

**[00:28:44]** first of all works out these characters in all kinds of poses, for example,

**[00:28:49]** how they could act. A bit like in games, like in the last episode on the topic of

**[00:28:53]** games, what does the character look like? Exactly. And along the lines of the shitstorm coming, why does

**[00:28:57]** this picture have AI? And you do exactly the same with film too. You think through all these layers,

**[00:29:03]** you also think through the common thread of the film, so the script is already there. Then you say,

**[00:29:10]** okay, here are a few key scenes that maybe I'd like to visualize beforehand as well.

**[00:29:13]** You do that with the film. For that, you don't just

**[00:29:17]** film right away and call all the actors and say, now we're going to do a set, and then

**[00:29:20]** you think, oh, the set is actually stupid, and we tear down everything we just built up,

**[00:29:24]** it has to look completely different. No, of course you first work with line drawings,

**[00:29:29]** with simple scribbles, to visualize the topic, to say, okay, does this

**[00:29:34]** flow work, because of course, in such a, we're always working very, very much

**[00:29:38]** text-based with AIs at the moment, but of course in such a long

**[00:29:42]** text, I have a certain idea, when I read a book, I have a certain

**[00:29:47]** visual idea of how it happens. When you read the book, you have a slightly different visual

**[00:29:52]** idea of what will happen in this book when you picture it in your head.

**[00:29:55]** That's why it's smart to visualize these things, because in this case

**[00:30:00]** you're the video AI and I'm Jens, the director. That means, if we haven't agreed on certain

**[00:30:05]** key elements, like what the characters look like, by both forming a

**[00:30:11]** picture of them, then it can lead to differing results. That means,

**[00:30:17]** what I've learned from the three, four iterations I've done is that I

**[00:30:21]** first talk about the story with Claude, for example. That means I describe

**[00:30:28]** what I'm making. A team film, a little birthday film, the ending has to be this, it's important that this and

**[00:30:34]** that is emphasized. Whatever. All the characters should appear once more. Say

**[00:30:39]** congratulations, whatever. Things like that, I discuss first. Then

**[00:30:43]** then I determine with Claude which characters there are and what they'll look like.

**[00:30:51]** And that's where Claude starts to use the Crea MCP stuff for the first time, because it

**[00:30:55]** can simply access Nano Banana or other image generation tools and starts

**[00:31:01]** to generate, for example, a character for me, or also first scribbles

**[00:31:06]** of a scene, or, because I want a certain style, I have it

**[00:31:10]** render an image of a Christmas landscape or something else,

**[00:31:15]** which would roughly describe the style. So it's a small discussion over

**[00:31:19]** three, four, five prompts at the beginning that I conduct to define the rough style of the video.

**[00:31:24]** Then I move on and say, okay, now scribble me the five, six,

**[00:31:31]** seven individual scenes that we've now agreed on, and already give me

**[00:31:35]** an image for which I have a first storyboard. Here again, a little

**[00:31:38]** I then tell it, don't give me six or seven individual images, but rather pack for me

**[00:31:42]** all of that into a single image, because then I again save a few tokens

**[00:31:45]** and a few files, so that I don't have too many files flying around, so that it basically has several

**[00:31:50]** images simply generated in one image, and then I slowly have my storyboard,

**[00:31:55]** where individual scenes are described, including the names of the scenes, which is important.

**[00:32:00]** scenes are not described in the form of text, and scenes are described in the form

**[00:32:03]** of visualization.

**[00:32:04]** Exactly. And then at the same time, Claude on my end starts, basically, to develop the script further, to write a text description that fits the scenes and the scene numbers, and also to describe, because in this case a narrator might tell a story from off-screen over the images, to already write the text for the individual scenes that a narrator would have to speak, because that was a requirement. I wanted to have a narrator, for example.

**[00:32:29]** With Claude, the way Claude is doing it right now, with Artifacts, I can very nicely comment directly on the individual scenes as well.

**[00:32:36]** So not always saying, you said something up there, copy and paste, but I can go into Claude itself and, at the place where it is, basically leave a comment saying,

**[00:32:43]** here you interpreted this wrong, it's not x, or a character y should appear here and say this and that.

**[00:32:49]** So that tells us that Jens doesn't run around on the command line, because that doesn't work there.

**[00:32:53]** Exactly. So then I have, or if we're that far along, we have the 10, the storyboard, the text is settled.

**[00:33:03]** Then in the last case, for example, because I can access 11Labs via Creo,

**[00:33:08]** 11Labs is connected there too, and that means I can also generate voices there.

**[00:33:12]** Claude can again do that via the MCP interface, so it has already recorded the first pieces,

**[00:33:18]** because that's sometimes an issue, especially when you want to do German texts, when you pick cool narrators,

**[00:33:22]** who come from the English-speaking space, the voice types or something like that, they

**[00:33:25]** sometimes have a problem with German names, so you have to listen in a bit,

**[00:33:28]** so then I listen to whether they, well, Creator first generates

**[00:33:34]** all the narrator texts for it. Then I already have the texts, can already

**[00:33:37]** approve them, so I go step by step through the process of a video production.

**[00:33:42]** And then the moment comes, when I'm already satisfied with that, that

**[00:33:45]** I say, okay, now, and I got this wrong again recently,

**[00:33:49]** did it wrong, I took the route, and I'll improve that in a moment too,

**[00:33:51]** now I run these individual 15-second clips based on the images that we

**[00:33:56]** generated, on these 10 images that we generated. Honestly, what came out

**[00:33:59]** was, again... That means this script then had

**[00:34:02]** a real image, so into the format you had,

**[00:34:06]** photorealistic, artistic, illustrative, whatever, converted.

**[00:34:09]** Exactly. And then basically put that into the video generation AI, into Kling,

**[00:34:12]** and said, take this end scribble, the starting scribble in the

**[00:34:16]** storyboard, and just make these 10 from it. But you haven't seen these images yet, have you?

**[00:34:19]** Right, I then said again, now run the 10 scenes

**[00:34:27]** we discussed overall, run them again in the style we

**[00:34:30]** want, so that I could also see whether it fits. Then I said, okay, just make

**[00:34:35]** these videos. In the videos I then noticed that some of the movements

**[00:34:39]** were off. For example, at one point people had to walk up a mountain, and then one group walked

**[00:34:42]** down the mountain while the other went up. There were little mistakes like that, which the AI makes

**[00:34:47]** when not everything is described sufficiently. On the other hand, it partly did very nice

**[00:34:51]** camera movements, really surprisingly good ones, where you wouldn't

**[00:34:55]** have to change anything. It's like when you have him build software and then ask him afterwards,

**[00:35:01]** oh, wait, we have this multi-user topic, and he says, did I already build that?

**[00:35:04]** Why are you boring me? Why are you boring me? He moves me along and makes movies.

**[00:35:10]** Yeah, yeah. And then I basically used another tool, also from the

**[00:35:16]** film industry. What they do afterwards in such cases, so that in these clips everyone

**[00:35:21]** knows what's happening, the camera operator knows which camera movements he should make,

**[00:35:25]** I can of course describe all of that in text. No, but in this case I

**[00:35:29]** again used the tool of visualization and had Claude create a kind of motion storyboard for the

**[00:35:37]** individual scenes, where, you have to imagine it like this,

**[00:35:41]** there are four, five or six images again on a single image, where it's described

**[00:35:45]** that the robot climbs over the chair, this group of people goes up the mountain,

**[00:35:53]** there's an arrow next to it that indicates that there's a movement of the

**[00:35:57]** people in that direction. Then there are a few instructions on where the camera should

**[00:36:01]** pan, all of that is embedded in these scribbles. But you have to tell it

**[00:36:04]** that these are instructions, otherwise it will probably draw the arrows, right?

**[00:36:08]** It does do that. It does it well. The things are just too rigid, right?

**[00:36:11]** According to capacity I tell so much and then I can just do it.

**[00:36:14]** Exactly, Claude handles that pretty well.

**[00:36:15]** Well, it kind of knows the drama.

**[00:36:18]** I actually sometimes specified a little camera movement myself, and then,

**[00:36:22]** because I didn't have much time, I used the trick of saying,

**[00:36:25]** and now for the transitions, think of similar camera transitions to the one I just did.

**[00:36:30]** And then it just does it very, very well.

**[00:36:32]** That means Claude basically prepares all of this with the help of the Creator.

**[00:36:36]** So, to summarize, there's a storyboard, there's the screenplay,

**[00:36:40]** the screenplay, there are the speakers' texts already recorded, there's the motion description

**[00:36:46]** for these individual scenes as black-and-white sketches, like you may perhaps

**[00:36:50]** have seen in our, if you've ever seen the production of a film like that,

**[00:36:53]** how a film is produced, the kind that used to hang on the walls

**[00:36:56]** back then.

**[00:36:57]** Maybe we'll take that on ourselves.

**[00:36:58]** We can do that too.

**[00:36:59]** And all of these things are basically, if you like, the prompt specification

**[00:37:06]** for the videos.

**[00:37:07]** Then Kreer goes there and basically uses this Motion Studio.

**[00:37:12]** I don't know exactly which parts of it it still uses, because I

**[00:37:17]** eventually said, okay, now you have everything, now I have to leave for

**[00:37:19]** training, I don't have time anymore, please finish it. And what happened was that I

**[00:37:25]** then looked at it again after training, though I don't think it finished before then, but after

**[00:37:28]** training I looked in again, watched it, and I have to say,

**[00:37:33]** with the last film I made, I was honestly really blown away myself,

**[00:37:40]** because it was a seven-minute film that I had cut together there,

**[00:37:44]** with background music, voice-over, and of course there were a few little AI slop things in it.

**[00:37:53]** Like a person walks through a house, or a shovel shows up again at a

**[00:37:57]** spot where it wasn't before. There are little details like that where you say,

**[00:37:59]** to make it truly professional, you'd have to put more work into it.

**[00:38:03]** But for the purpose I had, it was an impressive one-shot video at that moment.

**[00:38:09]** After that, all that was left was where I said, now just put everything together,

**[00:38:12]** it stitches everything together for me, and I could just take it and download it. Then I

**[00:38:16]** still spent another hour and a half or so touching it up a bit.

**[00:38:18]** Yeah, let Daddy have another go.

**[00:38:20]** Yeah, but I was also only kind of bragging a bit about having to do rework afterwards.

**[00:38:23]** Nice, I write some text and always look at a few things. But it's

**[00:38:27]** actually the case that you have to say, putting together a complete version of a

**[00:38:31]** ten-minute animated film like this one, in the last

**[00:38:34]** interaction where I did it, if you added it all up,

**[00:38:38]** cost me two and a half hours of my time. Yes, and that's just...

**[00:38:41]** Token value? Token value is always the thing where the token values are sometimes

**[00:38:46]** calculated differently. By the way, all figures are only very rough.

**[00:38:49]** I'd say, with, I can say now, with Crayer, this, this

**[00:38:53]** ten-minute clip cost me about 60 euros.

**[00:38:55]** That's probably in no proportion at all to what else you'd otherwise show of ours.

**[00:39:00]** You otherwise couldn't do that, not in that time alone.

**[00:39:03]** And also, importantly, because I used these tricks.

**[00:39:07]** A few weeks ago I made another video.

**[00:39:09]** That cost me 200 euros.

**[00:39:11]** Because there I didn't use these tricks with the storybook and so on.

**[00:39:15]** Instead I always had the clip rendered directly.

**[00:39:19]** I know what I want, after all.

**[00:39:21]** Exactly. And then I saw the clip, but that doesn't work.

**[00:39:23]** Clip again from scratch. So I produced a great many video clips back then, which

**[00:39:28]** of course cost an insane number of tokens. This time the workflow was

**[00:39:32]** already much more optimized, because I said, first give me these scribbles,

**[00:39:35]** first give me this motion, because I know the video, since I had already discussed the

**[00:39:39]** style with it, it will turn out well in the end when it

**[00:39:41]** does it. I no longer had to watch a video several times to judge

**[00:39:44]** whether it was a good result, but instead I actually rather

**[00:39:47]** the conceptual level first together with Claude and Krea,

**[00:39:50]** and then afterwards, basically from the conceptual text, writing, motion, description, character,

**[00:39:57]** had already seen the character, made an image of all the characters, so that you can see all the characters

**[00:40:01]** next to each other, and then, as a complete package, hand that over to the video AIs, basically, first to

**[00:40:06]** hand over. I like that at the end, let me say, we have something like a guide,

**[00:40:10]** right, so the beginning was the derivation, the end was the guide, but I still have

**[00:40:15]** three questions at the end. Yes, I hope the three questions occur to us all, otherwise... Are you only doing two or four?

**[00:40:20]** I'm already doing two, right? Yes, exactly. The first is, that means, because you worked with the project folder, can you have it recreate a few scenes?

**[00:40:27]** Is that a yes? Well, the project folder is basically, for me, really only in Claude right now.

**[00:40:34]** The project folder in Claude is for me simply this, I can't even say anymore whether it's via Memory or Skills,

**[00:40:41]** it's the place where I feel Claude understands me best right now when I'm enjoying videos.

**[00:40:45]** What I meant was, if you say, okay, I don't know, here a little man is frozen to the door,

**[00:40:49]** I redo this scene, and then it knows, yes, I have everything here, I have all the

**[00:40:53]** stuff, I have all the snow stuff.

**[00:40:55]** Exactly, it knows that via the name, it can assign it via the name, because it then

**[00:40:59]** knows itself what the images are called, and sometimes it even tries to give the images

**[00:41:02]** decent names right away, out of Krea and so on, it did that for me.

**[00:41:05]** Because they were, for example, we didn't download them, they

**[00:41:08]** were still sitting in Krea, some of those things you can look at,

**[00:41:11]** some it also says it can't see at first, because they're still in Krea

**[00:41:14]** and the creator doesn't release them, then sometimes you basically have to go and say okay,

**[00:41:17]** here is, for example, this scribble, that looks good, but paste it into the chat once, and

**[00:41:22]** then it basically has it too. Then you said you can't get high resolution with MCP,

**[00:41:26]** so you download it by hand, and who puts it together then? Well, I was

**[00:41:31]** lazy at that moment, I ended up taking a version that was still

**[00:41:34]** sufficiently high-res, it wasn't perfect, it wouldn't have been good for a

**[00:41:40]** huge projector thing or something like that. Yes, you could basically have done that,

**[00:41:44]** Claude first suggested that you just stitch it together yourself in QuickTime

**[00:41:49]** or in other tools, so that's not the difficult part. Then you could export, like, three,

**[00:41:52]** four snippets somehow, and just put them one after another.

**[00:41:56]** Then these topics come into play, which Claude naturally has to think about, and it then does that

**[00:42:00]** also, so that it... it figures out intersection points where both music as well as

**[00:42:06]** speaker and cut come together. That would be the next step. It does that, it does that on its own.

**[00:42:13]** Among other things, there were sometimes slight stutter moments in there, where it would occasionally

**[00:42:17]** have a freeze frame or something like that in the video generation. I told Claude about that, and Claude built itself

**[00:42:22]** some kind of code tool to then check these videos for whether there are any

**[00:42:27]** changes from one frame to the next that are missing. So from that it concludes,

**[00:42:33]** There must be a freeze frame here somehow, which isn't normal.

**[00:42:36]** I belong to the camp of Apple fans.

**[00:42:41]** And part of that is that I really like using their hardware and really like using their software.

**[00:42:45]** And at some point I sat down and bought Final Cut,

**[00:42:48]** back when it wasn't a subscription but a fixed price.

**[00:42:51]** And so you had a not exactly cheap piece of video editing software.

**[00:42:53]** But I opened it and closed it again.

**[00:42:55]** That would be far too complicated.

**[00:42:57]** And why am I telling this?

**[00:42:59]** Because this whole thing here about cutting videos together,

**[00:43:01]** I did with Final Cut, well, not me, but Claude with Computer Use.

**[00:43:08]** Yes, I had told it that once for a project of mine: here are all the things,

**[00:43:12]** take a look, I'd like an audio track, a video track, a rock-paper-scissors track,

**[00:43:15]** take a look, do it so that the transitions and everything, and some of them

**[00:43:20]** still had a small image glitch at the end at the start/stop frame, where they

**[00:43:23]** had somehow advanced another 3 milliseconds, and you'd

**[00:43:26]** see something like a gamepad in the hand or something. And it

**[00:43:29]** actually found that and then, in Final Cut via Computer Use, that is,

**[00:43:33]** we learned last time, Computer Use, what does that mean? Well, Computer Use

**[00:43:37]** means you still have a keyboard and mouse, but the AI looks at the screen,

**[00:43:42]** the AI controls the mouse, right click, left click, and the AI controls the keyboard and basically

**[00:43:46]** operates your computer. It's maybe not as fast as you, as of today, but quite

**[00:43:51]** accurate. That's just fascinating when that's combined with it. That would now be

**[00:43:55]** would have been another option too. At the moment Claude actually even

**[00:43:57]** suggested that it could carry this out itself on the computer. I decided against it, though,

**[00:44:01]** because it wasn't necessary in this case, but you could also keep working like that,

**[00:44:03]** saying, okay, these video generation tools basically only allow

**[00:44:09]** a certain frame rate, a certain resolution, for a certain

**[00:44:13]** number of seconds. So you just have to see that you perhaps download that

**[00:44:17]** and then simply edit it together on your own computer, either by hand yourself

**[00:44:21]** with the tools of your choice or, basically, as you described it, just do it with the AI,

**[00:44:24]** simply. I think we've given our listeners a few things to take away.

**[00:44:31]** You've heard about a few tools from Krea, KeyAI, Xfield, Kenda. You've heard that it works with

**[00:44:39]** prompts in the terminal, but also in applications. You've heard that you should be careful

**[00:44:46]** what you use it for. But that's the same for software and video. Don't do anything

**[00:44:52]** without people's consent, don't do anything that gets you into legal trouble

**[00:44:58]** of any kind.

**[00:44:59]** But with all these rules and resolutions, you can build things with it that I

**[00:45:07]** would never have managed without AI, that probably many of you, I don't want to deny anyone their

**[00:45:11]** expertise, I also don't want to say that you don't need that expertise,

**[00:45:16]** but I do want to say that you have the possibility to do things with it that

**[00:45:20]** weren't possible before. And if it helps to put a smile on other people's faces,

**[00:45:25]** if it helps to recognize people's achievements, if it helps to contribute to the right

**[00:45:31]** moment, to the emotional support of the moment, in a private

**[00:45:37]** setting, then those are things where I say, honestly, 60 euros invested in something

**[00:45:43]** handmade, because it's hand-prompted, thought up by you, we're back at our

**[00:45:48]** last episode, where our colleague told us he had a book written by AI based on his

**[00:45:53]** elaboration of characters, story and so on. Then that's, I think, nothing objectionable.

**[00:46:00]** In that respect, I'd like to tease the next episode. In the next episode we

**[00:46:05]** want to tell you a little about what happens if you received great gifts for

**[00:46:09]** Christmas that maybe don't work the way you'd like them to,

**[00:46:12]** or maybe you were given something for Christmas many years ago

**[00:46:16]** that doesn't work anymore today, because it's no longer supported or whatever.

**[00:46:19]** And can do cool things with it.

**[00:46:20]** Maybe you can already follow the teasers; that's simply down to this.

**[00:46:23]** We also met up for physics in that room I just mentioned.

**[00:46:27]** We're seeing each other right now and are already recording the next episode too,

**[00:46:30]** so that you're well supplied over the Christmas episodes.

**[00:46:33]** Jens, do you want to add anything about the trade fair?

**[00:46:34]** Otherwise I'd move on to the outro now.

**[00:46:37]** You didn't see it, not only because this isn't a YouTube podcast,

**[00:46:40]** but because you're not standing in the room with Jens.

**[00:46:42]** Jens shook his head.

**[00:46:44]** From the side, Jens, thanks for the insights into video generation.

**[00:46:46]** You're welcome.

**[00:46:47]** I still need to try out some of the concept over the weekend.

**[00:46:51]** I hope you liked it and had fun.

**[00:46:54]** I'm also very curious how the sound will be

**[00:46:56]** when we record in the same room with new microphones.

**[00:46:58]** But unfortunately we'll only notice that afterwards.

**[00:47:00]** If you liked the episode, leave a star.

**[00:47:02]** If you liked the episode, feel free to leave more than one, yes.

**[00:47:04]** If you can give five stars, I'd go for five, if that's possible.

**[00:47:08]** If you're listening to the episode via the web player, take a look around.

**[00:47:11]** There's Spotify, Overcast, whatever all those things are called,

**[00:47:16]** we have all kinds of support out of the box,

**[00:47:19]** or rather, you can also subscribe to the RSS feed there.

**[00:47:22]** We also have a channel on YouTube.

**[00:47:24]** And yes, tell your friends, acquaintances, and colleagues about it.

**[00:47:29]** If you don't like the podcast, tell the people

**[00:47:31]** you don't like, whatever.

**[00:47:33]** Help us become better known, so that image and video AI refuses

**[00:47:38]** to make us run into our own videos.

**[00:47:39]** And with that, I'll say goodbye, until next time.

**[00:47:42]** Ciao, Jens.

**[00:47:42]** Ciao, Mark.

**[00:48:09]** Something to smile about and, above all, to help you join the conversation.
