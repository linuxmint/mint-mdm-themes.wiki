Communication between MDM and an HTML5 themes happens in two ways:
MDM calls a set of globally defined JS functions,
while your theme's JS may use the `alert` function to pass specially formatted messages to MDM.
Two of these message types are `USER###` and `LOGIN###`, which we will take a closer look at.

The idea of `USER###username` is fairly simple to grasp, it is used to tell MDM which user is going to attempt a login.
`LOGIN###` can have two meanings: You can either use `LOGIN###username` to tell MDM the name of a user who is going to attempt to log in, or use `LOGIN###password` to tell MDM the password. How MDM is going to interpret the string following `LOGIN###` depends on which state it's currently in – which can be confusing. MDM will expose that state by calling either `mdm_prompt()`, which means it's expecting a username, or `mdm_noecho()`, which means it's expecting a password¹.

### Why are there two ways of telling MDM about a username? ###
The ambigous meaning of `LOGIN###` is evidence to the traditional two-step login process on command lines, where first you'd input a username, confirm it via Return, then input a password. However since MDM provides a graphical interface it is possible that you want to abort the current username selection and directly choose a different one. Therefore `USER###` offers the possibility to always choose a username regardless of MDM's current state.

### MDM's login states

The way MDM switches between its various states is not as simple as you might expect. Let's assume user **joe** has the password **1234**. Let's also assume nobody has ever logged in on the machine before, so MDM won't try to guess who is going to log in next.

When the login mask loads, MDM will call `mdm_prompt()`. We now have two options to tell MDM about Joe, by calling either `alert("USER###joe")` or `alert("LOGIN###joe")`. The two function *almost* the same, but there are some differences which we will get to later.
First of, regardless of which version we chose, MDM will immediately call `mdm_set_current_user("joe")` to confirm the username (even if that username doesn't exist!) followed by `mdm_noecho()` to indicate it's now expecting a password. If we send the correct password via `alert("LOGIN###1234")` the login attempt will succeed and we are done.

However if we use the *wrong* password, things get tricky. If we used **`LOGIN###joe`** before to tell MDM the username, MDM will drop back to expecting a username, which it indicates by calling `mdm_set_current_user("")` followed by `mdm_prompt()` (after a short waiting period).
If we used **`USER###joe`**, MDM will instead remain in its current state and again call `mdm_set_current_user("joe")` followed by `mdm_noecho()`. However once Joe has entered an incorrect password *3 times*, MDM will also drop back to expecting a username (`mdm_set_current_user("")` & `mdm_prompt()`).

So at this point we've seen that MDM behaves differently after calling `USER###username` or `LOGIN###username`. There are a few more cases to consider.

1. Calling either `USER###username` or `LOGIN###username` (while MDM is expecting a username) with a username that doesn't exist. In both cases MDM will behave as described above, except that of course every login attempt will fail.

2. Calling `alert("USER###")` (without a username) causes behaviour identical to entering an invalid password: If we called `alert("LOGIN###joe")` before, MDM will drop back to expecting a username immediately. However if we called `alert("USER###joe")` before, this will count as one of the 3 possible invalid login attempts.

3. For the example above we assumed that MDM will not try to guess a username. In fact MDM will usually call `mdm_set_current_user("joe")` on startup, provided Joe was the last user to log in on the machine. The state MDM is in at this point is the same as if we had called `alert("LOGIN###joe")`, meaning that MDM will drop to expecting a new username after a single failed login attempt.


### Why does it matter? ###

If you're writing a theme that uses the traditional two-step login scheme (via a single input) you can just use `LOGIN###` and MDM's underlying architecture will be playing right along.
However if you're trying to implement a single-step login, with one input for the username and one for the password, things may get tricky. You'll have to figure out which messages to use when calling `alert` and in which order. Regardless of what you call, you'll also have to wait for MDM's reactions. Calling `alert("LOGIN###joe"); alert("LOGIN###1234")`, i.e. without a delay in between, will simply ignore the second call and still expect a password.

A good way to do it may be to always call `alert("USER###joe")`, then wait for MDM to call `mdm_noecho()` and follow it with `alert("LOGIN###1234")`. That way each time the user submits an incorrect password the username will also be set again and the 3-times counter before MDM will call `mdm_set_current_user("")` is reset.

But you also have to prevent the user from sending input while MDM is waiting before replying to an invalid login attempt. Anything sent during that time will also be ignored by MDM. The best way to deal with MDM's waiting periods is probably to temporarily block all user inputs.

I will try to create a JS library that provides an easy to use interface for a single-step login as well as the traditional two steps. The version I'm currently using in my own theme ([MDModern](https://github.com/philer/MDModern)) works for most cases but I recently discovered some issues which is the main reason for me writing this. Feel free to contact [me at forums.linuxmint.com](http://forums.linuxmint.com/memberlist.php?mode=viewprofile&u=148970) if you have any questions or suggestions.

---
¹ Note that both of these functions will be called with a string parameter. Since that parameter may be translated into different language we cannot rely on a definitive value.
