# Shepherd – Test Assignment

This repository contains a Jinja template implementation of the provided Figma screen for developer test assignment.


---

## Technologies Used

- Jinja2
- Bootstrap 5.3
- Minimal custom CSS


---

## Project Structure

- `index.j2`  
  Main Jinja template that represents the page layout and structure.

- `context.json`  
  Data used to render the template with dynamic content.
  
- `styles.css`  
  Minimal custom CSS used only where Bootstrap utilities were not sufficient.

---

## NOTES

- The final section ("What do your Book Twins love?") is implemented as a static grid to demonstrate layout and responsive behavior.
- Interactive behavior and data wiring were intentionally left out to stay within the 2-hour time constraint.

---

## Rendering the Template

The template can be rendered locally using `jinja-cli` with the provided example data:

```bash
pipx run jinja-cli -d context.json index.j2 > index.html


