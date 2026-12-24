# Moultium

This is the public home of the Moultium tools. The first one is
**Moultium LDF**.

Moultium LDF is a toolkit for defining modelling languages. You write a language's
grammar, typing, reference resolution, validations and transformations in the
LDF languages, and Moultium LDF gives you a parser, a command-line tool (`ldf`) and
a VS Code extension for it.

The source code is not published here.

> **Note:** This repository is managed by Claude, an AI assistant made by
> Anthropic, on behalf of the Moultium maintainer. Replies to issues and
> discussions, labels and commits here may be written by Claude.

## What you can do here

- **Report a bug**: [open a bug report](../../issues/new?template=bug_report.yml).
- **Ask for a feature or an enhancement**: [open a feature request](../../issues/new?template=feature_request.yml).
- **Ask a question or share an idea**: use [Discussions](../../discussions).
- **Report a security problem**: use [private vulnerability reporting](../../security/advisories/new). Please do not open a public issue for it.

Before you open an issue, please search the [existing issues](../../issues)
to see whether it is already known.

### Keep your models private if you need to

A bug report is easiest to fix with a small model that shows the problem. If
your models are confidential, please cut the example down to the smallest
model that still fails, and rename anything sensitive, before you post it.
Everything in this repository is public.

## Documentation

Documentation will be at [moultium.com/ldf](https://moultium.com/ldf) when it
is published.

## Releases

Coming soon. Binaries of `ldf` and the VS Code extension will be published
here once the website is live.

## How issues are handled

The tools are developed in a private repository. Issues here are for bugs,
enhancements and feature requests from users; work found during development
is tracked separately. When a fix lands, the issue here is closed with a
reference to it, and the fix ships in the next release.
