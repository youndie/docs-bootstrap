# Analysis: <feature name>

> A working artefact of the branch, `research/analysis-<feature>.md`, written after the research and
> before the backlog items. **Delete it before the branch merges.** What it settles moves out first: a
> decision into the research, a rule into the feature document, an owner into a backlog item's
> acceptance criteria. An item never cites this file as its acceptance: the file will be gone.

This template is not copied into `docs/templates/`. Fill it from what is already written - the brief,
the research, the design, the drafted documents - and, in a repository that has code, from the code.

A cell those sources do not answer is written `?`. **Every `?` and every row without an owner ends as
one of three things**: a decision with its reason, a backlog item, or a line saying it is left out and
what the user sees in its place. Rows with one answer are merged. A row that would only repeat what
is already decided is not written.

## 1. Owner

One row per control a user can see and might press, per business rule, per route, per field a screen
shows. Include what belongs to no screen in particular: how the application starts, moves between
pages and finds out who is signed in.

| Thing | What it does | Item whose acceptance fails without it | If left out: what the user sees instead |
|---|---|---|---|
| | | | |

Being drawn, or being named in a rule, is not an owner. Neither is an item accepted by comparing with
a picture: a dead button matches its picture.

## 2. Shared facts

One row per fact shown or used in more than one place: a price, a name, a date, a count, a status.

| Fact | Every place that shows or computes it | The one rule, and where it is computed | What changes it, and which places then follow |
|---|---|---|---|
| | | | |

## 3. Life cycle

One row per entity, and per anything that carries a date.

| Entity | States, and who moves it | What each move does to other entities | How each move is undone | When its time passes, on an installation that runs for weeks | What can happen twice, or in part |
|---|---|---|---|---|---|
| | | | | | |

## 4. Questions to every command and page

Not a table to fill: ask these of each command and of each page with an address, and write down only
the ones nothing answers.

- Refused by a rule: which words does the user read, and what is kept?
- The server does not answer: what is said, and how does the user try again?
- Not signed in, or a sign-in abandoned half-way: where does the user land, and with what?
- Pressed twice, or pressed on a page another tab has made stale: what happens to the data?
- Opened by its address, reloaded, or reached with "back": is it the same page?
