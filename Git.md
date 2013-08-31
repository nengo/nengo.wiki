Nengo development happens on Github, which uses the [`git`](http://git-scm.com/) source code management tool. Everyone in the CTN has pull and push access to all of [our repositories](https://github.com/ctn-waterloo).

## Getting started

If you've never used `git` before, a good place to start (whether you've used other similar tools before or not) is [Try Git](http://try.github.io), a short interactive tour of the most common `git` commands. From there, the best way to learn is to keep trying stuff out and Googling for the answers to your questions; but, if you prefer to just read [this list](http://stackoverflow.com/questions/315911/git-for-beginners-the-definitive-practical-guide) seems comprehensive.

## Guidelines

Since everyone in the lab has access to our repositories, we have to follow some rough guidelines in order to make development easier for everyone. These aren't hard and fast rules, but if you're considering going against these guidelines, talk to one of the more `git`-savvy lab members to see if your case is exceptional.

Positive version:

1. Develop on a branch other than `master`.
2. Write good commit messages.
3. Make a pull request when you want feedback on the work going on in your branch, or when you think your branch is ready to be merged into the `master` branch.
4. Give other developers time to review your code; they will merge it into `master` as soon as possible.

Harsh but direct version:

1. Don't commit directly to `master`!
2. Don't write cryptic, uninformative commit messages with no line breaks!
3. Don't merge a branch without making a pull request!
4. Don't merge your own pull request!

Though if you think that's harsh, [this rant](https://github.com/torvalds/linux/pull/17#issuecomment-5654674) will be an eye opener.

## Log messages

When you make a commit, you are given the opportunity to explain what you did in this commit.

If your commit is easy to describe in a sentence, then you can provide it through the command line.

```bash
git commit -m "Added unit tests for Basal Ganglia"
```

This message should be 50 characters long or less, so that when you look at the log on the command line, it fits in the terminal. Try `git log --pretty=oneline --abbrev-commit` to see this in action.

If your commit requires more explanation (e.g., it fixes an open issue), then you are best off doing `git commit`, which will bring up a a text editor (which is [configurable](http://stackoverflow.com/questions/2596805/how-do-i-make-git-use-the-editor-of-my-choice-for-commits)). In the editor, you should write a more detailed message. Here's what your message should look like.

```text
Capitalized, short (50 chars or less) summary

More detailed explanatory text, if necessary.  Wrap it to about 72
characters or so.

Paragraphs should be separated by a blank line.

- Bullet points are okay, too
- Typically a hyphen or asterisk is used for the bullet, preceded by a
  single space, with blank lines in between, but conventions vary here
- Use a hanging indent

The blank line separating the summary from the body is critical
(unless you omit the body entirely); tools like rebase can get
confused if you run the two together.
This is still true if the body consists only of bullet points.
```

## Cheatsheets

Below are some commonly used sets of commands that may be useful for following the guidelines above.

### Make a new branch

The best thing to do before starting to implement anything is to create a new branch with a descriptive name.

```bash
git checkout -b my-new-branch
```

### Make a new branch after doing some development

If you've already started some development on the `master` branch, you can move those changes to a new branch.

```bash
git stash
git checkout -b my-new-branch
git stash pop
```

### Check out a branch on Github locally

This is useful if you're contributing to someone else's branch, or merging it into `master`.

```bash
git fetch origin
git checkout -t origin/their-awesome-branch
```

If this doesn't work in your version of `git`, try

```bash
git checkout --track -b their-awesome-branch origin/their-awesome-branch
```

### Rebase your branch to `master`

Before pushing your work to Github, you should make sure that your branch is up to date. We do this by rebasing.

```bash
git checkout master
git pull
git checkout my-branch
git rebase master
```

### Push a local branch to Github

When you want to make a pull request, you must first push your branch to Github.

```bash
git checkout my-branch  # If you're not already on my-branch
git push origin my-branch
```

### Delete a branch

If your pull request was accepted, then `master` contains your work and you don't need the old branch any more.

```bash
git branch -d my-branch
```

If you're sure that no one else will need your branch, then you can also delete the branch on Github.

```bash
git push origin :my-branch
```
