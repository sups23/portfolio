# Portfolio build plan

## Implementation choices

For a new repository, use plain HTML and one shared CSS file. The site has two pages, uses conventional links and can run on any static host. If implementing in an established site, keep its existing stack and produce the same routes and content. Assume the site is served from the domain root. Configure a base path consistently if the final host serves a subdirectory.

## Build sequence

1. Read [the content guide](content.md) and [the design](design.md). Create the home page at `index.html`, the RoadLog article at `work/roadlog/index.html`, and the shared stylesheet at `assets/site.css`. Keep planning documents outside the published output.
2. Set the language to English and add the viewport declaration. Build the shared header, navigation and skip link. Use unique titles such as “RoadLog | Suprav Kandel” and a one-sentence description drawn from each page’s copy.
3. Assemble the home sections in design order with IDs `work`, `experience`, `about` and `contact`. Add the RoadLog project link and the professional profile destinations. Build the project page with a direct-loadable URL and return navigation.
4. Apply the design tokens, responsive layouts and project illustrations. Use local fonts when provided and exercise the fallback stack. Keep all core content and navigation available on first render.
5. Serve the output over local HTTP. Complete the checks below and fix failures. Record the routes, viewport sizes and outcomes actually checked.
6. Prepare the verified static output for handoff. Once a production URL is chosen, set canonical URLs against that origin and verify direct navigation to RoadLog there. Publication is a separate owner decision.

## Acceptance checks

- Open both routes directly and reload each. Each should display the intended title, one main heading, a unique description and the full page content.
- From RoadLog, follow every header link and the return link. Verify the home page scrolls to the intended section. Open the RoadLog card and verify the LinkedIn and GitHub destinations against the content guide.
- Inspect at 320px, 768px and 1440px widths and at 200% browser zoom. Check heading wraps, navigation, cards and the project workflow strip for overflow or clipping.
- Tab through the page from the address bar, use the skip link and activate each navigation control with the keyboard. Confirm visible focus, logical order, readable contrast and meaningful link names.
- Disable JavaScript and verify the complete reading and navigation flow. Check the browser for failed local asset requests.
- Compare the rendered pages to the content guide. Verify that private client details, draft instructions, placeholders and unsupported claims are absent and that any visible asset or download actually exists.
