# SS14 Bartender's Nested Cheatsheet (for Starlight Alpha)

A simple drink recipe helper put together for bartending on **Space Station 14** (specifically configured with **Starlight Alpha's** recipes and drink names).

If you ever tended the bar as a newbie bartender during a busy shift on Starlight, you know the pain of nested recipes like having to make Irish cream to Irish car bomb just to finish a B-52. Trying to search every other recipe in the game guidebook while people are yelling orders at the counter makes it way too easy to lose your place or forget what the original drink even was. 

I just wanted a page where I could unfold subrecipes with the main drink without going back and forth.

https://ec72.github.io/ss14-bartender-cheatsheet/

## What it does

* **Expandable Sub-Recipes:** Click **`+ Sub-Recipe`** on any mixed ingredient to see how it's made right there on the same screen.

* **Order Pinboard:** Pin active orders at the top so you can keep up with all the orders.

* **Always Up to Date:** Recipes and drink names are read straight from the Starlight GitHub repo when the page opens so there's no hardcoded list to maintain. When Starlight changes a recipe, the cheatsheet follows.

* **Local:** Everything is packed into a single `index.html` file. You can just download it and double-click `index.html` on your PC to get going.

## How the live data works

On load, the page asks GitHub for the Starlight drink reaction files (`.yml`) and the English name/description files (`.ftl`), reads them in your browser and builds the recipe list from that.

* The result is saved in your browser for **6 hours** so reopening the page is instant and doesn't hammer GitHub.
* The **⟳** button in the header re-downloads everything right now.
* The small light next to it shows where the data came from: live from GitHub, a saved copy or an older saved copy because GitHub couldn't be reached.
* Open **Data sources** at the bottom of the page to see exactly which repo files were used.

You need an internet connection the first time you open it (and after the saved copy expires). If GitHub is unreachable later, the last saved copy is shown instead.

## Troubleshooting

* **"Couldn't load recipes from GitHub"**: you're offline, GitHub is down, or you hit GitHub's rate limit (about 60 requests per hour per IP). Wait a bit and press **Try again**.
* **A drink is missing or has no proper name**: check **Data sources** to see which files were read. If a Starlight drink file isn't there, add its path to `extraReactionFiles` (recipes) or `extraLocaleFiles` (names) in the `CONFIG` block at the top of the script in `index.html`.
* **Different repo or branch**: change `owner`, `repo` or `branch` in the same `CONFIG` block. Leaving `branch` as `null` uses the repo's default branch.

## Note

This is a small thing built with the help of AI with some manual tweaks to get the Starlight recipes and layout feeling right. It is mostly for new bartenders trying to get the recipies right in all that chaos (like me \[better start memorizing\]).

Drink data and descriptions come from the open-source **Space Station 14** and **Starlight** repos.
