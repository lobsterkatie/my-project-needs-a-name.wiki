## And so it begins...

I'd already worked some on my data model, but it needed refinement, and I hadn't added anything about templating or 'friends' yet, so that was task #1. I talked with Meggie for a long time, and she suggested separating *what* was done (the workout 'assignment'/template) from *how* it was done (the workout 'results'/data). She also suggested subclassing an abstract piece template class, to account for the differences (but mostly similarities) between distance-based pieces and time-based pieces. I figured out a) only the concrete classes show up as tables, and b) that actually piece templates and workout templates are in a many-to-many relationship (not a many-to-one relationship, as you might reuse a piece in a number of different workouts). Many-to-many -- that means an association table! 

But now I've got a problem, that I still haven't figured out how to solve in any non-kludgy way: any given workout-piece pairing might have a link to a distance piece or a time piece. In other words, the foreign key might refer to one of two different (sibling) tables. Ideally that record in the workout-piece association table could just say *which* piece table to look in, but I don't know of any mechanism to handle that. It was late when I figured out that this was a question, though, so I put it out to HackySlack instead of into the help queue. Stefanie wrote back right away (she was on the Muni on her way home), but could only see so much on her phone. Pengcheng also wrote in offering to help, but no answers from either yet (can't blame them; it's late). I'll put it out to the help queue tomorrow and see what I can find out. (It would be nice if I could do it the way I'm thinking; it'd take me down from my current 14 tables to something closer to 8.)

In other news of the day, I realized that interval workouts are going to be an absolute *nightmare* to model (and are therefore relegated to version 2.0), I made a user flow for the MVP, and started a list of other 2.0ish ideas/features. (Mini-project for soon: make that list be a page on here, and link to it.)

Tomorrow, wireframes. Design, eek! How the heck should I know what this this is supposed to look like?? I guess I'll figure something out... 

For now, though, it's almost 1:30, and I'm going to bed.

***

For the record, here's the current version of the data model:

![Data Model](https://drive.google.com/uc?id=0ByIfappGbi6iZGdsTkhtN1FudUE)

And the user flow diagram:

![User Flow](https://drive.google.com/uc?id=0ByIfappGbi6iN2o5QlFHODZqbkk)

[What? Another day of this?](https://github.com/lobsterkatie/my-project-needs-a-name/wiki/Day-2)

