# DM Helper

DM Helper is a Windows app. It opens your Foundry game in its own window and adds a private assistant for the Game Master. Your players change nothing and join in their browser as usual. This page describes version 0.8.0.

## What you need

- Windows 10 or 11, 64-bit.
- A Foundry game on **Foundry 14.371** with **D&D 5e 6.1.2**. These are the only tested versions. You join it as full Gamemaster.
- For the AI: the [Codex app](https://openai.com/codex/) from OpenAI, signed in with your own ChatGPT account. What you can do with it depends on your ChatGPT plan. Without it, everything that needs no ChatGPT still works.
- Microsoft's [WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/), if Windows does not have it yet.

## Install and first start

1. **Windows 11 only, check first:** open Windows Security, then App & browser control, then Smart App Control settings. If it is **On**, Windows can block DM Helper, with no way to allow only this one app. Do not install before you have decided what to do.
2. Install the Codex app and sign in with your ChatGPT account.
3. Download the setup file from the [latest release](https://github.com/wixinautis-commits/dm-helper/releases/latest) and open it. Your browser may ask whether to keep it.
4. Windows says “Windows protected your PC”, because the app has no public certificate. Choose **More info**, then **Run anyway**.
5. Open **DM Helper** from the Start menu. Choose your Foundry server: **Local** if it runs on this PC, **Remote** if not. Enter the address without `/join`. If you reach the game through Tailscale, turn Tailscale on first.
6. Check the server and the world when DM Helper shows them, and approve them.
7. Join as Gamemaster. Choose **Enable GM** when DM Helper asks, then open **DM Helper** in the game.

## What it can do

Type what you want in plain words. Some examples, with your own names in place of [name]:

- “Three goblins by the north door”
- “[name] takes 9 damage”
- “Draw a tavern”
- “Create an uncommon magical dagger that deals 1d4 piercing damage and glows near water.”
- “Create a journal entry with three leads for a smuggling mystery.”
- “What can you do?”

Simple things at the table need no ChatGPT: placing creatures, handing out items, hit points, conditions, changing maps, music. Type these commands in English. The lightning button offers them as lists.

Official creatures, items and spells that your game already has are copied as they are, not written anew.

## How saving works

- New or changed creatures, items, spells and features that ChatGPT designs are shown before they are saved.
- In that review, each point of your request that DM Helper can compare stands beside what was built. What differs, was not found or needs a check is at the top, at most three open, the rest folded. If everything compared matches, one line says so. It cannot find every mistake. Where it cannot compare this way, it lists the points of your request above the values.
- Ready maps and painted maps are shown before they are saved. A map that ChatGPT draws from scratch, because no ready map fits, is saved at once. DM Helper asks first if it knows that something is missing.
- Journals are saved at once. New journals and maps are private.
- Table commands act at once, also quick creatures and loot. Most changes have an **Undo** button. Deleting is confirmed first.
- **Chat only** saves nothing. Use it to think out loud.

## Limits

**Works reliably:** placing official creatures, giving official items, teaching official spells, hit points, conditions, running a fight, opening doors, playing music, and drawing one of the ready maps, such as a tavern, a crypt or a cave.

**Please check by hand:**

- Effects that happen later or on a trigger, such as burning each turn, an explosion around the target, pushing, or a bonus for the next hit. Foundry often does not carry them out by itself, so you do it at the table.
- Changes to things you already have, above all several at once.
- A bonus “only while…”. It stays on until you switch it off.
- Painted maps. They can fail or differ from what you asked.

**Does not work yet:** most buttons inside Foundry's own windows, and special functions of other modules.

In the last test with ordinary requests for new creatures, items and simple spells, 12 of 13 came out right. With triggered effects, only 3 of 7 did.

## The 8 dollar ChatGPT plan

As far as we know, this plan (ChatGPT Go) offers only the small model and no painting.

- Table commands and everything that needs no design work run as usual. Table commands use none of your usage limit.
- Look closely at every new or changed creature, item, spell and feature before you save it. The small model gets details wrong more often: 10 of 13 ordinary requests came out right in the last test, and none of 7 with triggered effects.
- Things that happen later or on a trigger often have to be carried out by hand.
- Maps are drawn by the program, not painted. Secret rooms and new floors on existing maps need painting.

Nobody has tried DM Helper with a real account on this plan yet.

## Privacy

- What you ask, and the parts of your game that are needed for it, go to OpenAI through your own ChatGPT account. This can include things your players must not see.
- If you ask for a named item or spell that your game does not have, DM Helper may download it from the public Foundry D&D 5e files on GitHub. GitHub then sees which file was requested.
- No module is installed in Foundry. What you create or upload is stored in your game.
- DM Helper's panel is separate from the player chat.

## Updates

New versions download on their own while you play. They open the next time you start DM Helper. If one does not work, choose **Use previous version**.

## Built-in free rules

DM Helper includes extra creatures and spells from the **A5E SRD**, the **Black Flag Reference Document** and **Kibbles' Casting Compendium**, all under CC BY 4.0 and adapted to the 2024 rules. They show only on worlds that use the 2024 rules. The full credits are in the lightning menu under **Library**.

## Not proven yet

The new comparison in the review and the notice about a missing Codex were checked in a running Foundry game with prepared answers, not with live ones. A live AI request in the installed app, Windows 10 on a freshly set up PC and Tailscale between two separate computers are untested. Installing 0.8.0 and updating to it have not been tried on another PC. Both work almost as in 0.7.2, where they were.

## If something fails

Play in your browser as usual. Your game does not depend on DM Helper. After a lost connection, look in Foundry for what was saved before you ask again.
