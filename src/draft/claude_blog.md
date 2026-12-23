




#The end of the manual X++ coding 

Recently I desided to convert to AI TRUDUtils365. This utility originated from AX 3.0 era when our team Columbus IT worked in a high competitive marked. Mostly all projects were with a fixed budgets(and mostly underbudgets) and utility that allows to crete a simple form or RunBase class in a couple of clicks were very helpfull. The number of tools grows over time and With D365FO release Microsoft released a very good framework for sharing such tooling, so the project become quite popular on GitHub

Not it is gone. I asked Opus to convert it to a skill and remove what it already knows. The initial skill was about 400 lines, but after few iterations it was cut to 83 lines. 

That is something worth thinking about - almost 20 years of X++ experience were converted to 83 lines of text file, the new AI era began

What do you need to start AI coding in X++

**A harness and a model that knows a native X++**. For example VS Code + Sonnet 5 can't do it (it requires additioanal X++ MCP server
mcp x++
https://www.linkedin.com/pulse/why-your-x-ai-assistant-needs-mcp-server-filip-ma%C5%88as-yxzwf/

), Claude code + Opus can work with X++ directly without any MCP

Harness is quite important part of the process, Claude Code probably a leader now, but If you can't use it, check this rating.  
harness tests
https://x.com/ArtificialAnlys/status/2125069731103453556


**Browser plugin for this harness** - in a lot of scenarious models need to run a browser to test or explore various scenarious, so a plugin that allows to do this. Using browser you can contol all possible programs like Azure DevOps, Jira, Teams, Outlook, D365FO UI etc.. without installing additional connectors 
For Claude code it it - Claude for Chrome (link here)

**Set of X++ skills** - the harness should do a basic X++ operations, like 
Compile 
Sync 
Use trace parser - run operations 
Before you start the work you need to save this actions You can take mine (that is actually a preffered way and give feedback) or just ask model to develop your own set 

**Install additional software on Dev VM** - For now I found these software is quite good to have to model to use

**D365FO MCP server** - That is quite strange component, when you first use it with D365FO, it feels like magic, but when you start doing more into production tasks you quicky notice limitation, e.g. it can't work with files(so you can't even test a simple modification - create a new data entity), it can't do screeshots, some dialog options are limited etc.. (insert an official link here)
For example for all my recent project a developer require to provide a test document with screenshots, MCP can't do this, so in any case browser should be used for testing.
On the top of that - it is MCP protocol disadvantages, where you have a number of tools and a model can call them sequential, e.g. tool1 - analyse, tool2 - analyse, tool3 analyse
That was great move in the start of AI agents, also probably the main reason Microsoft invest into it was that Copilot Studio can't control the browser.  but now more and more companies task about more advanced connection options, like if a model have a task - it can write a program to execute this task and run it as a one call, instead of these sequentials MCP calls.
With current development there are some cases when it can be used, but I noticed in a lot of cases harness desided to use a browser itself/direct access to SQL than to do it from MCP. 
 

**MXT script helper** - that is probaby the future of AI in X++ thay you can try now and Ola should get a prise of this as shifting X++ to AI ready language  and I hope Microsoft introduces something standard/similar in a couple of years. That is one of the key component in agentic X++ development, I created a skill for this tool usage.(so you need to install it from my fork) 
So if agent want to try something, it may generate a lot of test analyse results and provde better solution quickly. 
MXT script logs every call and it is actually qute interesting see how the model thinks, and pseude code it generates e.g. it doesn't uses long variables and the code looks like a mess.
That is also a great alternative to MCP - instead of calling tools one after another - model can write a large block of code and then call it one time

## Validation loop
what is the main idea of Agentic development - you(as a developer) need to create a validation loop that agent may use.
You need to provide a specification and a way of test this specification and for AI to correct itself. That is a huge shift from "AI assisted development" where you ask AI to build something and then correct it manually. AI models learned from internet and for X++ we don't have a lot of great resources, if you just ask AI to develop something in X++ - in most cases it will be a garbage, but if you ask to develop and test it on your project real scenarious, then check in Trace parser, find possible issues - the quality of the solution will be on a different level. THe most recent example for this - X++ documentation refresh that probably were run without this validation part and as a result got documentation with a 70 mistakes(link here)

That is actually not simple at all and even in some cases may require more time than a manual validation

## How good AI in X++ development 
I noticed some articles, that AI is good only in simple tasks and may may mistakes and still needs a seniour dev, and based on my experience that is not true. From my experience current models (Opus 5.5) with a right context ALWAYS generated a more better solution than myself. The key phase here "with a right context", if you spend hours on the meeting and knew how the aproach worked on previous project and then write a half paragraph for an agent without additional documents, yes, as a result you can get something with a bad quality 

## How much does it cost
That is a complex question. And to understand it we need to review how models are paid today. For AI there are 2 ways: 
- Subscription model - when you buy a subscription (ChatGPT, Claude)
- Token based model - when you pay per token (GitHub copilor, most open source providers)

What is the unique situation now - top companies like Antropic and OpenAI provide great sponsorhip for subscription, numbers are not public, but some people try to analyse it, and they are considerable

how limits are sponsored
https://x.com/AdamHoltererer/status/2124931049327083971/photo/1

so if you buy 100$ Antropic subscription you get 7k tokens, the same 100$ for GitHub copilot get you only 200$ of tokens. 

just some numbers from my experience. 100$ Claude code feels like unlimited Opus and a couple of long Fable sessions per week (that splits between 5h intervals). For example X++ documentation review took 8h, initial design for Archive solution - around 16h of model works
In contrast - GitHub Copilot MAX(100$) uses all monthly limit in ~2h of Fable work.
(I use Fable for design tasks and then Opus to actually execute-test the solution)

A proper validation loop is very token hungry, so for the high level estimate if you desided to implement agentic development: 2-3K USD per person in case paying per token, and 40-100 USD if subscription is used.

## The role of the developer in AI agentic developemnt 
That is a great video that explains the development process in case agentic developemnt is used
https://youtu.be/Ib5GBkD555M?t=923  - video agentic development (need to insert the picture)
In short you have 2 tasks: 
you need to provide a model the proper contex for a task
You need to provide an entiroment and criteria for solution validation

Please note there is no writing code or manual testing in this process, so these activities should be banned on a project level

## Thoughts about the future

All this creates some quite interesting situation for Microsoft, their current aim to earn money on AI, Antropic and OpenAI just want to expand their user base to increase stock prices.
You can't compete directly with someone why provides similar product 30x cheaper, so there is a lot of push back for example on Claude code usage(e.g. some companies blocks claude.ai domain, because it is unsafe etc..). Typical arguments here - if you enter some data to AI they will be stolen, we don't wont AI learn out data etc.. 

The funny part probably the same arguments were 10-15 years ago during the Cloud transformations, e.g. if we move our servers to the Cloud everyone can access it etc.. Now we see even govemennts move all the work to the cloud
For now probably if a company blocks Claude - that is a good sign, you will not be fired for a low productivity.
But realisticly for most companies in 5 years despite you either you want model learn on your data or don't want this - AI will be managing all your data in 5 years in any case

Also quite conserning part of current D365FO AI integration, currently Microsoft provides only AI experience from the TOP level, e.g. someone needs to approve something and only then users can use AI with a mininum privellegies. That is actually different from the DOWN aproach, when you provide technology to a user, and then see what they can do with it. This creates chicken and egg problem - in order to approve something on system level - you need to provde some business user case, but you can't have a business
All current agents have this "test before usage". Without clear actions how test the Agent, how much time does it take etc..
Imagine if you buy a new Tesla, pay Full self drive subscription and on the first run it ask you to test it before going on the road. 
Also there are some modern way of AI implementation
People just take some modification that can be described using some rules, and instead of putting it in X++, move to Copilot instructions(with a limited rights to execute only these rules). This creates win-win situation - management can report that they implemented AI, users do not scary AI takes their roles. Company pays for the tokens
Also interesting how big will be these trends. From other view this integration may be extended later to some more usefull




That was probably a long post, very interesting to hear your experience, do we see situations like this or ENterprise market will be more pessimmistic 

Собеседование в IT в 2027:
- Кандидат написал, прекрасное работающее решение!
- А почему мы его тогда не взяли?
- Он сам написал.
https://x.com/bodryachog/status/2130987587120906431
