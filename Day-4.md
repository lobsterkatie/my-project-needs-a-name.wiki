## Maybe I Should Make a 3.0 List

Another day, another feature pushed to 2.0. This is what it's like, I guess? I spent the first part of the morning working on getting the many-to-many relationship from a single table to itself working (I think I got it to work -- I never did get to test it), before Meggie (probably correctly) pointed out that this whole who's-following-whom business was taking forever and wasn't *really* necessary for an MVP. So, off to 2.0 it went.

Fast forward to the afternoon, which found me struggling to make sense of subclassed tables and how they (along with my three-level hierarchy of workouts, pieces, and splits) affected the relationships between my tables, and more specifically, how to implement all those relationships. I found myself needing to do filtered backrefs, backrefs which ideally would make more than one jump, backrefs which I wanted to be unions, and so on and so forth, and I had no real idea how to do any of it. I was also doing a fairly effective job of tying my brain into not just *a* knot, but what felt like *many* knots.

But along came Leslie, who spent 45 minutes (at least) enthusiastically diving into my data model and working through everything with me. I hadn't worked with her much before, but she was great. We talked through a whole bunch of things, but the long and short of it is: now I have a simpler data model. I'm giving up controlling from within the database, for instance, things like the fact that distance-based piece templates *must* have a distance specified (and *can't* have a time specified), or the fact that it makes no sense to ask a person who just rowed a 5K, 'How far did you row?', instead letting all of that be controlled by the front end. Belt *or* suspenders, but I guess as long as my metaphorical pants don't fall down, for 1.0 that's okay. More pushed to 2.0. I'm beginning to think I should make a 3.0 list...

BUT: the good news is, with my new simplified data model, I'm now *almost* done with my model.py file. Finally! Or... almost finally!

Now to find a way to organizedly keep track of all the tabs I have open with information on how to do stuff I'm now not doing until later.

[Almost the end of the week...](https://github.com/lobsterkatie/my-project-needs-a-name/wiki/Day-5)