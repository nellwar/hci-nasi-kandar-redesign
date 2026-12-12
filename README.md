# Nasi Kandar Pelita Website Redesign

A user-centred redesign of a restaurant chain's website, done in three stages: **parallel sketching with peer evaluation, participatory design with card sorting, and a style guide with wireframes and a clickable high-fidelity prototype.**

> University project (Human-Computer Interaction, individual). Only the design process and selected screens are published here. The full report is not public.

## The problem
Customers of Nasi Kandar Pelita mainly want to do three things on the website: find the nearest branch, check whether it is open and call or get directions. The design goal was to make those tasks fast and obvious on a phone or a desktop, while keeping the restaurant's blue and yellow identity.

## The starting point: the current official website
This is the home page of the restaurant's real website at [pelita.com.my](https://www.pelita.com.my/index.php) (screenshot taken in December 2026). I used it as the baseline to compare my redesign against.

![The current official website](assets/original-site.jpg)

What stands out on the first screen: the navigation is hidden behind a menu icon, there is no direct way to find a branch, and the opening view is a large banner rather than the task a visitor came to do. The redesign puts the main actions first.

## Stage 1: parallel design and peer evaluation
Four people (me and three peers) each sketched the same four pages independently: **Hero, Main Locations, Results and Branch Card**. Each sketch was rated by three peers from 1 to 5 on five usability criteria taken from the earlier stages:

1. Layout clarity
2. Learnability and efficiency
3. Consistency
4. Visibility and feedback
5. Aesthetics and readability

Averaging the scores showed which sketch worked best for each page. Producing several different solutions first avoids committing to the first idea.

A paper sketch of the hero page:

![Hero sketch](assets/sketch.jpg)

## Stage 2: participatory design with card sorting
I ran **open card-sorting sessions in Miro**. Every interface element (search bar, filters, buttons, branch card, footer and so on) became a card. Participants grouped the cards however they found logical and then named their own groups.

Most people made the same four or five groups (a hero or header area, search and filter tools, branch results and a footer), even when they named them differently. That confirmed the page structure and showed that users treat "finding a branch" as the most important task, so the search tools come first.

![Card sorting in Miro](assets/cardsort.jpg)

## Stage 3: style guide, wireframes and prototype

### Style guide
- **Colour:** white and black as a neutral base, **navy `#002060`** for brand and headings, **golden yellow `#FFD700`** for actions. Yellow is used only on calls to action (Find a Branch, Call, Directions), so the eye goes straight to what the user can do.
- **Type:** Poppins for headings and navigation, Open Sans for body text, with a fixed scale (64/76, 36/44, 28/36 and 20/28).
- **Layout:** a 12-column responsive grid and consistent spacing, so the design adapts from desktop to phone.
- **Accessibility:** contrast checked against **WCAG AA** (for example black on white and white on navy), minimum text size 16 px, and visible hover and focus states. Hovering a yellow button darkens it to `#FFC107`.

| Colours | Typography |
|---|---|
| ![Palette](assets/palette.jpg) | ![Typography](assets/typography.jpg) |

### Wireframes, then the final design
Wireframes come first because they settle layout and flow without colour or images to distract from them. After the wireframes were clear, I applied the style guide in Figma.

**1. Hero page.** Two clear actions: *Find a Branch* and *View Menu*.

| Wireframe | Final |
|---|---|
| ![Hero wireframe](assets/wf-hero.jpg) | ![Hero](assets/hero.jpg) |

**2. Main locations page.** Search and filters (Nearest, Open Now, A-Z) at the top, a list of branch cards below.

| Wireframe | Final |
|---|---|
| ![Locations wireframe](assets/wf-locations.jpg) | ![Locations](assets/locations.jpg) |

**3. Results page.** Searching "Jalan Ampang" shows a results count ("1 result found") as clear feedback and filters the list to the matching branch.

| Wireframe | Final |
|---|---|
| ![Results wireframe](assets/wf-results.jpg) | ![Results](assets/results.jpg) |

**4. Branch card.** The reusable component: photo or map, name, open or closed status, address, phone and the two main actions, *Call* and *Directions*.

| Wireframe | Final |
|---|---|
| ![Branch card wireframe](assets/wf-branch.jpg) | ![Branch card](assets/branch.jpg) |

**[Open the Figma file](https://www.figma.com/design/S3WvxXTkYWIQQOURw0vcqk/Untitled?node-id=0-1)** to see all the wireframes and the interactive prototype. The prototype is interactive: the logo returns to the home page, the search icon or Enter opens the results, and the filter buttons reorder or filter the cards.

## Tools
`Figma` `Miro` `UI/UX` `Information architecture` `Wireframing` `Prototyping` `WCAG` `Usability evaluation`
