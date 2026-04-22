<p align="center">
  <img src="./assets/wirekitty-cat.svg" alt="Wirekitty cat logo" width="72" />
</p>

<h1 align="center">Wirekitty</h1>

<p align="center">
  <strong></strong>
</p>

<p align="center">
  Use the /wirekitty skill to have your agents generate wireframes directly from your agent chat or terminal.
</p>

<p align="center">
  <a href="https://wirekitty.dev">Website</a> ·
  <a href="https://app.wirekitty.dev">App</a> ·
  <a href="https://discord.gg/dJZ9jUwJXA">Discord</a> ·
  <a href="mailto:contact@wirekitty.dev">Contact</a>
</p>

<p align="center">
  <img src="./assets/wirekitty-elements.png" alt="Wirekitty editor preview" />
</p>

## Install
```bash
npx skills add wirekittyai/skills --skill wirekitty
```

## usage
```
/wirekitty generate a wireframe for a banking app dashboard, including auth, settings, and billing
```
```
/wirekitty based on my current app structure, generate a wireframe of the user profile screen. I want to show you some changes I want to make
```
```
/wirekitty create an alternate form layout for this view that includes nested form sections
```

## What this skill is for
Use this skill when you want your agent to:

- turn product ideas into wireframes before writing code
- iterate on layouts before and after feedback
- visualize vague ideas before implementation
- think through UX and interactions
- give AI a clear blueprint instead of text prompts

## Features
- No sign-up needed just to generate wireframes 
- Optional cloud canvases with shareable links
- Bring-your-own-LLM - use your existing coding subscription

## How does it work?
The skill contains documentation about a wireframe shorthand schema that agents can use to describe UIs. They send a payload to the wirekitty /create API which returns an editable link, rendering your wireframe in the browser.

## How is this different than letting my agents generate prototypes from code?
This lets you plan your UX through lightweight wireframe generation if you want to map out requirements visually before building. If you to align with other stakeholders on what your new app should do, sending over wirekitty wireframes is a lightweight alternative to vibe-coding your way to a full code repo. The Wirekitty app doesn't know anything about your codebase or your prompts, it just renders your own generated wireframes for you.

Other tools will range from image generation to building real codebases behind the scene (and burning through usage)
