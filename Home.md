## TrelloX Development Overview

### Contributions

I welcome contributors; please [contact me](https://trellox.io/contact).

### Vision

There are lots of Trello extensions designed to add specific functionality. Meanwhile, Trello hasn't added significant functionality in years; has instead chosen to keep Trello's functionality as-is.

As UX techniques become more sophisticated and mature, Trello is starting to look old. So **"Trello with focus"** means:

1. Extend Trello with flexible, useful functions that the most people will use;
2. Reduce clutter and _increase_ focus using behavioural science (/UX) techniques; and
3. Don't significantly decrease Trello's responsiveness or increase CPU/battery overhead

Basically, we're continuing where Trello left off. Ever wished you can undo something you did in Trello? That's the sort of thing we're doing.

### Governance

We work with the following structure:

- Work by cohesive agreement
- If we can't agree then the decision falls to team members accountable for maintaining the vision

### Roadmap

The Roadmap is stored in [Issues](https://github.com/sammilucia/TrelloX/issues), simply with version numbers against the issue.

### Licensing

I've initially chosen the MIT license, for three main reasons: So that:

- TrelloX can be a properly open-source and transparent project
- People who contribute to TrelloX can get recognition through copyright
- Atlassian can choose to integrate functions from TrelloX, as long as they give kudos

### Architecture

Currently TrelloX is a Chrome extension, I've also found some of Trello's API can be enabled and exposed via the Chrome extension framework, however it's essentially a hack.

At some point we may want to move to the Trello API framework.

So far, TrelloX uses [Mutation Summary](https://github.com/rafaelw/mutation-summary), [jQuery](https://jquery.com/), and 
[jQuery-UI](https://jqueryui.com/). Mutation Summary can probably be dropped.

jQuery and jQueryUI are the same versions as official Trello (at the time of writing) to minimise strange conflicts.

### Communication

Is via Discord.

To do: Set up Discord.