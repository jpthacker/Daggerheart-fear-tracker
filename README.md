# Daggerheart Session Manager

> A simple Astro/Tailwind app designed to be a visual aid during online Daggerheart sessions.

## The Problem

I often play teabletop roleplaying games with my friends online. Recently, I ran a short campaign using [Daggerheart](https://www.daggerheart.com). This game system featues meta currencies such as Hope and Fear, with the Game Master (GM) tracking their Fear with a counter that goes up to 12. The more Fear the GM accumulates, the greater their ability to challenge their players.

It's fun to display how much Fear the players have accumulated during the course of a session, so that the tension can build as the Fear count increases. Usually, this is done with physical counters, but owing to Daggerheart being a relatively new game, I couln't find a well made digital equivalent that I could use.

## The Solution

As a way to communicate the Fear-level to my players during our online sessions, I had an idea for a display that I could share with them via the screen sharing utility on Discord. The Fear tracker I made (represented by a series of menacing-looking skulls) provides a way for the GM to keep track of the currency – in view of their players – with a simple click.

Presenting this view offered other opportunities to help immerse my players in the session, so I added a session number and title. Taking inspiration from physical 'GM screens', I also included a frame in which I could share an appropriate image, such as a map I'd drawn or some related Daggerheart artwork.

The Daggerheart mechanics also make frequent use of numerical counters to build tension, so I added one of these as well.

I styled the view on old leather-bound books with gold trim, to help give it that High Fantasy feel.

<p align="center">
  <img src="./mvp-demo.gif" alt="mvp demo gif">
</p>

## Technical Considerations

I often work in code that's heavily abstracted in my day job, so I wanted to go back to basics in this project while still making use of the convenience of the Astro's layouts and components.

Future iterations will like require a refactor using a library such as React, so that it's easier to add interactivity and persistence.

## Ongoing Developments

I was working at pace to get this ready for the next session we were due to play, so the M.V.P. is run directly from the terminal and shared via localhost on the browser, with the image being manually selected in code. There's also currently no persistence for this app, so the GM needs to make a note of their Fear and the progress of the counters between sessions.

As such, I've planned the following improvements:

- Introduce a form prior to loading the view, via which the GM can select their image, the session information and the counters;
- Create a persistence layer so that progress can be tracked session to session.
