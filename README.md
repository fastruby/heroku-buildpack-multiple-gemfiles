# Multiple Gemfiles for Dokku

A buildpack that gives your Ruby app the ability to run with multiple Gemfiles. It works
alongside a Ruby buildpack (originally written for Heroku, adapted for Dokku).

You may want to use this during Rails upgrades to run two Rails versions simultaneously in the
same environment. For example, you could have some apps running the current Rails version, and
others running the next Rails version.

- Capable of running 2 different gemfiles `Gemfile` and `Gemfile.next` from one slug
- Allows you to run two Rails versions across different Dokku apps (e.g. staging vs production)
- Uses a config var to opt-in to `Gemfile.next` per app

## Setup

1. **WARNING** You should not assume my copy of this repo will continue to exist, or be stable, or secure for your application in the future. Fork this repo so you have a copy under your control under your own GitHub account.

2. Add the buildpack to your app's `.buildpacks` file (after your Ruby buildpack):

```
https://github.com/YOUR-GITHUB-ACCOUNT/heroku-buildpack-multiple-gemfiles
```

3. Create `Gemfile.next` with its dependencies in your project root. This is the same directory as your existing `Gemfile`.

4. Generate `Gemfile.next.lock` by running:
```sh
BUNDLE_GEMFILE=Gemfile.next bundle install
```

5. Commit `Gemfile.next` and `Gemfile.next.lock` to your git repository.

6. To opt an app in to using `Gemfile.next`, set `BUNDLE_GEMFILE`:

```sh
dokku config:set <app> BUNDLE_GEMFILE=Gemfile.next
```

Apps without this config var will use the default `Gemfile`.


## How it works

When Dokku builds your app, these additional steps are performed by this buildpack:

- Installs gems specified in `Gemfile.next.lock` into your slug.

- Writes a shell script in `.profile.d/` which runs on container startup and sets
  `BUNDLE_GEMFILE=$HOME/Gemfile.next` and `DEPENDENCIES_NEXT=true` if either config var is set.


## Rollback to Gemfile

To stop an app from using `Gemfile.next`, unset the config var and redeploy:

```sh
dokku config:unset <app> BUNDLE_GEMFILE
```


## How to run a Rails console using Gemfile.next

```sh
dokku run <app> env BUNDLE_GEMFILE=Gemfile.next bundle exec rails console
```
