<img src="./clock/now.svg" width="100%" alt="A yellow split-flap clock stuck on Friday, 17:42. The production light is blinking red.">

# It's always Friday, 17:42 here.

You're the engineering manager. Your jacket is already on. Checkout has just started returning errors, and eleven people are typing in the channel.

There are ten ways this evening can end. Get everyone home. The clock keeps score.

### What do you do?

<details>
<summary><b>Roll back the last deploy</b></summary>
<br>

> It went out at 17:31. The title is "small fix". The diff is +1,204 −9.
>
> <details>
> <summary><b>Press the button</b></summary>
> <br>
>
> > Errors fall to zero in four minutes. The channel goes quiet, then somebody posts a parrot.
> >
> > <details>
> > <summary><b>Say thanks, write three lines about it, close the laptop</b></summary>
> > <br>
> >
> > > <img src="./clock/fri-1804.svg" width="300" alt="Friday, 18:04">
> > >
> > > **Ending 1 of 10: The boring one**
> > >
> > > Nobody will ever tell a story about tonight. That was the job.
> >
> > </details>
> >
> > <details>
> > <summary><b>Find out who approved a deploy on a Friday</b></summary>
> > <br>
> >
> > > <img src="./clock/fri-1920.svg" width="300" alt="Friday, 19:20">
> > >
> > > **Ending 2 of 10: The mirror**
> > >
> > > You did. 17:29. "LGTM 🚀"
> >
> > </details>
>
> </details>
>
> <details>
> <summary><b>Ask what is in it first</b></summary>
> <br>
>
> > Among other things, a migration that drops a column. Rolling back the code will not bring the column back.
> >
> > <details>
> > <summary><b>Roll back anyway</b></summary>
> > <br>
> >
> > > <img src="./clock/sat-0312.svg" width="300" alt="Saturday, 03:12">
> > >
> > > **Ending 3 of 10: The column**
> > >
> > > The code came back in four minutes. The column came back from a backup, one table at a time. You now know the sound your building makes at three in the morning.
> >
> > </details>
> >
> > <details>
> > <summary><b>Stop, and call the person who wrote it</b></summary>
> > <br>
> >
> > > <img src="./clock/fri-1847.svg" width="300" alt="Friday, 18:47">
> > >
> > > **Ending 4 of 10: The checklist**
> > >
> > > They kept a copy of the column. The migration checklist told them to. You remember that checklist: everyone complained about it, for weeks, mostly to you.
> >
> > </details>
>
> </details>

</details>

<details>
<summary><b>Open the code and fix it yourself</b></summary>
<br>

> You last touched this service in March. Docker would like to install an update.
>
> <details>
> <summary><b>Push a hotfix straight to main</b></summary>
> <br>
>
> > <img src="./clock/fri-2358.svg" width="300" alt="Friday, 23:58">
> >
> > **Ending 5 of 10: The hero**
> >
> > Checkout works! Login does not. You are on hotfix number six, and the team has learned that when things break, you will be along shortly.
>
> </details>
>
> <details>
> <summary><b>Hand the keyboard to whoever is on call</b></summary>
> <br>
>
> > <img src="./clock/fri-1820.svg" width="300" alt="Friday, 18:20">
> >
> > **Ending 6 of 10: The bottleneck**
> >
> > They found the bug ten minutes ago. They were waiting for you to stop typing.
>
> </details>

</details>

<details>
<summary><b>Get everyone on a call</b></summary>
<br>

> Fourteen people join. One is sharing the wrong screen. A director asks for an ETA.
>
> <details>
> <summary><b>Give an ETA</b></summary>
> <br>
>
> > <img src="./clock/fri-2115.svg" width="300" alt="Friday, 21:15">
> >
> > **Ending 7 of 10: Twenty minutes**
> >
> > You said "twenty minutes". It was the only thing anyone wrote down, and you got to say it nine more times.
>
> </details>
>
> <details>
> <summary><b>One person fixes, one writes updates, everyone else goes home</b></summary>
> <br>
>
> > <img src="./clock/fri-1831.svg" width="300" alt="Friday, 18:31">
> >
> > **Ending 8 of 10: The small room**
> >
> > Twelve people leave, relieved. The two who stay can finally hear each other think.
>
> </details>

</details>

<details>
<summary><b>Touch nothing. Drink a glass of water.</b></summary>
<br>

> You drink it slowly. ([I made an app for this.](https://github.com/mattiamalonni/water)) At 17:46 the graph comes back down, all by itself.
>
> <details>
> <summary><b>It fixed itself. Close the laptop.</b></summary>
> <br>
>
> > <img src="./clock/mon-0901.svg" width="300" alt="Monday, 09:01">
> >
> > **Ending 9 of 10: The sequel**
> >
> > Same alert. Same graph. More people watching. Things that fix themselves also break themselves.
>
> </details>
>
> <details>
> <summary><b>Write a ticket: "It recovered and we don't know why"</b></summary>
> <br>
>
> > <img src="./clock/fri-1755.svg" width="300" alt="Friday, 17:55">
> >
> > **Ending 10 of 10: The honest ticket**
> >
> > Nobody gets home earlier than this. On Monday someone rested reads the ticket and finds the cause before lunch. "We don't know" turned out to be the most useful sentence of the week.
>
> </details>

</details>

<br>

## Meanwhile, outside the incident

I'm **Mattia Malonni**, an engineering manager. I work on technical strategy, developer experience and sustainable delivery, or in other words, on making 17:42 a time when nothing happens.

I also still build things, most of them small:

- **[Chat for OpenCode](https://github.com/mattiamalonni/chat-for-opencode)** puts an open-source coding agent in the VS Code sidebar, and it asks before it touches anything.
- **[Water](https://github.com/mattiamalonni/water)** reminds you to drink some. It's a tiny native app in Rust, with no account and no network.
- **[Skip Microsoft Safe Links](https://github.com/mattiamalonni/skip-microsoft-safe-links)** skips the "Checking link..." page, so a link opens when you click it.
- **[sequelize-bcrypt](https://github.com/mattiamalonni/sequelize-bcrypt)** hashes passwords in your Sequelize models, so you can't forget to.
- **[black-friday](https://github.com/mattiamalonni/black-friday)** tells you when Black Friday is. That's the one Friday when 17:42 is worse.

Got an ending I missed? [Tell me on LinkedIn](https://www.linkedin.com/in/mattiamalonni/). Any day but Friday.
