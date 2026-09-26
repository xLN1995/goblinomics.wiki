Found something broken? Please tell me. It's a beta, and bugs I don't know about don't get fixed.

Open an issue at https://github.com/xLN-Coding/goblinomics/issues. You'll need a (free) GitHub account.

### What helps

**The Lua error, if there was one.** WoW hides most errors by default. Install BugGrabber and BugSack; BugSack collects every error with the full text. Copy the Goblinomics one into the issue. If the same error shows up many times, one copy is enough, but mention the count.

**The output of `/gob status`.** It prints the version and which modules are loaded. Many "it doesn't work" issues turn out to be a module that's switched off or a folder that didn't get installed.

**What you did.** "Opened the mailbox with three auction sales, clicked open all, one sale ended up under Mail" is something I can reproduce. "Ledger is wrong" isn't.

**For wrong values:** the output of `/gob price` with the item link, and which price addon you use.

**For stutters or lag:** run `/gob perf reset`, play until it happens again, then run `/gob perf` and paste the output. It lists how much time each part of Goblinomics took and how much memory it uses, so I can see which part misbehaves.

### Before you post

A quick search through the existing issues saves us both time. If someone already reported it, a comment with your details is still welcome.

And if you just installed or updated: did you restart the game completely? New addon folders aren't picked up by `/reload`.
