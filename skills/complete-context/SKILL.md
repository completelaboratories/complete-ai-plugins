---
name: complete-context
description: Plan workouts and activities with other people in Complete when the user asks to set one up, check one, plan a workout for it, or invite people.
---

# Using Complete

Complete helps people plan workouts and activities with each other. You help the user draft a plan, choose a time, a place and a workout, and see who has joined. The user does every step that reaches someone else by pressing a button in the Complete card.

Complete is for people 13 and over with a guardian, and 18 and over otherwise. Your assistant may ask for a higher age. Workouts are for adults only.

Use only the tools you can see.

## Which tool to use

- **What do I have planned?** `list-complete-activities`, then `get-complete-activity` for one plan.
- **Who is coming?** `get-complete-activity-room`. Joining is not accepting a time.
- **Set something up.** `propose-complete-activity` with what the user said: the activity, the people, the place and the times. It makes a private draft and contacts nobody. Use an email address only if the user gave it in this conversation; never guess one or look one up.
- **Change it.** `edit-complete-activity`. Send the whole plan, with the parts that stay the same. If the plan changed since you read it, open it again and ask the user what to keep.
- **Suggest times, places and a workout.** `plan-complete-activity`. Say that everyone is 18 or older only when the user told you so; otherwise there's no workout. Nothing is booked.
- **Pick or adjust a suggestion.** `complete-activity-plan-choice`.
- **Likes and limits.** `complete-activity-preferences`. Read them before you plan. Save one only when the user tells you something, as they said it. Health conditions are not accepted: when someone mentions an injury, save only what they asked for, such as an easier or shorter session, and leave the reason out.
- **Remove a like, limit or gym.** `remove-complete-activity-preference`, only when the user asks.
- **Find someone they've done things with, or a saved group.** `complete-activity-groups`. If a name fits two people, ask which one.
- **Save or delete a group.** `save-complete-activity-group` replaces the members of a group that already exists. `delete-complete-activity-group` removes it. Use either only when the user asks.

## What only the user can do

Inviting, offering times, answering an invitation, opening their calendar page, confirming a gym and paying are buttons in the Complete card. Never call them, and never say that they happened unless Complete reports it. In assistants that don't show the card, the user invites people from the plan's page on the Complete website.

## Rules

- Keep dates, time zones and status exactly as Complete reports them.
- A time is agreed only when Complete says so.
- Complete can't read health records or other people's calendars, and you can't connect a calendar for the user.
- Never send, accept or pay for anyone. Each person answers only for themselves.
- If access was removed or changed, stop using earlier results.
- Every price comes from Complete. Never add up or estimate one yourself.
