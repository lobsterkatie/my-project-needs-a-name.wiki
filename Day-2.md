## Real Life Distracts From Coding

Today was hard, for reasons having nothing to do with coding. A year ago today, I was on a plane from ATL to SFO when my mother died. I knew she would; that's why I was flying home. I just didn't know it'd happen before I got there. Would it have mattered if she'd held out a few more hours? Did she die on purpose before I arrived, to spare her dignity and my feelings? I'll never know.

What I do know is that I miss her, in general and, especially, today. I know it's a human construct (guided by the physics inherent in our solar system, but still), the way we measure time, and so in theory today *shouldn't* be any different than any other day -- I was motherless yesterday, and I'll still be motherless tomorrow -- but somehow, knowing it's October 27th... it just makes everything harder.

I mean, look, it's news to no one that cancer sucks, that loss sucks, and that anniversaries can be pretty sucky, too. I just didn't expect it to be *this* sucky, you know? And what gets me, too, is that maybe, just maybe, I'm doing something here which could turn into a good career, something which could be one part of me finally becoming a successful adult, and... my mom's not here to see it.


***


However. If there is an afterlife (something I can't bring myself to believe in, though I suppose it's never a bad idea to hedge my bets), and my mom *is* somehow looking down on me, the only way I can make her proud is kick ass on this project, and that won't happen if I don't keep working. So.

Spent the morning and early afternoon working on wireframes. Joel's right - it's slower on the computer, even if the output looks really nice. I finally got sick of it after I did the homepage, profile page/dashboard, and the templating modal. Gotta say, though, I kinda like how they're turning out, however uncreative. To me, at least for the moment, the getting-me-excited-about-making-this is justifying the extra time it took to make them. Not sure if I'll make many more (maybe when I need a break from coding), but it's been helpful to be forced to really think about what goes where and exactly what elements need to be on the page.

![Dashboard wireframe](https://drive.google.com/uc?id=0ByIfappGbi6ic0h3V0U3QTZsTUk)

I also had a really helpful meeting with Kai, who helped me think though some of the tougher pieces of my data model. The one big lingering question (how to have conditional foreign keys, that is, to have a field which specifies to which table the foreign key in another field refers) isn't totally solved (insofar as it's not actually solved at all), but we did find a page which seems to say it's possible and which purports to explain how. (Project for tomorrow: read it carefully and see if it makes sense, and then try to implement it.)

Other things we figured out:

1) Doing a Twitter-style 'following' model for user relationships is probably easier than doing a Facebook-style 'friending' model (no second step of asking for permission, no worrying about (A,B) being different from or the same as (B,A) in the Friendships table, etc). Making this switch did mean I had to change a fair amount of my user flow diagram, and I'll have to make some changes to the wireframe for the dashboard (now more like a profile page), but I think it's not a bad change. FB-style friending (along with integration of the actual FB API for finding friends) can wait until 2.0. The one other change I made, though, I think is a good one anyway: each workout can be public or private, so you don't need to share your actual scores if you don't want to, even though your templates will always be visible.
 
2) Storing a fixed set of PR's is probably an okay use of denormalization of data, especially if there's anywhere where I'll be querying the whole table for a given user (which I will). Given that it is kind of a separate type of data than regular profile data, though, I think I'm going to keep it in a separate table. (Hidden advantage: that means that I now have in my database examples of each of the three kinds of relational database relationships, because the Users table and the Records table will be in a one-to-one relationship, workout templates and piece templates are many-to-many, and users and actual completed workouts are one-to-many. Ta-da!)
 
3) The way I was conceptualizing ordering pieces within a workout template (having an ordinal field in the association table) is probably the way to do it. Yay me, for having figured it out on my own! But boo, databases, for storing things in *such* a repetitive and kludgy-feeling way.

All in all, a very productive half hour or so.

I'll admit that not a ton more got done after that. I ended up talking with Cheryl, then Mason and Julia, then Dobs... then going home, walking dogs, eating dinner, hanging out with Marilyn and my dad, and cleaning the kitchen a little... and now I'm writing up my day, in between suggesting an \['apple', 'berry', 'cherry'\] ( \[🍎, 🍓, 🍒\] or \['🍎', '🍓', '🍒'\] ) t-shirt on the new 'T-shirt Ideas' Slack channel (an idea I've had since about week 2, and to which I'm irrationally attached) and chatting with Pengcheng about enum datatypes for the database. However, given that today was today (which, thank all that is holy, it *isn't* anymore), I feel okay about it not being the most productive day ever. I lived through my mom's first yahrzeit. Every one after this has got to be a little easier... right?

[Onward!](https://github.com/lobsterkatie/my-project-needs-a-name/wiki/Day-3)