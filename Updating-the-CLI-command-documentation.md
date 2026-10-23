The [Home](Home) page is generated from the CLI's own command definitions (descriptions, help text, arguments and options) with the `export-commands` command. Don't edit it by hand; regenerate it.

Regenerate it after a PR that adds, removes or renames a command, or changes its description, help, arguments or options, **has been merged to `trunk`**. Generating from an unmerged branch documents code that can still change.

## Steps

1. Update your CLI checkout to the latest `trunk`:

   ```
   team51 list --force-update
   ```

   This is the normal self-update: it stashes any local changes, checks out `trunk` and hard-resets to `origin/trunk`.

2. Clone the wiki, or `git pull` if you already have it:

   ```
   git clone git@github.com:a8cteam51/team51-cli.wiki.git
   cd team51-cli.wiki
   ```

3. Export the commands over `Home.md`:

   ```
   SHELL=/bin/zsh team51 export-commands --format=md --destination=Home.md --dev
   ```

   - Run it through the installed `team51` command, not `php team51-cli.php`. The `completion`, `help` and `list` examples on the page use the path the CLI was started from, and this gives `/usr/local/bin/team51`.
   - `SHELL=/bin/zsh` keeps the `completion` examples on zsh whatever shell you use.
   - `--dev` skips a second update check.

4. Replace your local paths:

   ```
   sed -i '' "s#$(realpath /usr/local/bin/team51)#/usr/local/bin/team51#g" Home.md
   sed -i '' "s#'$(pwd -P)'#'.'#g" Home.md
   grep -n "/Users/" Home.md
   ```

   Symfony writes the resolved location of `team51-cli.php` into the `completion` command's `eval` example. Options whose default is the current directory, such as `--snapshot-dir`, print the folder you exported from, which is this wiki checkout; the second line shows them as `'.'`. The repository and this wiki are public, so without this step your home directory path is published. The `grep` should print nothing.

5. Review, commit and push:

   ```
   git diff --stat
   git commit -am "Regenerate command docs from trunk (<hash>)"
   git push
   ```

   The first line of `Home.md` shows the commit the docs were generated from, e.g. `Team51 CLI 12afc43 (2026-10-02)`. Use that hash in the commit message.
