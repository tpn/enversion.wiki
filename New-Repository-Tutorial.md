Once you've [installed Enversion](/tpn/enversion/wiki/Installation/), you should be able to run the ``evnadmin`` command:

```
% evnadmin
Type 'evnadmin <subcommand> help' for help on a specific subcommand.

Available subcommands:
    analyze
    create
    disable-remote-debug (drd)
    doctest
    dump-config (dc)
    dump-default-config (ddc)
    dump-hook-code (dhc)
    enable
    enable-remote-debug (erd)
    find-merges (fm)
    fix-hooks (fh)
    purge-evn-props (pep)
    root-info (ri)
    run-hook (rh)
    selftest
    show-config-file-load-order (scflo)
    show-repo-hook-status (srhs)
    show-repo-remote-debug-sessions (srrds)
    show-roots (sr)
    toggle-remote-debug (trd)
    version

```

For commands that have a short alias in parenthesis, you can type that instead of typing the full command name; i.e. ``evnadmin scflo`` instead of ``evnadmin show-config-file-load-order``.  However, for this guide, I'll use the full versions for all command names so it's more obvious what's being done.

Let's change into a temporary directory and create a new, Enversion-enabled Subversion repository:

```
% cd ~/tmp
% ls
% evnadmin create foo
% ls
foo
% svn info file://`pwd`/foo
Path: foo
URL: file:///Users/Trent/tmp/foo
Relative URL: ^/
Repository Root: file:///Users/Trent/tmp/foo
Repository UUID: 7f0997a5-8924-49e4-bb99-55b9bed51a34
Revision: 0
Node Kind: directory
Last Changed Rev: 0
Last Changed Date: 2013-11-22 21:00:03 -0500 (Fri, 22 Nov 2013)
```

The command ``evnadmin create foo`` is intended to be analogous to the svn equivalent: ``svnadmin create foo``.  It creates a Subversion repository, then enables Enversion functionality against it.  By that, I specifically mean that it has inserted itself into all the Subversion hooks for that repository.

You can view this via the ``evnadmin show-repo-hook-status`` command.

```
% evnadmin show-repo-hook-status foo 
+-------------------------------------------------------------------------+
|                     Repository Hook Status for 'foo'                    |
|                          (/Users/Trent/tmp/foo)                         |
+-------------------------------------------------------------------------+
|         Name        | Exists? | Valid? | Exe? | Cnfgrd? | Enbld? | Rdb? |
+---------------------|---------|--------|------|---------|--------|------+
|  post-revprop-change|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|         start-commit|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|            post-lock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|             pre-lock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|          post-unlock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|           pre-unlock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|           pre-commit|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|          post-commit|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|   pre-revprop-change|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|=====================|=========|========|======|=========|========|======|
|               evn.sh|    Y    |   Y    |  Y   |   9/9   |  9/9   |  -   |
+-------------------------------------------------------------------------+
```

A lot of work has been done to ease the administrative burden associated with managing hooks.  This has two parts: detecting when a hook is invalid or has some other issue (like not having executable permissions set), and then providing a simple way to fix all issues that would possibly prevent hooks from working properly.

The first step, showing the status of repository hooks, is handled by the ``evnadmin show-repo-hook-status`` command, depicted above.  The second step, automatically fixing any issues, is handled by ``evnadmin fix-hooks <repo>``.

Let's purposefully butcher the state of all the hooks, and watch how Enversion deals with it.  (I remove all the *.tmpl hooks just to make the output of ``ls -la`` a little cleaner.)

```
% cd foo/hooks
% rm *.tmpl
% ls -la
total 80
drwxr-xr-x  21 Trent  staff  714 Nov 23 17:12 .
drwxr-xr-x  10 Trent  staff  340 Nov 23 12:29 ..
-rw-r--r--   1 Trent  staff    0 Nov 23 12:29 evn-post-commit
-rw-r--r--   1 Trent  staff    0 Nov 23 12:29 evn-post-lock
-rw-r--r--   1 Trent  staff    0 Nov 23 12:29 evn-post-revprop-change
-rw-r--r--   1 Trent  staff    0 Nov 23 12:29 evn-post-unlock
-rw-r--r--   1 Trent  staff    0 Nov 23 12:29 evn-pre-commit
-rw-r--r--   1 Trent  staff    0 Nov 23 12:29 evn-pre-lock
-rw-r--r--   1 Trent  staff    0 Nov 23 12:29 evn-pre-revprop-change
-rw-r--r--   1 Trent  staff    0 Nov 23 12:29 evn-pre-unlock
-rw-r--r--   1 Trent  staff    0 Nov 23 12:29 evn-start-commit
-rwxr-xr-x   1 Trent  staff  923 Nov 23 12:29 evn.sh
-rwxr-xr-x   1 Trent  staff  127 Nov 23 12:29 post-commit
-rwxr-xr-x   1 Trent  staff  127 Nov 23 12:29 post-lock
-rwxr-xr-x   1 Trent  staff  127 Nov 23 12:29 post-revprop-change
-rwxr-xr-x   1 Trent  staff  127 Nov 23 12:29 post-unlock
-rwxr-xr-x   1 Trent  staff  127 Nov 23 12:29 pre-commit
-rwxr-xr-x   1 Trent  staff  127 Nov 23 12:29 pre-lock
-rwxr-xr-x   1 Trent  staff  127 Nov 23 12:29 pre-revprop-change
-rwxr-xr-x   1 Trent  staff  127 Nov 23 12:29 pre-unlock
-rwxr-xr-x   1 Trent  staff  127 Nov 23 12:29 start-commit
```

Let's remove `evn-post-commit` and `evn-pre-revprop-change`:

```
% rm evn-post-commit
% rm evn-pre-revprop-change
%
```
This has the effect of instantly disabling Enversion during the *post-commit* and *pre-revprop-change* hook phases.  This is referred to as *enabled*; a hook is considered enabled if a file exists in the `hooks` directory with the name `evn-<hook-phase>`, i.e. `evn-pre-commit`, `evn-post-commit`, etc.

This allows you to quickly disable (``rm foo/hooks/evn-pre-commit``) and enable (``touch foo/hooks/evn-pre-commit``) individual hooks on a live repository without having to enable/disable Enversion altogether.

Whether or not a hook is considered to be *enabled* is depicted by the `Enbld?` column (Y = enabled, N = disabled) of the `show-repo-hook-status` command.

Next, we'll take out the special `evn.sh` launch string from the `pre-commit` hook:
```
% cat pre-commit
#!/bin/sh

$(dirname "$0")/evn.sh $(basename "$0") $* || exit 1

exit 0

$(dirname "$0")/evn.sh $(basename "$0") $* || exit 1

%
```

(If you're wondering why `$(dirname "$0")/evn.sh $(basename "$0") $* || exit 1` occurs twice, I was thinking the same thing!  That's a bug, I've raised [issue9](/tpn/enversion/issue/9/).)

So, let's take out the evn.sh launcher line:
```
% cat post-commit | grep -v evn.sh > pre-commit
% cat pre-commit
#!/bin/sh


exit 0


%
```

And finally, let's mess up some permissions:

```
% chmod 600 post-commit 
% chmod 644 evn.sh
```

Now, let's see what ``show-repo-hook-status`` has to say now, after we've butchered everything:

```
% pwd
/Users/Trent/tmp/foo/hooks
% cd ../../
+-------------------------------------------------------------------------+
|                     Repository Hook Status for 'foo'                    |
|                          (/Users/Trent/tmp/foo)                         |
+-------------------------------------------------------------------------+
|         Name        | Exists? | Valid? | Exe? | Cnfgrd? | Enbld? | Rdb? |
+---------------------|---------|--------|------|---------|--------|------+
|  post-revprop-change|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|         start-commit|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|            post-lock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|             pre-lock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|          post-unlock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|           pre-unlock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|           pre-commit|    Y    |   -    |  Y   |    N    |   N    |  N   |
|          post-commit|    Y    |   -    |  N   |    Y    |   N    |  N   |
|   pre-revprop-change|    Y    |   -    |  Y   |    Y    |   N    |  N   |
|=====================|=========|========|======|=========|========|======|
|               evn.sh|    Y    |   Y    |  N   |   8/9   |  6/9   |  -   |
+-------------------------------------------------------------------------+
%
```

Compare the Ns against the previous Ys.  It detected all of the things we purposefully broke.  Luckily, it's easy enough to fix:

```
% evnadmin fix-hooks foo
Fixing repository hook 'pre-commit'...
    Configuring for use with Enversion.
Done!
Fixing repository hook 'post-commit'...
    Setting correct file permissions.
Done!
Fixing hook 'evn.sh' for repository '/Users/Trent/tmp/foo'...
    Setting correct file permissions.
Done!
```

That was easy!  Let's see what `show-repo-hook-status` says now:

```
% evnadmin show-repo-hook-status foo
+-------------------------------------------------------------------------+
|                     Repository Hook Status for 'foo'                    |
|                          (/Users/Trent/tmp/foo)                         |
+-------------------------------------------------------------------------+
|         Name        | Exists? | Valid? | Exe? | Cnfgrd? | Enbld? | Rdb? |
+---------------------|---------|--------|------|---------|--------|------+
|  post-revprop-change|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|         start-commit|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|            post-lock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|             pre-lock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|          post-unlock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|           pre-unlock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|           pre-commit|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|          post-commit|    Y    |   -    |  Y   |    Y    |   N    |  N   |
|   pre-revprop-change|    Y    |   -    |  Y   |    Y    |   N    |  N   |
|=====================|=========|========|======|=========|========|======|
|               evn.sh|    Y    |   Y    |  Y   |   9/9   |  7/9   |  -   |
+-------------------------------------------------------------------------+
%
```

That looks better.  But what about the two that are showing as not enabled?  `post-commit` and `pre-revprop-change`?  As mentioned previously, we can toggle a hook on and off simply by the presence of a file name `evn-<hook-name>` in the hooks directory.

In our example, we removed `evn-post-commit` and `evn-pre-prevprop-change`, which is why they both show as disabled in the hook status table.

We can enable them again by simply `touch`ing each file:
```
% touch foo/hooks/evn-post-commit
% touch foo/hooks/evn-pre-revprop-change
% evnadmin show-repo-hook-status foo    
+-------------------------------------------------------------------------+
|                     Repository Hook Status for 'foo'                    |
|                          (/Users/Trent/tmp/foo)                         |
+-------------------------------------------------------------------------+
|         Name        | Exists? | Valid? | Exe? | Cnfgrd? | Enbld? | Rdb? |
+---------------------|---------|--------|------|---------|--------|------+
|  post-revprop-change|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|         start-commit|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|            post-lock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|             pre-lock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|          post-unlock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|           pre-unlock|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|           pre-commit|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|          post-commit|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|   pre-revprop-change|    Y    |   -    |  Y   |    Y    |   Y    |  N   |
|=====================|=========|========|======|=========|========|======|
|               evn.sh|    Y    |   Y    |  Y   |   9/9   |  9/9   |  -   |
+-------------------------------------------------------------------------+
%
```

When would you enable/disable an individual hook?  Under normal circumstances, you wouldn't.  The functionality is really provided when dealing with unexpected issues -- if a problem occurs with Enversion and Subversion commits are getting rejected at the pre-commit stage, you can quickly disable the pre-commit hook (`rm foo/hooks/evn-pre-commit`) to allow commits to go through once again, whilst investigating things in the background.




