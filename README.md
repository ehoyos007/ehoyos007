# Enzo Hoyos

I build AI tools for small businesses in Miami. My partner Mark Caraher and I run [Satori Labs](https://www.satori-labs.cloud/core), where we help teams handle calls, book appointments and keep track of the next step with each customer.

## What happens when two people book the same time?

We built a bilingual AI receptionist that shares a schedule with our website. We wanted someone speaking Spanish on a call to hear the same openings as someone booking online in English.

In our pilot, two scripted calls with a live AI model each produced one reservation and one test invitation. In 12 separate tests, the website and the voice assistant tried to book the same slot at the same moment. Each time the scheduler accepted exactly one reservation.

The harder part was catching what the booking count missed. When a caller switched back to English, the assistant kept speaking Spanish for two turns. We revised the instructions and added checks. It’s a test I’d encourage any bilingual team to try before putting an assistant on the phone.

## Projects to explore

| Project | What you can explore |
| --- | --- |
| [Satori Core](https://github.com/ehoyos007/satori-core-showcase) | How a team can keep track of a customer conversation and its next step. |
| [AI Receptionist](https://github.com/ehoyos007/ai-receptionist-showcase) | How voice and web bookings can share one schedule. |
| [Satori Dialer](https://github.com/ehoyos007/satori-dialer-showcase) | How a team can review a call and prepare a follow-up in the browser. |
| [Operators Academy](https://github.com/ehoyos007/OperatorsAcademy) | Learning materials for building AI workflows with Claude and n8n. |
| [Idealist](https://github.com/ehoyos007/idealist-prd) | How a spoken idea can become a structured product brief. |
| [Voice Commander](https://github.com/ehoyos007/claude-voice-commander) | Managing coding sessions by phone with a Raspberry Pi. |

## Try a five-minute exercise with your team

Give an AI assistant this fictional voicemail and ask it to write a callback note.

> Hola, llamo porque el aire dejó de enfriar ayer. Can you call me after three? I’ll be at the shop until five.

Ask a coworker to check the note. Did the assistant capture what went wrong and when to call? Did it flag the missing name, phone number and address? Change one detail and try again. The team member who returns those calls should have the final say on what makes a useful note.
