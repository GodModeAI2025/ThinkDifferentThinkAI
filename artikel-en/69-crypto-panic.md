---
folge: 69
titel: "Crypto Panic: When AI does the maths, the locks have to be replaced"
bildtitel: "New locks"
kicker: "Feature article on the episode"
podigee: "https://think-ai.podigee.io/69-crypto-panic"
---

# Crypto Panic: When AI does the maths, the locks have to be replaced

*For years the quantum computer was seen as the big threat to encryption. Now AI is calculating so fast on ordinary hardware that the deadline for switching is moving closer.*

By Mark Zimmermann

In March 1956 the logician Kurt Gödel wrote a letter to the seriously ill John von Neumann. After a few lines of get-well wishes he turned to mathematics. If a machine could find proofs not by brute force but in a few steps, the mental work of a mathematician on yes-or-no questions could be replaced almost completely. In passing he asked how quickly one can actually determine whether a number is prime. That question later became the P versus NP problem.

Seventy years on, this is no longer a thought experiment. In episode 69 Jens and I talk about what it means when AI solves mathematical problems faster than experts can follow the solutions. In the end the question is less whether encryption has been broken. At the time of recording it has not. The question is how quickly new locks can be installed worldwide and who has to agree on them.

> **In brief**
>
> - AI has recently solved mathematical problems that experts worked on for decades, and the curve of solved problems is pointing steeply upwards.
> - Classical encryption relies on the fact that the product of two large primes cannot be factored in reasonable time. Until now only the quantum computer was considered a threat.
> - Warnings from security agencies and large providers are bringing the switch to post-quantum cryptography forward considerably. Nothing has been broken so far.
> - It is not only about secret messages but about digital signatures: bank accounts, software updates, the card terminal.
> - A bank can swap its method quickly. A distributed system like Bitcoin needs a worldwide community to agree first.

## Mathematics on a weekly schedule

Jens deliberately does not start on a dystopian note. When problems that generations of mathematicians have puzzled over are solved within a few weeks, that is good news first of all. Anyone who can run complex calculations faster makes progress in flow simulation, materials research or medicine that nobody dared to attempt before. Abilities that used to be reserved for a small circle of specialists are in principle open to anyone with enough computing power.

I have a chart in mind that is currently doing the rounds: the number of solved mathematical problems over time. For a long time little happens, and in recent weeks the line goes through the roof. We humans are bad at imagining exponential growth. That something is twice as fast tomorrow and four times as fast the day after is something even mathematicians probably did not see coming.

There is also a strange effect. Some solutions are available before humans understand why they are correct. The machine delivers the proof, and the experts are still working on the reasoning behind it. Still, it is not enough to hand a model a list of a hundred open problems and go and get a coffee. Framing the task and setting the goal still require expertise.

## Why prime numbers hold the internet together

The bridge to encryption is shorter than it sounds. Classical methods such as RSA multiply two large primes. The product is easy to compute, but from the product alone ordinary computers cannot get back to the two original numbers in reasonable time. Jens describes it as a letterbox into which anyone can drop a letter but which only one person can open. Communication, interaction and transactions on the internet rest on this principle.

The danger everyone had prepared for was called the quantum computer. It could tackle this kind of problem in such a parallel way that a computing time on the order of the age of the universe becomes a manageable period. The switch to new methods had therefore long been planned, with a time horizon of around 2035.

What is new is that warnings are now coming from a different direction. As described in the conversation, Elon Musk, the head of Cloudflare and the NSA, among others, have publicly called for a faster switch because the mathematical ability of AI on classical hardware could shorten the timetable. The dates mentioned are more like 2027 to 2029. Note: up to the recording of the episode, no encryption has actually been broken. The unrest is real all the same. According to Jens, Bitcoin lost around 15 percent in a single week.

What strikes me most: until recently, for me the quantum computer was the breakthrough that cures diseases, finds new materials and, yes, breaks encryption. Now a frontier model may arrive running on lots of graphics cards, on hardware you can buy, without cooling problems and with an interface we have known for decades.

## It is about more than secret messages

Encryption is only one half. The same mathematical methods sit inside digital signatures. They prove that I am my bank's customer, that a transfer comes from me and reaches Jens, that a software update for a car, phone or computer is genuine and that the card terminal reports the right payment. If this trust disappears, it is no longer possible to prove digitally who did what.

Until now the answer to stronger attackers was simple: make the key longer. A few more teeth, and a burglar needs more time. This time that is not enough; this time the lock itself has to be replaced. The new locks are based on lattices in very many dimensions. Jens had his AI explain it like this: you stand in a vineyard in fog and have to find the nearest post. In two dimensions that is still possible. With hundreds of dimensions it becomes so laborious that even a quantum computer is expected to fail.

> ### Post-quantum cryptography: the new locks
>
> Post-quantum cryptography refers to methods that run on ordinary computers but are meant to be secure against attacks with quantum computers as well. The US standards body NIST published the first three standards in August 2024: ML-KEM for key exchange, and ML-DSA and SLH-DSA for digital signatures. ML-KEM and ML-DSA are based on lattice problems, that is, on the difficulty of finding a particular point in a high-dimensional lattice. Germany's Federal Office for Information Security (BSI) recommends hybrid methods for the transition, combining a classical and a post-quantum method. If one breaks, the other still protects. According to the BSI, classical asymmetric methods should no longer be used on their own from the end of 2031, and from the end of 2030 for highly sensitive applications. In December 2026 the agency, citing recent developments in AI, advised a swift switch. A special role is played by the pattern "store now, decrypt later": anyone recording encrypted traffic today can read it once the method falls. That is why the switch already matters for data being transmitted today.

## A bank switches, Bitcoin has to agree

How hard the swap will be depends on who decides. A bank chooses its own method and can, if necessary, switch overnight. A distributed system like Bitcoin runs on computers all over the world. There a global community first has to agree on a new standard, which explains why cryptocurrencies in particular are nervous.

We know from other fields that agreement takes time, from the charging plug for electric cars to the format war between VHS, Betamax and Video 2000. With encryption there is an additional difficulty. If a provider overseas announces that a new method has now been agreed, that message arrives through exactly the channel whose trustworthiness is in question.

Bear in mind, too, that in the West the situation rests on few shoulders. Amazon, Microsoft, Apple, SAP, Oracle and Cloudflare cover a large share of systems. That makes a fast swap possible, because a few providers can move a lot. But it also makes it delicate, because one mistake hits many at once. On top of that, attackers need less knowledge today than they used to. Models without safeguards are freely available online, and anyone who invests enough in hardware can run them at home. The baker around the corner will not secure his system on his own. He still depends on banks and payment providers swapping keys quickly in the background.

## Local, private, on your own network

At the end the conversation looks ahead, away from the formula of everything. For most everyday tasks, such as matching a thousand invoices against a thousand orders, nobody needs a frontier model. Small models such as Bonsai now run locally on the iPhone. Amazon has presented a new model that performs well in first benchmarks, and Ollama can now also be connected to the ChatGPT and Claude interfaces. That makes switching between a cloud model and your own model within the same application easier.

Over the Christmas period I plan to expand my second brain on the Mac mini. It is pleasant that my agents know a lot about me, but as long as the data sits in someone else's cloud, there is an aftertaste. After this episode another thought comes on top: the archive at home should be secured with the new locks from the start.

## Conclusion

The crypto panic of these weeks is not news of a successful break-in. It is a reminder that the timetable for replacing the locks no longer depends on the physics of quantum computers but on the pace of AI. Anyone who encrypts data with a long lifetime, uses signatures for software or payments, or runs systems that should still be running in five years should start the inventory now: where is which method in use, who can replace it, and how long will that take?

In 1956 Gödel asked whether a machine could replace the mental work of a mathematician. The answer is arriving in instalments, and part of it concerns the foundation on which we trust digital systems. We may celebrate the fact that humanity has managed to build something like this. We still have to replace the locks.

---

The full episode: [Crypto Panic](https://think-ai.podigee.io/69-crypto-panic)
All episodes with full transcripts: [Think Different. Think AI. Archive](https://thinkdifferentai.de/)
