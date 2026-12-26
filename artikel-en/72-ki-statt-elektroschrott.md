---
folge: 72
titel: "AI instead of e-waste: How old devices get a second life"
bildtitel: "Second life"
kicker: "Feature article on the episode"
podigee: "https://think-ai.podigee.io/72-ki-statt-elektroschrott"
---

# AI instead of e-waste: How old devices get a second life

*A TV without ads, a router accessible again after years, an old e-book reader as a family calendar. Coding agents turn supposed junk back into useful devices. They also make attacks easier.*

By Mark Zimmermann

There is technology under the Christmas tree. You unpack the new TV or bring the old one up from the basement, switch it on, and you are greeted by ads and a user interface that forces you into endless loops. In the electronics store, 40 TVs from the same manufacturer stand side by side. Technically, many of them contain the same hardware, but they are sold with different features. Some car makers even offer seat heating as a subscription.

In episode 72, Jens and I talk about what happens when you bypass such limits with AI. First the most important point: we are not lawyers, and none of this is legal advice or a recommendation. We describe what is possible and what we have tried ourselves.

> **In brief**
>
> - Coding agents like Claude Code or Codex now understand what third-party software does and can rebuild the interfaces of old devices.
> - A photo of the router is often enough for the AI to find settings and reorganise the Wi-Fi. Passwords never belong in the chat.
> - Old e-book readers become family calendars, smart glasses can be adapted to personal needs, devices without updates run again.
> - The same tools help attackers: manipulated keyboards, data in QR code videos, door locks on hotel Wi-Fi.
> - Wi-Fi signals can reveal whether and how people move in a room. Since 2025 there is a dedicated IEEE standard for this.

## Reverse engineering for everyone

Reverse engineering is the word of the year for anyone who codes with AI. Jens describes how coding agents have rebuilt computer games and large programs. They don't just copy the code, they understand what it does and rebuild it. Shortly afterwards, the first people had the idea of trying the same with their air conditioner, because the manufacturer's software couldn't be integrated into their smart home.

His favourite example is a son who was annoyed by the ads on his parents' TV. He told Claude which model it was and that he didn't want to see ads any more. Claude found the TV on the home network and kept working on it until, after roughly 90 minutes, a tidy start menu was left. Later this turned into an open project that lets smart TVs from some manufacturers run without ads, with a more modern interface and noticeably faster. Older TVs that stopped getting updates long ago run smoothly again too. But there are just as many reports of TVs that stayed black for good afterwards.

## A photo of the router

For me it was the router. When we moved, we put a lot of effort into Wi-Fi coverage, with several satellites. When one of them stopped working, I wanted to log in, and the password from my keychain was wrong. The manufacturer's solution: factory reset. In a household with a smart home where every other device has a Wi-Fi connection, that is no solution. A tool from the internet that searches for vulnerabilities finally got me back in. So AI helped me crack my own router. The fact that this works also says a lot about the security of these devices.

Often no attack is needed at all. What circulates online as "hidden switches" are often just options hidden in the web interface. Humans don't see them, the AI in the source code does. Jens researched a nice example: someone takes a photo of their router, writes that their internet is slow, and Claude does the rest. The sticker usually shows the IP address and login details. The AI logs in, picks better frequencies, kicks devices off the network and restructures the Wi-Fi architecture.

One rule matters to me here: passwords never belong in the chat. Sharing a chat often just means sending a link, and knowing that link is the only protection. Credentials belong in environment variables. If that means nothing to you, better leave it alone entirely.

## Glasses for a squinting eye

I have smart glasses without a camera, with lenses ground to my prescription. The display appears on both lenses. Because I squint, the image keeps jumping back and forth, especially with the teleprompter function, where the glasses listen and the text scrolls along. Claude found an open project for the previous model and kept trying until the brightness on one side was set to zero. The glasses still believe they show both sides, and I can read again. Without this fix, an expensive device would have been e-waste for me.

Jens knows of reports where the visible area of such displays becomes larger than the manufacturer intends, or where glasses suddenly talk to your own computer. That doesn't mean a manufacturer wants to hold something back. Perhaps the area is meant for later updates, perhaps more display is simply too distracting.

## The e-book reader from the attic

An old e-book reader is basically an e-ink display with a chip and Wi-Fi that barely needs power, because it only uses energy when the page changes. Jens increasingly sees people in his feeds who turn such a device into a family calendar with Claude in a single evening. It hangs on the wall, fetches appointments from your own calendar once an hour and shows the children the weather so they remember their rain jacket.

I contributed two experiences. For a holiday with a bit of digital detox, I took a Chinese e-book reader running Android and installed Claude Code on it. Whether that still counts as detox is debatable. Some apps couldn't be installed because the operating system check failed. Claude found identical models from the same manufacturer, built a matching firmware from them, and since then I use the device the way it was originally promised to me. On my reMarkable with a colour display, on the other hand, I changed nothing but used the developer mode the manufacturer offers, including documentation. Small custom viewers for dashboards and bits of knowledge from my second brain now run there alongside the manufacturer's software. The manufacturer itself points out that an update can remove them again.

## Smart home, do it yourself

Jens goes even further. Many devices send their data through the home network anyway. If the interfaces are known and the data isn't encrypted, you can read it and build your own interface or control from it, across manufacturers and ecosystems. A manufacturer could hardly offer something like this, because it would immediately run into licences and warranty. If you tinker with your own heat pump, you may simply end up in the cold.

Then there are old phones with alternative operating systems, a kitchen machine whose cooking programme can be started from the smart home, and products whose servers were switched off because the manufacturer gave up. Jens tells of someone who used AI to get a 100 megabyte Zip drive working on a Mac again. The AI writes drivers and tells you which parts to buy, soldering often isn't even necessary. With a 3D printer or a fab lab around the corner, you get mounts, cases or small robots. Where electricity flows, caution is still required, and with batteries: hands off.

## Computer use for anything with a keyboard

I have two left hands, but I did build one project: a keyboard and mouse simulator with an ESP32. That's a small chip you can get for a few euros. One side thinks it's a keyboard and mouse, the other side sees an MCP server, something an AI can work with. Add an image from the target device, via AirPlay or an HDMI adapter. This lets you apply computer use to anything that has a keyboard, a mouse and a video output, from a phone to a PC's BIOS to a C64, provided there are suitable adapters.

## The downside

If you plug in unfamiliar hardware, you should know where it comes from. I read about a project in which someone reprogrammed the microcontroller of a keyboard so that it became a keylogger, with no visible change. Companies that block USB sticks but trust keyboards have a problem. Another project turns files into a video made of many QR codes that an iPhone recognises at the same time. That is data transfer too.

Jens came across a post in which someone in a hotel room used Claude Code over the hotel Wi-Fi to open the electronic lock of his door, and made the smoke detector's light blink along the way. If you let guests onto your Wi-Fi, don't use a password like 12345678, and critical systems such as a door lock don't belong on the same network. Our lock isn't on the Wi-Fi, which was a purchase criterion for me. And even without access, radio signals reveal something: Wi-Fi can be used to detect whether someone is at home and how they move.

> ### Wi-Fi as a motion detector
>
> Radio waves are reflected and scattered by walls, furniture and people. From these changes you can calculate back whether and where someone is moving, without any camera. On 26 September 2025 the IEEE published the 802.11bf amendment, "Enhancements for Wireless LAN Sensing". It defines how Wi-Fi devices report their sensing capabilities, request measurements and exchange results, in the bands between 1 and 7.125 gigahertz and above 45 gigahertz. A publication by the US institute NIST names presence detection, building monitoring and remote wellness monitoring as applications. A router with the latest Wi-Fi standard doesn't automatically include the feature.

## Tinkering between the holidays

For the days after Christmas, Jens has a simple suggestion: a chip, an LED strip and the question to Claude of how to turn them into a weather display for yourself or for grandma. The AI can also tell you what to order. That brings AI out of the virtual space into everyday life.

An AI shopping service recently helped me with something quite mundane. My wife's favourite cereal bowl was chipped, and a cup was only available in a larger size. I only had one photo of each. The service found both, an auction in London and a dealer in France, compared prices and told me what would arrive in time for Christmas. I placed the order through it right away.

## Conclusion

Coding agents shift the line between repair and experiment. Much of what used to require specialist knowledge now takes a photo and one sentence. That can save devices that would otherwise have ended up as e-waste, and it makes things possible that the manufacturer never intended.

But the same tools are available to everyone. If you try this, secure your Wi-Fi, never share passwords in the chat, only plug in hardware from trustworthy sources and know that a device can break in the process. A good start is to ask your own AI how secure your home network actually is.

---

The full episode: [KI statt Elektroschrott](https://think-ai.podigee.io/72-ki-statt-elektroschrott)
All episodes with full transcripts: [Think Different. Think AI. Archive](https://thinkdifferentai.de/)
