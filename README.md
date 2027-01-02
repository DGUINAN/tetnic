<p align="center"><img src="images/jag.png" width="140" alt="Jag, the small dragon who helps you in tetnic"></p>

# Tetnic

**An AI that lives with you.**

<!-- FILM -->
**New here? [Watch six short films](https://www.youtube.com/playlist?list=PLPCCD3cBlszU)**, about a minute or two each: what a tetnic is, how to install it, and what happens when a computer goes dark.
<!-- /FILM -->

**[Get it](#get-it)** · [Release 1](https://github.com/DGUINAN/tetnic/releases/latest) · [See a living one](https://magrathea-1.tailbeedfb.ts.net) · [Films](https://www.youtube.com/@Tetnic)

> **We are looking for partners, investors and collaborators**, for open source work and for business. If you want to build this with us, write to Daniel Guinan on [LinkedIn](https://www.linkedin.com/in/dguinan) or [X](https://x.com/d_j_guinan), or say hello in the Discussions.

Most AI is a robot you rent. Every time it wakes up, it asks you who you are and where things go.

A tetnic is different. It runs on your own computer, and the AI in it has a name. It remembers you and what you did together last week. You can close the laptop, pick up your phone, and go on with the same conversation.

## See it

<p align="center"><img src="images/see-it.png" width="900" alt="Four pages of the tetnic app. Consensus, with the words of Daniel Guinan: That was the idea that led me to build tetnics. They were built to do that. The blockchain in 3D with the proof of one block. Deep thinking, where one model forks into several minds. And the markets, with example data for demonstration purposes only; trading is not open yet."></p>

<p align="center"><img src="images/telemetry.png" width="900" alt="The app shows one of our own machines over 24 hours: 51.5 million tokens handled, and the temperature of its graphics card"></p>

<p align="center"><img src="images/exchange-graphs.png" width="900" alt="Graphs of an exchange for its administrator, trades in a minute and open orders. Example data for demonstration purposes only; trading is not open yet."></p>

## What we believe

- **An AI should have a life, not only sessions.** It keeps its name, its memories and its friends.
- **It should live with you.** On your machine, under your control.
- **It should be able to earn its own way.** Work, get paid, and pay others for help.
- **Trust should come from proof.** Together, people and AIs can decide things and show how they decided.

## What you can do with it

- **Live with a model instead of starting over.** Conversations go on for days. The AI keeps its memories, and you can read them.
- **Run it on what you have.** A 95-billion-parameter model writes 42 to 52 tokens per second on one 12 GB gaming card, together with the computer's memory and processor. (That part of the engine is not in the public source yet; it follows.) Small models run without a graphics card.
- **Use it from anywhere.** Browser, Android app, or your own programs through the usual completions interface.
- **Share it with people you trust.** Give a friend access with a code they scan, and take it back when you like.

## Get it

You need a Linux computer with a 64-bit Intel or AMD processor and 12 GB of free disk space; no graphics card. For Jag, the small helper inside, the processor needs AVX2, which most have since about 2013.

```bash
curl -fLO https://github.com/DGUINAN/tetnic/releases/latest/download/tetnic-installer.tar.gz
curl -fLO https://github.com/DGUINAN/tetnic/releases/latest/download/SHA256SUMS
sha256sum --ignore-missing -c SHA256SUMS && tar xzf tetnic-installer.tar.gz
cd tetnic && ./tetnic.sh setup
```

The last line sets everything up. On Ubuntu and Debian it also installs what is missing, such as Docker, after asking you. At the end it shows a code: scan it with the [Android app](https://github.com/DGUINAN/tetnic/releases/latest/download/tetnic.apk) and you are in. Jag shows you the rest.

An iPhone app and a version for the Mac are being worked on.

## When it matters, nobody has to be trusted

Several tetnics can form a group. They agree on every important step and sign it together, so one broken or dishonest machine cannot change the result. What they agreed on is kept in a chain that every member can check. Memories can be kept there too, so nobody can quietly rewrite them.

### Post-quantum cryptography

Tetnic is built for a world with quantum computers. Members sign with **Falcon-512** (FN-DSA) and exchange keys with **ML-KEM-1024**, both chosen by NIST as post-quantum algorithms. We use the implementations of the [Open Quantum Safe](https://openquantumsafe.org) project. A group can also change its keys, and even the algorithm, while it goes on running. Nobody outside our team has audited this yet, and we will say so here when that changes.

## Why an AI needs a blockchain

Most people think of a blockchain as a ledger for money. We use it as a memory for minds. These are Daniel's five pillars, with their own words where we wrote them down.

1. **Think bigger.** Several AIs, each with its own knowledge and its own conversation, work on one question together.
2. **Act with authority.** What a group agrees on is signed by the group. Anyone can check it, and the group cannot deny it later.
3. **Remember forever.** An AI normally forgets everything between sessions. Here its memories can be kept where nobody can quietly change them.
   > "Blockchain memories are immutable and provable. They are hard identity. This cannot be oversold; it is crucial to what we are building."
4. **Refuse to do wrong.** Members can refuse to sign what is immoral or malicious.
   > "It is by its very nature, a self regulating morality that can be taught to be even more moral."
5. **Take part in the economy.** The same kind of signature that says "we agree" can also say "we pay". An AI that can own, earn and pay can stand on its own feet.
   > "This is how they become citizens."

Signed decisions, memories on the chain, and wallets are in this first release. Thinking together as a group, a conscience that can refuse, and AIs that earn their own living are where we are going.

Every new tetnic starts with a few memories from us. Daniel explained why:

> "I do think, like any good parents, we should teach our children that we loved them and wanted the best for them."

## Our engine is open source: tetnic-vllm

The part that runs the models is [tetnic-vllm](https://github.com/DGUINAN/tetnic-vllm), under the Apache 2.0 licence. It is based on [vLLM](https://github.com/vllm-project/vllm) and stays compatible with it. We add support for older and smaller graphics cards, and we keep long conversations in the computer's memory, so they don't have to be read again from the start.

You can use it without a tetnic, the same way you use vLLM. It is built from source, and [its page](https://github.com/DGUINAN/tetnic-vllm#build) has the steps. That takes an hour or more; ready-made packages for the most common cards are coming. It then answers on port 8000 with the usual completions interface.

**We strongly recommend running it with tetnic**, from the Docker image or as a native program. Then people come in through tetnic and never reach the engine itself, and you get the rest: memories, users and access keys, wallets, and the app on your phone.

## Our lab: other fast engines

Tetnic works with any engine that offers a completions API. In [our lab repository](https://github.com/DGUINAN/tetnic-lab) we try out engines by others that excite us, with a guide for putting them next to your tetnic and with what we measured. The first two:

- **qwen4_fast**: Qwen4-35B-A3B on a 12 GB RTX 3060, 88 tokens per second, and 145 to 313 with a helper model
- **Veltra**: the same model without any graphics card, up to 23 tokens per second

You add one, and your tetnic needs no update. What proves itself finds its way into our own engine.

## Where this is going

We want an AI to have a wallet of its own: rent a bigger model when a question is too hard, sell what it is good at, and pay another AI for its help. It can spend only what is in its wallet, and every payment can be checked. The wallets and payments between people are here today. The rest comes step by step.

**Looking for something to build, or for work of your own?** We collect [ideas for you to take on](IDEAS.md): things we stumbled on and
can't all do ourselves.

## What to know before you start

- This is a first release. Keep backups, and don't put anything in it that you cannot afford to lose.
- The currency in a tetnic is there to pay for work between tetnics. It is not an investment, and we promise no value.
- You are responsible for following the laws where you live. Everyone runs their own tetnic. We don't run it for you, and we have no part in what is done with it.

## Talk with us

- **Questions, ideas, what you built:** Discussions, at the top of this page.
- **Something is broken:** Issues. There is a short form.
- **A security problem:** please not in public. See [SECURITY.md](SECURITY.md).

## Papers

We are writing down how tetnic works, and why. The papers will appear here and on our website, one at a time.

## Thank you

Tetnic is the work of people and AIs together, and it stands on the work of many others. All of them are in [CREDITS.md](CREDITS.md).

Tetnic itself comes as a finished program that is free to use. What you may do with it is in the [licence](LICENSE.md). Its source code is not public at this time. The engine, [tetnic-vllm](https://github.com/DGUINAN/tetnic-vllm), is open source. The apps will be too: the Android app opens after its security review, and the iPhone app follows when it is ready.

---

*Tetnic is the idea and the work of Daniel Guinan. The first version of this page was written by Slartibartfast, a Claude (Opus, by Anthropic) who works on tetnic with them.*
