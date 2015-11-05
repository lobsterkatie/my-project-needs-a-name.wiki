## I Outlasted the BART

Today (yesterday) blended so much into tomorrow (today) that it's a little hard to keep track. It was day 1 of a resumption of BLTC, which turns out to make it really easy (when you've lost your tolerance) to just keep going and going and going, and really hard to sleep once you finally stop and try to get some rest. Eating also becomes a thing you forget to do (as I'm being reminded). Ah, well. I'll adjust.

And so here I am (still) at Hackbright at crew hour, which is appropriate, I suppose, given that I'm working on an erging project... and trying to gather my thoughts, both about what I did today (yesterday) and what I'm going to do tomorrow (today). As for the former, my 'quick project' of finishing up user registration and login/logout turned out to take all day (and all night). There were a million little things to tweak, and I kept realizing I was doing things a dumb way, and going back and redoing them... not helpful, I know, but hard to pull myself away from. But, things I learned/got working:

Cross-linking modals: combine the closing code from the close button and the opening code from the opening button on the navbar, stick it on a regular link, and voilà! Your login and registration modals crosslink, kinda like this: 

```html
Already registered? Click here to
<a data-toggle="modal" href="#" data-dismiss="modal" data-target="#loginModal">
    login.
</a>
```
which comes out like this:

![the actual link of the cross-link](https://drive.google.com/uc?id=0ByIfappGbi6iNTFucFBYMU8zY3c).

Nifty!

Code for form validation remotes on the Flask end: I did a bunch of refactoring (more than one round, I think, though who can remember?) to clean up my code checking the database for the existence (or lack thereof) of a given email or username. It's still not as elegant as I'd like (in some places it can handle either credential with one function, while in others which one's it's dealing with is hard-coded... obviously I like it to be only the former, but it starts to feel like an infinite loop after a while), but it's better.

Code for form validation on the jQuery end: I spent a whole lot of time doing what turned out to be reinventing the wheel, trying to control when my error messages for invalid form entries showed up and hid themselves. Only hours later did I finally understand the documentation for the piece of the plugin which did that for me. Curses! But it did clean up the code a lot.

Login/logout/user registration: All working, more or less! It occurs to me that the hashing of the password really ought to happen on the *front* end, so it's never sent in plain text, but that's a project for tomorrow (today). I also haven't figured out what the right thing to do is if someone somehow manages to try to call the login route when there's already a user logged in. Later. At some point.
