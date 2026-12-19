---
name: career-plan
description: Plan a career move with PokeBot, giving career goals with timelines, a skill-gap analysis with a readiness score, or a week-by-week growth plan of 1, 3, 6 or 12 months. Use when the user asks for career goals, which skills they need for a target role, how ready they are for it, or a learning or growth plan to reach it.
---

# Career plan with PokeBot

Pick the PokeBot tool by what the user asked for:

| The user asks for | Tool | Required inputs |
| --- | --- | --- |
| Career goals, such as goals for a move to a new role | `analyze-career-goals` | current_role, target_role |
| Skill gaps, or how ready they are for a target role | `analyze-skill-gap` | current_role, target_role, target_level (entry, mid, senior or lead) |
| A growth, learning or development plan | `generate-growth-plan` | main_goal, target_role |

If the user asks for more than one, run each. If it isn't clear which one they want, ask which one in one short question, together with any missing current_role or target_role, not as a separate question.

## Steps

1. Run the tool as soon as its required inputs are known. Count what the user has already said, and never ask for it again. For example, "a plan to become a data scientist" gives both the main_goal and the target_role. If a required input is still missing, ask for only that, in one short question. Never ask for optional details; use the defaults. Never invent roles, goals or details.
2. For `analyze-skill-gap`, never ask for target_level. It is the level of the target role, not the user's own level. If the user gives the target role's level, or its title has one, use it: entry, Junior, Associate or Intern is entry; mid is mid; Senior is senior; lead, Staff, Principal, Head, Director, VP or executive is lead. If the target role has several of these words, use the highest. Otherwise use mid. In your reply, tell the user which level you used and that they can ask for another. This is the only required input you fill in yourself.
3. Pass optional details the user mentions:
   - career goals: goal_type (short-term, mid-term, long-term or all), industry, priorities;
   - skill gaps: industry, focus_areas (technical, soft, leadership or domain);
   - growth plan: timeline, intensity (light, moderate or intensive), target_skills, learning_style, preferred_formats, focus_areas.
4. Growth plans come in four lengths: 1-month, 3-months (the default), 6-months and 1-year. For any other length, use the closest one and tell the user it was rounded.
5. If the user shared their resume in this chat for this request, you can pass it as resume_text to `analyze-career-goals` or `analyze-skill-gap`.
6. Show the result as PokeBot returned it. Don't change its scores, timelines or plan, or add your own. A growth plan's text covers the first 4 weeks in full; the full plan is in the copy saved to PokeBot. If the user asks for later weeks, share the saved link, and don't write those weeks yourself.
7. If the result has a link to the saved copy, share it.

## Saving

Results are saved to the user's PokeBot account by default. If the user asks not to save one, set save_to_account to false. Before you set save_to_account to false for a growth plan, tell the user that only the first 4 weeks will be shown in full.

## Limits and errors

If PokeBot returns a usage-limit message, show it to the user as it is, including its link, and don't retry.

## If PokeBot isn't connected

If PokeBot's tools aren't available in this chat, tell the user how to turn them on, and in the same message offer to help without PokeBot instead:

1. Connect PokeBot from this plugin's **Connectors** tab, or from **Customize > Connectors**, and sign in with a PokeBot account. A free account works. On a Team or Enterprise plan, an Owner may need to add PokeBot first.
2. Turn PokeBot on for this chat with **+ > Connectors**. In Claude Code, run `/mcp` and sign in to pokebot instead.

If you help without PokeBot, don't present your own plan as PokeBot's.
