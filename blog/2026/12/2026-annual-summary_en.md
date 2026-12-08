---
title: "2026 Year in Review"
description: "It's 2026 and I'm finally writing a year in review?!"
aiGenerated: "translate"
pubDate: 2026-12-21
tags: ["annual-summary"]
---

> So you're finally writing a year in review. Last year's was supposed to be out before New Year's, then before Lunar New Year, then by graduation. I was starting to think you were going by Martian years.

I put off the last two years' write-ups all the way to my master's thesis defense. I might as well do them in one go and write down what it was like living in Stockholm, working on my thesis, and looking for a job. Call it my 2025–2026 year in review and my graduation post rolled into one.

## Life in Sweden and at KTH

Before I moved to Scandinavia, I'd spent a lot of time wishing I could live there. I'd never been abroad in my life, and the travel bloggers and expats I followed made Nordic life look wonderfully laid-back. So I arrived with high hopes. A year and a half in Stockholm gave me a few things to gripe about.

First up, the malls downtown are tiny. Maybe it's just what I'm used to, but I expect a city's main shopping district to have at least one big mall. Central Stockholm has a few malls, all on the small side. Even KFC hasn't set up shop there. Most of the shops are strung out along the streets or in buildings of their own. There's plenty if you walk the whole of downtown, but I like to get everything in one stop. Having to hit half a dozen places is my idea of hell. For a big grocery run, I could head out to a warehouse store like Costco on the outskirts of town. Getting there takes ages, though, and then I'd have to haul everything home without a car.

Second, I ran out of things to do. I'm not much of a hiker, and I don't have the superhuman energy or scheduling skills to travel all over Europe while doing a master's. My entertainment options soon dwindled to three. I played video games, went out to eat, or got on the metro and got off somewhere at random to wander around. Eating out got expensive and depended on my friends having an evening free. I could only go exploring on the metro so often before the novelty wore off. Video games ended up getting most of my free time.

Third, the winters were rough. I arrived in summer, when Stockholm was lovely. The days were long and sunny, the weather was mild, even cool, and it didn't rain much. Then winter came, with short days and plenty of rain and snow. Some days I'd look out at three in the afternoon, see a pitch-black sky and snow on the road, and lose all desire to attend the lecture. The short days messed with my body clock, too. I lost count of how many times I forgot to cook dinner once “it's getting dark” stopped meaning “it's time to eat.” It was dark for so much of the day that my bedtime and wake-up time ended up all over the place.

As for the cost of living, which is probably what people are more curious about, it didn't bother me much. I had enough money.

After a couple of months back in China over the summer of 2025, I started getting tired of life in Stockholm. My attempts to find an internship or a job there kept going nowhere, which pretty much made up my mind to move home. Once my thesis was underway, I cleared it with my supervisor and made my escape back to China just before Lunar New Year.

## My Thesis and My Microsoft Internship

I mostly studied systems as an undergrad and took the high-performance computing track in my master's program. When it came time to pick a thesis topic, though, I wanted to try my hand at LLM research. I didn't have much of a background in machine learning or AI, so I asked my supervisor for something on the engineering or applied side. We settled on a benchmarking topic. Before I left Sweden, he emailed me about an opportunity to work with GitHub Copilot. I figured he'd scored us a free subscription or something. Turns out someone from a Microsoft vendor would be getting in touch. They'd hire me as an intern, and I'd do my thesis at Microsoft with the benchmarking team on GitHub Copilot.

Looking back, that internship was a sweet deal. My job was to work on my thesis with my advisor at Microsoft and my supervisor at KTH. About once a week we'd meet to talk through how things were going. No clocking in, no tight deadlines, pretty good intern pay, and the perks that came with working for a Microsoft vendor. My work account came with unlimited GitHub Copilot Enterprise. Linking my personal GitHub account got me unlimited Copilot Enterprise on that one too. Later I made a spare GitHub account to apply for GitHub Dual Access. Even the spare got unlimited Copilot.

I'm a little embarrassed by how little of consequence I did there, though. At our presentations, another intern showed us a pretty good-looking benchmark they'd built, along with some research they'd done on how different models performed on it. I felt like I'd spent my time wandering down dead ends, taken the greatest common divisor of all those attempts, and written it up as my degree project. Ah well. Another piece of academic junk churned out just to graduate.

## Internship Hunting && Job Hunting

My low point in 2026 was April and May, when I was applying for summer internships that might turn into full-time jobs. In hindsight, my strategy had a pretty big hole in it. I was aiming for backend or AI agent development roles. I should've applied more widely and got a few more interviews under my belt. Instead, I spent most of my time interviewing at Tencent WXG. I think I went through four teams there. I'd get knocked out around the third interview, then a week later another team would fish my résumé out of the pile and we'd do it all again. Getting my hopes up and getting knocked back that many times did a number on my confidence. By the fall recruiting season, I'd switched fields altogether.

That fall I mostly applied for compiler jobs. When I left my internship at Huawei in 2023 to apply for master's programs abroad, it never crossed my mind that I'd pick this stuff up again. My reasoning was pretty simple. Looking over the projects and internships on my résumé, the compiler work was the one thing worth talking about. The projects I'd cooked up for backend and agent roles were résumé fodder with all the originality and technical depth that implies. Going back to compilers seems to have worked out. Everyone was saying it was a rough recruiting season for the class of 2027 in the internet industry. I didn't send out all that many applications, but I came away with offers from two chip companies. The pay is a fair bit lower than at the internet companies, but so is the workload. A small company could be a much shakier bet. Then again, with LLMs and agents shaking things up for programmers, who knows how stable the jobs in the big internet companies are either? I'll leave a callback here and let it run in a few years.

## The LLM Shockwave

LLMs and agents worked their way into more of my life in 2025 and 2026 than ever before. As the models got better and agent harnesses matured, agents went from helping me do things to doing them for me. Sometimes they do a faster, better job if I keep my hands off. I used to review agent-written code carefully. These days I catch myself thinking, “The agent wrote it. The agent's going to maintain it. What am I reading it for?”

I used to get stuck whenever I had a fun idea or wanted something weirdly specific. The thought of writing the whole thing from scratch was usually enough to put me off. These days I can have an AI do the research, settle on a plan, and leave an agent chugging away at it. Then I run the thing and find out whether the idea's any good or whether it actually solves my problem. The biggest limit on my creativity these days is my wallet. That, or my AI subscription quota.

My homelab is where this has made the biggest difference. Anyone with a homelab knows the kind of thing we get up to. Some of it would send a professional's blood pressure through the roof. Weird setups breed weird requirements, so by now my homelab is running a whole collection of agent-written components that do oddly specific jobs. Take a recent project of mine, a sort of IoC for DNS that lets me configure DNS declaratively. I wanted the convenience of Tailscale's MagicDNS and had no desire to use MagicDNS itself, so I bought a domain for my network. When a host joins, I want it to get a DNS record automatically. For each service, I want to be able to add a CNAME pointing to whichever host runs it. The agent wrote the tool in under an hour. I gave it a quick once-over and put it straight into production. And so my homelab has graduated from a death trap maintained by one human to an even bigger death trap maintained by one human and an AI.

Agent fever swept through the internet companies these past two years, too. First everyone was hiring agent engineers. Then agents became the “new quality productive forces” of the age, and everyone from management down was going all in on AI to get more done. Now the big companies are reorganizing and laying people off in the name of efficiency. As I mentioned, I've run off to semiconductors to eke out a living. Here's hoping the LLM shockwave takes pity on me and lets me hang on for a few more years.

## A Few Things I Came Away With

It's hard to say what my big takeaway from 2025 and 2026 was. Maybe there were several, but they're a bit of a jumble. Here's the tally.

1. Graduated from KTH, with my master's degree soon to follow.
2. Added an internship to my résumé, with another piece of academic junk on the way.
3. Upgraded my brain a bit with the help of AI, only to discover that the brain was now surplus to requirements.
4. Landed a job that'll keep me fed.
5. Got some experience living abroad. Might make for a few stories over dinner.

## A Review of the Review

A year in review has to end somewhere. Allow me, then, to sum up my 2026 year in review (also my 2025–2026 year in review, also my graduation post).

> In 2025–2026, the student pursued a master's in computer science at KTH Royal Institute of Technology in Stockholm, Sweden. The student commenced the degree project as an intern at Microsoft in February 2026 and defended it on December 4, 2026. KTH will shortly confer upon the student a master's degree in computer science.
> 
> The student has enthusiastically embraced new quality productive forces, taking the initiative to employ AI and agent harnesses in homelab operations, academic writing, and day-to-day development. The student has achieved commendable results in the struggle against the risk controls of overseas AI companies.
> 
> Firm in the faith that AGI shall come to pass, the student has voluntarily forgone the generous salaries of the internet industry to join the ranks of AGI's upstream suppliers, thereby binding the student's personal fortunes to those of AGI.
>
> After due deliberation by the organization and with the approval of the relevant higher authorities, the student is hereby granted permission to enter 2027. This decision shall take effect upon circulation of the meeting minutes.
