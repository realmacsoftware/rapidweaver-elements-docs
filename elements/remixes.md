---
description: Make your own version of a component, then change it with AI
icon: shuffle
---

# Remixes

A remix is your own copy of a component. It starts out identical to the original, and you can change anything about it: its controls in the Inspector, the HTML it outputs, its styles and its scripts. The original component is never touched.

Remixes are made to be changed with AI. The [Elements AI Assistant](../using-elements/elements-ai/elements-ai-assistant.md), or an AI tool such as Claude, Codex or Cursor connected through the [Elements MCP Server](../using-elements/elements-ai/elements-mcp-server.md), can make a remix for you, change it, and use it on your pages. You can also make a remix yourself and then ask AI to change it.

{% embed url="https://www.youtube.com/watch?v=ZZWzpYEK3Zw" %}

{% embed url="https://www.youtube.com/watch?v=V8xQCCqoq2s" %}

{% hint style="warning" %}
Remixes need AI. To change a remix, use the [Elements AI Assistant](../using-elements/elements-ai/elements-ai-assistant.md) or an AI tool connected through the [Elements MCP Server](../using-elements/elements-ai/elements-mcp-server.md).
{% endhint %}

{% hint style="info" %}
You can remix the built-in components, and components from the Elements Store when their developer allows it. You need to own a component's pack before you can remix it.
{% endhint %}

## Choosing a remixes folder

Remixes are plain files in a folder you choose, so you can back them up, keep them in sync, or open them in other apps.

The first time you make a remix, Elements asks you to choose the folder. This happens whether you make the remix yourself or ask AI to make it. To see or change it later, open **Elements ▸ Preferences ▸ AI ▸ Remixes**. Choosing another folder does not move the remixes you already have, so move them yourself if you want them to come with you.

## Making a remix

You can ask AI to make a remix, or make one yourself from the component you're working on or from the Components panel.

**By asking AI**

Ask the Elements AI Assistant, or an AI tool connected through the MCP server, to make the remix you want. For example:

> Make a remix of the Button component called "Pill Button" with a fully rounded shape and a hover glow, then use it for the buttons on the Home page.

> Remix this card as "Team Card" and switch it to the remix.

The AI makes the remix, changes it, and can switch items on your pages to it. The new remix appears in the Components panel next to the original.

If you haven't chosen a remixes folder yet, the AI can't make the remix straight away. Elements asks you to choose a folder, and the AI tells you it's waiting for one. Once you've chosen it, ask the AI to try again.

**From the page**

1. Right-click the component in the Editor or the Node Browser.
2. Choose **Remix ▸ New Remix…**.
3. Enter a name, for example "Team Card", and click **Create**.

Elements makes the remix and switches the component you clicked to it. If you had several of the same component selected in the Node Browser, they all switch.

**From the Components panel**

1. Right-click a component in the Components panel.
2. Choose **New Remix…**, enter a name, and click **Create**.

The new remix appears in the Components panel next to the original. Add it to a page like any other component.

## Changing a remix with AI

Select the component on your page and ask for the change you want. In an AI tool connected through MCP, say which page and component you mean instead. For example:

> Change this card so the photo sits on the left and the text on the right, and add a control for the photo's corner radius.

> Add a "Hide on small screens" switch to this remix.

> Give the cards in this remix a soft shadow when you hover over them.

The AI edits the remix's files, checks that they work, and updates the remix in Elements. Every place you use the remix updates with it. If a change doesn't work, the last working version stays in use until the problem is fixed.

{% hint style="success" %}
Ask for one change at a time and check the result before moving on. It's easier to spot what changed, and easier to ask the AI to undo something.
{% endhint %}

## Switching between the original and its remixes

A component and its remixes are interchangeable. To switch an item on your page, do either of these:

* Right-click it in the Editor or the Node Browser, choose **Remix**, then choose the original or one of its remixes.
* In the Inspector, hover over the component's name and click it to choose another version.

The item keeps its settings when you switch. Settings the other version doesn't have are ignored, and come back if you switch again. A remix shows **Remix** and the original component's name under its name in the Inspector.

You can undo a switch with **Edit ▸ Undo**.

## Managing your remixes

Right-click a remix in the Components panel to manage it:

| Menu item | What it does |
| --- | --- |
| **Apply Changes from Folder** | Reloads the remix after you've edited its files yourself. |
| **Rename…** | Renames the remix and its folder. |
| **Duplicate…** | Makes a copy of the remix under a new name, to try an idea without changing the one you're using. |
| **Reveal in Finder** | Shows the remix's folder in Finder. |
| **Delete…** | Moves the remix's folder to the Trash. Pages that use it show the original component instead. |

To open the remixes folder itself, right-click any remixable component in the Components panel and choose **Show Remixes Folder**.

## Inside a remix folder

Each remix is a folder in your remixes folder:

| Item | What it is |
| --- | --- |
| `current/` | The remix's files. This is what you, or the AI, edit. |
| `original/` | The component as it was when you made the remix, for reference. |
| `shared/` | Files the remix needs from its pack. Don't edit these. |
| `remix.json` | How Elements recognises the remix. Don't edit this. |
| `README.md` | Notes for AI tools on how to work on the remix. |

If you edit the files in `current/` yourself, choose **Apply Changes from Folder** afterwards to see your changes. Leave the `identifier` in `current/info.json` as it is.

A remix is a copy, so updating the pack it came from doesn't change it. If you want something from a newer version of the component, ask the AI to compare your remix with the original and bring it across.

## Projects that use remixes

Remixes live on your Mac, not in your project. When you open a project that uses a remix this Mac doesn't have, Elements tells you which ones are missing and uses the original component in their place. The remix's settings stay in the project, so nothing is lost.

To use the remix on another Mac, copy its folder into that Mac's remixes folder, then quit and reopen Elements. The project uses the remix again.

{% hint style="warning" %}
If you share projects with other people, share your remix folders with them too. Without the folder, they see the original component.
{% endhint %}
