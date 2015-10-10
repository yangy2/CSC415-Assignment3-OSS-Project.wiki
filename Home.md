_Welcome to the CSC415-Assignment3-OSS-Project wiki!_

Yilin Yang

**Project Proposal**

This project has elected Option 2 as the project type of choice; to design and implement a computational solution to a perceived problem. The identified problem is the knowledge of programming for humanoid robots, or perhaps more appropriately, the lack of it. While computer programming has steadily consolidated itself as a well-known and reputable field, the general awareness and number of capable programmers for robotics is still fairly lacking and infant. Despite the incalculable benefits and revolutionary technologies that could emerge from greater understanding of such skills, humanoid robotic programming is still a field that is growing below potential. 

This project intends to facilitate interest and study in this subject by developing a novel, educational application to teach keen programmers, engineers, and other enthusiasts the basics of how to program a small humanoid robot. The goal is to reduce barriers in entry to programming to encourage participation and enthusiasm. Specifically, this application to teach people how to code for a robot will be implemented on a robot. The NAO robot from Aldebaran has been selected as the candidate of choice for implementing such application. NAO is a programmable humanoid robot that is able to enact professional and commercially developed applications as well as operate semi-autonomously, making it a popular subject for research. 

To implement this, the NAO robot will be programmed using on their native OS: Naoqi. This proposed application plans to teach users a basic tutorial in programming the robot through several languages, including through Choregraphe, a development tool provided by Aldebaran specifically for NAO. One anticipated challenge is the translation of Naoqi programming into multiple different languages, which will be something new to learn. Although ideally the tutorial would accommodate all languages compatible with NAO, time restrictions may potentially reduce this number. As a bare minimum, it is planned to develop the tutorial to teach users how to program using Choregraphe and at least one other common language. Consequentially, this tutorial itself will be coded using Choregraphe and the other common languages able to be supported in time. 






**Proposed Algorithm**

1.	The robot will determine programming language to give tutorial in.

_1.1_	If the user is using Naoqi, the robot will give the tutorial in Naoqi.

_1.2_	If the user is using Python, the robot will give the tutorial in Python.

_1.3_	If the user is using C++, the robot will give the tutorial in C++.

_1.4_	If the user is using Java, the robot will give the tutorial in Java.

2.	The robot will determine user familiarity with programming.

_2.1_	If the user identifies as new to programming, the robot will use “newcomer-friendly” terminology.

_2.2_	If the user identifies as familiar with programing, the robot will use programming based terminology.

3.	The robot will offer tutorials to teach.

_3.1_	If the user selects the speech tutorial, the robot will give the speech tutorial.

_3.2_	If the user selects the movement tutorial, the robot will give the movement tutorial.

4.	During the tutorial, the robot will dictate a step to the user.

_4.1_	If the user completes the step, the robot will check the rest of the tutorial.

_4.1.1_	If there is another step, the robot will give the next step.

_4.1.2_	If there is not another step, the tutorial is complete.

_4.2_	If the user does not complete the step, the robot will offer tips or suggestions.

_4.2.1_	If the user identified as familiar with programming and asks for further help, the robot will switch to “newcomer-friendly” terminology.

**Use Case Diagram**
 ![](https://gm1.ggpht.com/iCPiXn7seI6qaFaKFjOb2l-DpngfY29KzaI9dzZ1ZlsIwTlwYFiVfl9X6ZtPM5TOZlO0sdJTWUU5Z_Q7AJfdqClo44RpMa40LFR6k3VdL85yNHTo-Yepz3k3j2H0FaotZ-VpBa1vtavtLEyrUBbrhgjLxzy5-1ZjXb8eYxTJwvxn03GcwZJUgrb-0dAg1YHgZxxouRDlBp2Z_WjqfTW6MPxPAh4CxdUUjEcGWIMCE149V-QnE-5N5wG5xIJQBZIrXdKG2W1tX5rshQbtsf6CethgO-SRiCtXH2llvP5rzIorQ7UOLGPLLGP1IK8FxhlmjZCRjI-e6halkTjLLU8SP7cQvexac-2zWnDNrFeh5FdP5acQK0JrFHJRMVl8I0RhJ6RHW4pnrsyH8VXN0ppLAzGIZUYOTQcR7_GYmywrBrTxdMIQ3USB93pTgvbxu_mSgYUtLqHY6PniKQ5MsPgPJzJI3qFrjOKXEZsnAYhMeuZ6IJiNPws0pQq9LHhXTgR7ULxByTqjo-hoyZQPAxzHAeQ6ELYJAVGHknmqMJI9P9mRuuRpSmYlEO0jkDqfEEIH_UgU7SJC8W_a74kGJF5kvYWZA5tTGMKLU2T_CQMzVyQEyHf3tKHjORrkbEaONDUApbZ0u7rLbjD7Kp417baORHmHPvCCLWvDmcWPN9QaucyMHw=w1342-h547-l75-ft)
**Open Source Licenses**

Several open source licenses exist to assist in legal distribution of released software. The most popular one, the GPL license, is strict on copyleft. It mandates that, in addition to including a copy of the license and copyright notice when distributing, access to source code must be permitted and any significant changes made to copies of the software must be documented and credited to the appropriate author. Beyond that, however, recipients are free to use the software in many ways, such as for commercial and private purposes, and to use it for patent applications. The main features restricted are liability and sublicensing. GPL licenses forbid holding the licenser responsible for damages incurred. Sublicenses may not be granted to anyone not included in the current license either. 

The Apache license is another popular open source license. Much like the GPL license, Apache requires distributors to include a copy of the license and copyright notice, as well as document significant changes made to software code. Additionally, it allows for commercial use, private, use, and patent grants in the same manner as GPL. There are three main points where the two licenses diverge, however. Apache does not explicitly require the disclosure of the original source code, but does allow for sublicensing. These two stipulations are reverse of GPL. Apache does specify on one key area that GPL does not focus on: trademarks. Under Apache licensing, trademarks such as names and logos may not be used in relation to the distributed software.
In relation to these two licenses, the MIT license is much more lax in terms of requirements. The only thing mandatory is the inclusion of the license and copyright notice, just like GPL and Apache. MIT does not require source code disclosure or documentation of changes. It does not concern itself with patent rights like the other two either. Like GPL, though, MIT prevents licenses holders from being held liable for damages wrought by sharing the software. 

It is apparent these three licenses share similarities, though are suited for different projects. The Apache license appears ideal for large projects that may need to be protected from proprietary incursions with other companies, hence the ban on trademarks. This makes it unsuitable for this project proposal, however, since the code is specialized for NAO robots, which they and their manufacturer may need to be appropriately credited. The MIT license resides near the opposite end of the spectrum, dictating almost no other requirements other than the basic guidelines most other licenses follow. It is very permissive and would match smaller scale projects or those that are fairly insignificant or harmless such that they would not need much legal documentation. The GPL is functionally more restrictive, similar to Apache. The need to disclose the source and state changes indicates that it would be desirable for a project that will be continued to be worked on after distribution. This allows for the original author, who is still working on the software, to be properly credited and to differentiate his or her work from other derived works due to the documented changes. For these reasons, GPL is the selected license for this project, as even after sharing source code for it, it likely for this project to resume work. MIT is a bit too unrestricted while Apache forbids references to trademarks, which is incompatible with the proposal.
