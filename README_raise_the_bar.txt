Guyanonymous' Wildcards 2027: Raise the Bar v6.0
================================================

File: Guyanonymous_Wildcards_2027_RaiseTheBar_v6.0.zip (version v6.0)
An add-on. Needs: People v6.0, Clothing v6.0 and Helpers v6.0 (the core), installed in the same wildcards folder. It needs no other add-on.

What it holds: people at their most playful and generous, in every era. It covers themed pub crawls (Santas, zombies, Vikings, pirates and more), charity fundraisers (bed races, duck races, color runs, telethons, date auctions), and meme photos and challenges. It also has mascots and costumed figures from prehistory to the far future, lion dances, giants and winter masks, and the first costumed figures of the world's peoples.

11,313 lists in 9 folders. 2,022 of them end in _prompt: each of those builds a whole prompt.

Top folders (lists in each):
  crawls (2,950)
  first_figures (579)
  fundraisers (2,518)
  mascot_mix (1,708)
  mascots (1,419)
  memes (1,023)
  pickers (29)
  shared (878)
  traditions (209)

Some folders, in plain words:
  crawls: themed pub crawls, by theme and era, and the group character crawls
  fundraisers: charity runs, races, auctions and drives, by theme and era
  memes: meme photos and challenges, by meme and era
  mascots: mascots and costumed figures, by kind and era, with the dated scenes, weather and rivalries
  mascot_mix: any subject as a costume or mascot, and the worn lists for the wearer sentence
  traditions: lion and dragon dances, giants, big heads, winter masks, by region and era
  first_figures: the first costumed figures of the world's peoples
  shared: people of each place and era, regions, frames and views
  pickers: the module, part and era pickers

Style on anything: mascot_mix (1,708 lists) puts any animal, food, object, plant, vehicle, building, sky or job in a costume or mascot; start with __rtb_mix_prompt__. The costumes are built from Clothing's mascot_builder lists, with workmanship, cost and condition levels 1 to 5 for every style.

Good first ones:
  __rtb_prompt__
  __rtb_crawl_prompt__
  __rtb_fund_prompt__
  __rtb_meme_prompt__
  __rtb_masc_prompt__
  __rtb_trad_prompt__
  __rtb_fig_prompt__
  __rtb_mix_prompt__
  __rtb_masc_named_prompt__
  __rtb_era_today_prompt__

How to use a name
-----------------
Type a list's name between double underscores in your prompt, for example __rtb_prompt__. Each time a picture is made, one line of the list is picked at random, and any names inside that line are filled in too. The catalog_raise_the_bar_v6.0.pdf in this zip lists every folder and every list name of this module; names in bold end in _prompt and are good places to start. The full guide is README_Guyanonymous_Wildcards_2027.txt (in the People zip and the release folder).

Install
-------
1. Install and switch on a wildcard extension, for example Dynamic Prompts (see below). It is not required, but it makes things easier.
2. Find the Dynamic Prompts wildcards folder: extensions\sd-dynamic-prompts\wildcards\ inside your Forge or A1111 folder, or the folder set in Dynamic Prompts' settings.
3. Unzip this zip into that wildcards folder, together with the three core zips (People, Clothing, Helpers) and any add-ons you want, all into the same folder. Each zip makes its own folder (for example raise_the_bar\); keep its folders as they are.
4. Restart the UI so Dynamic Prompts finds the new lists.
This README file sits at the top of the zip, so it can show in Dynamic Prompts' list of wildcards as __README_raise_the_bar__. That entry is harmless; ignore it.

Dynamic Prompts is not required, but it makes things easier
-----------------------------------------------------------
So does Guyanonymous' Prompt Studio Extension, at https://github.com/Guyanonymous-x/guyanonymous_prompt_studio_sdwebui_extension. Both are examples of extensions that can be used with this wildcard project.
Tested with sd-dynamic-prompts v2.17.1 in Forge Neo.
The other tested way to use these lists: Guyanonymous' Prompt Studio v3.4 (https://github.com/Guyanonymous-x/guyanonymous_prompt_studio). In it, bare names find their lists in any subfolder and the names inside picked lines are filled.
To switch Dynamic Prompts on: Extensions tab, Installed, tick sd-dynamic-prompts, then Apply and restart UI.
If it is not in your Extensions list: Extensions tab, Install from URL, paste https://github.com/adieyal/sd-dynamic-prompts and press Install; then on the Installed tab press Apply and restart UI. (Or: Available tab, Load from, find Dynamic Prompts, Install.) These install steps come from the extension's own guides and were not tested here.
Without it:
- With the basic "stable-diffusion-webui-wildcards" extension, only the first name is filled; the names inside the picked line stay in the prompt as raw __name__ text, and a list in a subfolder comes out as the bare word.
- With no wildcard extension at all, the __name__ text goes straight into the image prompt.
Switch off any other wildcard extension while you use these lists.

Why an extension helps
----------------------
The lists are plain text files; your image app does not read them by itself. A name such as __f_create_random_woman_short__ only calls a list. The add-on swaps the name for a random line from that list, and because most lines call more lists, it must keep filling those in until a whole prompt is built.

You type:  __f_create_random_woman_short__

No wildcard add-on: the model gets the raw text
  __f_create_random_woman_short__

Basic wildcards extension (stable-diffusion-webui-wildcards): only the first name is filled; the name inside it stays raw
  __f_create_random_woman_short_age25_34__

Dynamic Prompts: every name is filled, down to the last list
  A woman, 28 years old, from Vietnam, has light brown skin with warm golden undertones, medium brown eyes with a slightly lighter centre and jet black dark shiny hair, styled as waist-length hair with a V-shaped cut at the back, with a center part, and has a build described as rangy build with good posture. Her face stays smooth, with only faint expression lines.

Guyanonymous' Prompt Studio: every name is filled the same way (another random pick)
  A woman, 30 years old, from Germany, has tan skin with a matte look, with cool blue-pink undertones, brown-hazel eyes with a lighter inner ring and jet black dark shiny hair, styled as mid-back-length hair with long face-framing layers, slicked back and tucked behind the ears, and has a build described as thick heavy-set build. The woman's complexion is clear and taut, with bright, clear eyes.

Works with
----------
- Forge Neo with Dynamic Prompts (sd-dynamic-prompts v2.17.1): tested, works.
- Guyanonymous' Prompt Studio v3.4 (https://github.com/Guyanonymous-x/guyanonymous_prompt_studio): tested in Chrome, works. A bare __name__ finds the list in any subfolder; names inside picked lines are filled; a full path from the module folder works too (for example __people/body/nudity/irnude_prompt__). A partial path shows "Missing". When two files have the same name, it uses the first in sorted path order.
- SD.Next: its guide says bare names work in subfolders; not tested here.
- ComfyUI wildcard nodes: not tested; their guides show folder/name calls, so bare names may not be found.
- The basic "stable-diffusion-webui-wildcards" extension: does not work (see above).

Lists that call other lists
---------------------------
Many lists are templates: their lines call other lists, which can call more lists, several layers deep. If your tool does not fill nested names fully, or stops at a fixed depth, raw text such as __name__ is left in the final prompt. Check a few prompts before a big batch, and make sure your tool's wildcard depth or recursion setting is on.

Names in prompts with two or more people
----------------------------------------
Image models tend to mix up several people in one picture. So these prompts name everyone first ("The photo contains two people, Nancy and Alan."), describe each person after their name, and then use the names for place, pose and action. The names are only there to keep people apart. By default they come from a widely used pool of first names that fit each person; in faith and culture scenes people get names from their own tradition where those are known, and real historic and religious figures keep their own names.

More
----
License: LICENSE.md in this zip (PolyForm Noncommercial 1.0.0).
Guyanonymous' Wildcards 2027 on GitHub, the place for every 2027 version: https://github.com/Guyanonymous-x/guyanonymous_wildcards_2027
