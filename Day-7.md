## Day 7

Today (yesterday) blended so much into tomorrow (today) that it's a little hard to keep track. It was day 1 of a resumption of BLTC, which turns out (when you've lost your tolerance) to make it really easy to just keep going and going and going, and really hard to sleep once you finally stop and try to get some rest. Eating also becomes a thing you forget to do (as I'm being reminded). Ah, well. I'll adjust.

And so here I am at Hackbright at crew hour, which is appropriate, I suppose, as that's what time I'd be anywhere to erg... and trying to gather my thoughts, both about what I did today (yesterday) and what I'm going to do tomorrow (today). As for the former, my 'quick project' of finishing up user registration and login/logout turned out to take all day (and all night). There were a million little things to tweak, and I kept realizing I was doing things a dumb way, and going back and redoing them... not helpful, I know, but hard to pull myself away from. But, things I learned/got working:

Cross-linking modals: combine the closing code from the close button and the opening code from the opening button on the navbar, stick it on a regular link, and voilà! Your login and registration modals crosslink, kinda like this: 
    ```Already registered? Click here to
    <a data-toggle="modal" href="#" data-dismiss="modal" data-target="#loginModal">
        login.
    </a>```