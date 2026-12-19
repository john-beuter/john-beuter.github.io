---
title: Looping, Tunneling, and Typing (OSCP Check-In 2)
author: John
date: 2026-12-19 06:33:00 -0500
categories: [Blogs]
tags: [OSCP, Pentesting]
pin: true
math: true
mermaid: true
image:
path: assets/img/rockyTrain.jpg
---




This post is the second in my series of posts about preparing for and eventually taking the Offensive Security Certified Professional (OSCP) exam. About two days ago, my access to the materials provided by OffSec (cert providers) ran out. In the weeks/month leading up to this, I was in a dead sprint to get through as much of the course material and lecture content as possible, so my apologies for being lacking in the blog department.


My last post was primarily focused on the lecture and book content side of OSCP. While I think that the book did a great job of laying the foundation for what the OSCP exam would cover, my real practice and preparation for the exam have come from my work on the OffSec Challenge Labs and Hack the Box (HTB) online labs. With this post, I want to talk about how I have grown and adapted since starting hands-on practice for the OSCP exam. The three areas that I want to focus on here in this post are 1) my attacking methodology mindset change, 2) my knowledge of new tools/tech, and 3) my ability to communicate my findings. Through growing in all three of these areas, I hope to have continuously developed the required skills to pass the OSCP exam.




### The Methodology: Observe, Orient, Decide, Act


Lo and behold, the famous OODA loop. As a former Advanced Course in Engineering (ACE) student, a program that is a part of the Air Force Research Labs, I heard a lot about John Boyd and his beloved OODA loop. While I am not a disciple of Boyd like some, I am a huge fan of the decision-making process he lays out.


The OODA loop is a decision-making process that Boyd originally developed to help fighter pilots. Boyd argued that in aerial combat, whoever could observe, orient, decide, and act most effectively would be victorious. 


![Alt text](/assets/img/OODA.png)


Studying Boyd’s OODA loop, I found that it was basically an abstraction of the cyber kill chain. If I, as an attacker, can OODA faster than a defender (progress through my cyber kill chain faster than they can stop or detect me), I can leverage the evolving cyber landscape to create new exploits, find new ways of compromising systems, and create chaos. Translating this to OSCP, the better I become at OODAing, the better I get at being a pentester.


![Alt text](/assets/img/Killchain.png)

#### OODA in Action


Those familiar with my previous blogs might recall my internship post about Tenax Solutions. In that blog, I described my daily planning when pentesting. In summary, I began by writing a big goal for what I wanted to accomplish that day (i.e., compromising a Domain Admin account). After defining a goal, I blocked out time for smaller objectives that fed into my larger goal (i.e., checking for certain baseline AD attack paths). During the blockout process, I prioritized my objectives and reasoned through my attack process. Once I laid the foundation of what the day or next couple of hours would look like, I took off, and as I learned new things about the environment I was testing, I adjusted my methodology and kept going. At the time, I summarized this process as “Planning the work and working the plan,” but a better summary is observing, orienting, deciding, and acting (OODAing). 


Coming into OSCP, I copied over my rendition of OODA looping; however, as I started pwning boxes, I noticed that when I got stumped, I would spin my wheels for way longer than I should. The problem was I didn’t have a habit of “breaking” my loop if it sent me down the wrong path. Through my practice, I found that to escape a spiral, I have to draw inspiration from previous experience and think differently. 

#### Asking for Help Without Sacrificing Productive Struggle


Some of you may know that during my time at Iowa State, I was a Teaching Assistant for the Cyber Security Engineering courses. In each class I helped teach, there was a Discord channel where students submitted help requests. In a well-written request, a student would document what they were stuck on, what steps they had tried to get unstuck, and maybe a guess on what to do next. 


When I’m stuck on a practice lab or HTB challenge, I pretend I am taking one of the courses I TA’d. If I get stuck, I start to type out a fake help request. As I work through the help request process, my brain starts going again, and about 90% of the time I find a way to get unstuck. 


Sometimes admitting that you are stuck is the hardest part of the process. But I have found that if I can explain the problem and how I am trying to solve it, I can determine what the next step looks like. Challenging myself to think “better” has helped me break the cycle of being stuck in my head and be more resilient in adversity. Embracing constant evolution goes beyond hacking boxes; it translates into how I approach new tools and learning to do the little things better.


### The Technology: Right Tools, Right Time


OSCP has really shown me some of the gaps in my technical understanding of different tools, techniques, and procedures for pentesting, with the most glaring examples of this being my pivoting tools. 


Coming into the course, I thought I was pretty good at pivoting. I built on pivoting via SSH as part of my master's creative component. I thought I had SSH tunneling down pat. As I started doing more complex labs, I got frustrated with working through SSH tunnels and SOCKS Proxies. I was constantly dealing with latency and networking issues. I thought these issues were how things had to be. 


As I worked through the course material, I eventually chose Chisel as my pivoting tool. I used Chisel and Proxychains because that’s what the book taught me. I thought that if OSCP taught it explicitly, it had to be the best. I chose not to do more research with alternative tools in the interest of "saving time". Simply put, I was star-struck by Chisel. I mean, can you really blame me?  If your only concept of lateral movement tools is SSH, anything that simplifies that process is like going from an old, reliable, four-door sedan to the latest and greatest Formula 1 car. I didn't know what I didn't know. Over time, I eventually got fed up with the tools I was using and thought that there had to be a better way to pivot, so I started digging around and eventually came accross Ligolo-ng.


Oh my word. Man, when I tell you my mind was blown when I started using Ligolo-ng, my mind was blown. I’ll do my best to be concise with my explanation of Ligolo. Unlike SOCKs or an HTTP proxy, Ligolo works at the network layer, creating a virtual interface for the network you are trying to pivot into. A virtual interface basically creates a VPN connection to the compromised host. This means no proxying traffic through a tool like proxychains, and boy, does that make a difference. I loved the ability to create new interfaces and listeners through one central Ligolo server and pivot through networks like it was nothing.  Although it took me about an hour to grasp the syntax, uses, and technical details of how Ligolo-ng worked, once it clicked, I was hooked.


Learning Ligolo was, in a way, a step back that led to a huge leap forward. Recognizing that I needed to throw the book out the window (stop using Chisel) because it no longer suited my needs, I identified a better pivoting tool. 


I didn't know what I was missing out on until I challenged myself to do something I was already quite familiar with, just in a new way (re-engage in an OODA loop). This same mindset, not being afraid to re-evaluate the things I already thought I was doing well, helped immensely as I started to examine my approach to report writing.




### The Writing: Clear, Concise, and Compelling Writing


Coming into pentest report writing, I had a lot of hands-on experience to draw from in my previous role as a penetration tester. As an intern, I was writing reports for weeks-long pentests, sometimes involving networks with hundreds of systems. I felt and still feel very confident in my ability to write detailed technical reports; however, in my current role as a software engineer, where I have been on the receiving end of pentest reports, I have gotten to see a whole different perspective. 

Being a software engineer has made me consider how to distill as much information as possible into as few pages of writing as possible. Think about it like this: If I am an engineer and I am caught in the day-to-day grind of working in a codebase, I don't really have the time or mental bandwidth to read a 30-page report. Simple as that. I want an executive summary that tells me what I need to address immediately and then a technical summary of what these findings actually entail. 


As I have been practicing my report writing for OSCP, I've been making my reports as concise as possible. To get to this level of conciseness and preserve the technical detail, oftentimes I will write a draft of my report where I will pretend that I am writing a blog post. With my blogs, my goal is to go into as much detail as possible so that my audience can follow along and learn with me. I want to teach others the skills that I am developing myself, but that is not the goal of a pentest report.


To address the audience and goal differences between a blog and a pentest report, after I have completed my "blog draft", I will start to narrow down the content in my report. I keep my writing technically detailed, but I am not going on long asides about the foundations of why an exploit worked; I am mostly explaining: here is what information or attack I found, here is the background knowledge you need, this is what I was able to do with it, and here is why it is dangerous. The revision process allows me to start with all of the information on the page and slowly start to refine the details until I’ve reached the right level of information for my target audience. It's nothing groundbreaking, but it works for me, and I think it works for my readers.  




### Well, What Now?


In summary, training for OSCP is, at the end of it all, about getting the piece of paper to say that I did it. But so far I have gained a lot of experience and learned a lot about myself. And for that, I am grateful. 


Apologies for the delay in this blog post. I hope you have enjoyed this post! Over the next couple of weeks, I’ll be continuing my preparation for OSCP by working my way through 0xDF's list of OSCP-like HTB boxes. 

