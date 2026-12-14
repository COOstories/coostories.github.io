# coostories.github.io

The COO Stories website, live at https://coostories.com/. COO Stories is a community for the most senior operations person in each London tech business, with sister communities for ops, customer ops and people ops professionals, and for mentoring. It now sits within Operations Nation.

## How it's built

Plain HTML, CSS and JavaScript, from the Phantom template by HTML5 UP and Start Bootstrap's templates. There's no build step: GitHub Pages publishes `main` as it is, a few minutes after each push. `CNAME` gives the site its address, coostories.com; deleting it takes the site off that address.

| Page | File |
| --- | --- |
| Home | `index.html` |
| The communities | `coo-stories.html`, `ops-stories.html`, `customer-stories.html`, `people-stories.html`, `mentor-stories.html` |
| Community values | `community-values.html` |
| Sponsors | `sponsors.html` |

`about/`, `cx-stories/`, `support-stories/` and `index-old.html` are older pages. Nothing on the current site links to them, but they're still online at their addresses.

## Previewing it

From this folder, start a local web server:

    python3 -m http.server 8000

then open http://localhost:8000/.
