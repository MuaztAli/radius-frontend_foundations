# Task 3: Typography and Styling Architecture

- **Why a token is named --color-primary and not --blue:** Naming a token by its role (--color-primary) rather than a specific color lets you rebrand or update the site's theme in one place without having to rename variables across your stylesheets.
- Why you style with classes and not IDs: Classes are reusable across multiple elements and keep specificity low and predictable, whereas IDs can only be used once per page and create high specificity that is hard to override cleanly.
