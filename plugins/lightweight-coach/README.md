# Lightweight! Coach for Claude

Lightweight! Coach brings your [Lightweight!](https://www.lightweightapp.com/) strength-training account into Claude. Claude can review your current program, design or import a training plan, analyze planned workouts and programs, follow your progress, and record workouts or body measurements when you ask it to.

## What the plugin contains

- **Lightweight connector**: the remote MCP server `https://mcp.lightweightapp.com/mcp`, which reads and writes your Lightweight! account data after you sign in.
- **`lightweight-coach` skill**: coaching guidance for program design, imports, reviews, analysis, progress and records.
- **`get-started` skill**: helps you begin and choose a first task.

Nothing runs on your computer. The plugin has no scripts, hooks or local servers; all work happens in Claude and on the Lightweight! service.

## Install

**Claude (web, desktop and mobile):** open **Customize → Plugins**, choose **Add marketplace**, enter `LIGHTWEIGHT-LLC/lightweight-claude-plugin`, then install **Lightweight! Coach**.

**Claude Code:**

```
/plugin marketplace add LIGHTWEIGHT-LLC/lightweight-claude-plugin
/plugin install lightweight-coach@lightweight
```

## Sign in

The first time Claude uses a Lightweight tool, it asks you to connect. You sign in with your Lightweight! account and approve the requested permissions on the Lightweight! consent page. Claude then holds an OAuth token for your account; you can disconnect at any time in Claude's connector settings. You need a Lightweight! account. Program and workout analysis needs Lightweight! PRO or Premium; everything else works on a free account within its limits.

## Tools

- **Account**: read your account identity and profile, including your plan.
- **Exercise catalog and templates**: search exercises (with descriptions and demonstration media) and read program templates.
- **Your training library**: read your programs and workouts; create programs and workouts; edit a workout.
- **Analysis**: Lightweight! muscle and fatigue analysis of a planned workout or program, and a preview of program changes, shown in an interactive muscle map.
- **Records**: read training history, lifts, body measurements and body composition; record a completed workout or a body measurement.
- **Workout card**: show a workout as an interactive card with exercise images and videos.

## Support

- Support: <https://www.lightweightapp.com/company/contact>
- Privacy Policy: <https://www.lightweightapp.com/company/privacy>
- Terms of Use: <https://www.lightweightapp.com/company/terms>
- Developer: LIGHTWEIGHT LLC, <team@lightweightapp.com>

The analysis describes planned training only. It is not medical advice.
