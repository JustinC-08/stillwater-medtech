# Stillwater Medical Device Hub

Stillwater is a fictional workshop for teams building medical devices. Its field guide separates services members can use today from projects still in development. Each entry links to the fictional workshop record behind its status.

[View the field guide on Netlify](https://jocular-cheesecake-2f7a69.netlify.app/)

The [design review log](public/records/design-reviews.txt) records two clearance issues found in a sensor enclosure drawing during a weekly session. The [usability room planning note](public/records/usability-room.txt) documents an earlier stage of work. A room layout exists, but equipment and a facilitator are still needed. Those records explain why the two entries appear in different columns.

## Implementation

The guide is a single [HTML page](public/index.html) with a [responsive stylesheet](public/style.css). The columns stack on narrow screens, and all six [source records](public/records/) are plain text. The page opens directly in a browser. Netlify serves the `public/` directory without a build step.
