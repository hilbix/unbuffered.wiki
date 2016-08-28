Notes on `unbuffered`:

There are several ways to make IO unbuffered.  `unbuffered` itself runs unbuffered, but many programs cannot become unbuffered with it.  Unfortunately.

But there is help:

- [stdbuf](https://www.gnu.org/software/coreutils/manual/html_node/stdbuf-invocation.html) is a GNU tool which tries to change the default, how the STDIO library does IO.  Usually, if not running with a `TTY`, IO is done fully buffered, that is 4096 or even more data is buffered within the program before it is flushed to the output.  With `stdbuf` you can switch the default to line buffered or even unbuffered.

- [ptybuffer](https://github.com/ptybuffer/) (another tool from me) is meant to run programs under a `TTY`, such that they start to behave interactively or line buffered.
  - It is not exactly meant for the task to run programs unbuffered (as there is a `TTY` between, which interprets data sent do the program if it is not put into raw mode), instead it was designed to run programs in background while staying able to control them, fully.  Like in a background screen session, but without a screen.
  - You can use it like this: `producer | ptybuffer -dq - command args.. | consumer`.
    - **However beware!**  If the the command produces data too fast such that `ptybuffer` cannot forward it in time to the `consumer`, it will swallow writes to the `consumer`.  This is intentional, because `ptybuffer` is meant to be used concurrently by more than one input/output attached to the command./
    - For example: `ptybuffer -d :8888 /bin/cat` creates something like a very primitive chat system on port 8888.  (Use `telnet HOST 8888` to access it).  In case some of the participants stop accepting the output of `ptybuffer` in this scenario, all others would be hurt, if they need to wait until the culprit catches up.  If you buffer all unread data, this might need an unlimited size of RAM, which, again, is a bad thing.  Hence `ptybuffer` only buffers the last N reads (by default: 1000), and replays them when you connect.  If you do not catch up fast enough, `ptybuffer` will tell you, that some reads are skipped.
  - However it is very good to run "interactive daemons" with it (which is a bit of an Oxymoron), for example programs like [a `Minecraft` server](https://github.com/hilbix/mc).
