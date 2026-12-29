Guyanonymous' Wildcards 2027: People v6.0
=========================================

File: Guyanonymous_Wildcards_2027_CORE_People_v6.0.zip (version v6.0)
Part of the core: People, Clothing and Helpers are always installed together, all three at v6.0.

What it holds: the bare physical appearance of people, without clothing: women, men, gender_diverse (trans, intersex, nonbinary) and anyone; by age band with Body, face_and_skin, Hair, Aids and Whole folders; shared features, builds, heritage, ages, plain nudity, body states, groups and life events.

26,144 lists in 303 folders. 260 of them end in _prompt: each of those builds a whole prompt.

Top folders (lists in each):
  ages (1,367)
  anyone (2,832)
  body (716)
  demographics (63)
  features (7,723)
  gender_diverse (895)
  groups (675)
  heritage (2,708)
  life_events (822)
  men (3,845)
  shared_pieces (47)
  size_changes (213)
  women (4,238)

New in v6.0: features\injuries (6,920 lists), the injury lists (PG-13) of the section from injuries to funerals. 102 injuries, each with where it is on the body (inj_<injury>_name), the wound (_wound), its size and shape (_extent), its causes, and seven stages: the first hour, a day, three days, a week, two weeks, six weeks and months later, with care and without, for three skin groups. The inj_cause_<cause> lists pick one injury of a cause. The prompts that join these lists into whole scenes are in Medical Graphic (graphic_inj_<injury>_l1_prompt to _l3_prompt).
Please note: the new injury lists are far from perfect, but they give a good start for many injuries.
Also new for Raise the Bar: heritage looks for 12 peoples of the past and for the Dogon, Balinese and Yoruba (heritage), Homo erectus and Neanderthal makers (features\hominins), and Movember mustache stages, fake mustaches and styles for every gender.

Good first ones:
  __ill_prompt__
  __tat_prompt__
  __date_prompt__
  __life_prompt__
  __adorn_prompt__
  __event_prompt__
  __evgrp_prompt__
  __groom_prompt__

How to use a name
-----------------
Type a list's name between double underscores in your prompt, for example __ill_prompt__. Each time a picture is made, one line of the list is picked at random, and any names inside that line are filled in too. The catalog_people_v6.0.pdf in this zip lists every folder and every list name of this module; names in bold end in _prompt and are good places to start. The full guide is README_Guyanonymous_Wildcards_2027.txt (in the People zip and the release folder).

Install
-------
1. Install and switch on a wildcard extension, for example Dynamic Prompts (see below). It is not required, but it makes things easier.
2. Find the Dynamic Prompts wildcards folder: extensions\sd-dynamic-prompts\wildcards\ inside your Forge or A1111 folder, or the folder set in Dynamic Prompts' settings.
3. Unzip this zip into that wildcards folder, together with the three core zips (People, Clothing, Helpers) and any add-ons you want, all into the same folder. Each zip makes its own folder (for example people\); keep its folders as they are.
4. Restart the UI so Dynamic Prompts finds the new lists.
This README file sits at the top of the zip, so it can show in Dynamic Prompts' list of wildcards as __README_people__. That entry is harmless; ignore it.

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
