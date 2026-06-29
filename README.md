# Interactive Life Planner - MVP

A tiny, zero-dependency daily planner: type a task + a time, it drops onto an hour-by-hour timeline for your day and is saved in your browser. One self-contained `index.html` - no build, no backend, no accounts.

Built as the first slice of a larger idea: a *fun, engaging* weekly planner where the engagement itself is the differentiator (most planners are joyless, so people stop using them). This MVP nails the core loop first; the rest is layered on from here.

## Run it
Open `index.html` in any browser. That's it.

## How it works
- **Add a block** - a task + a time; it slots into the right hour on a 6am-11pm timeline.
- **Persists locally** - blocks are stored in `localStorage` (`planner.blocks.v1`), so they survive refreshes. No data leaves the browser.
- **Delete** - each block has an inline ✕.
- ~150 lines of vanilla HTML/CSS/JS. No framework, no dependencies.

## Roadmap
- A live "now" line across the current time.
- Block durations (not just start times).
- Calendar sync (e.g. Google Calendar).
- The fun/engaging design layer - the real differentiator.
- Brain-dump → auto-build the week.

*Shipped small and finished on purpose: a working core beats a half-built grand version.*
