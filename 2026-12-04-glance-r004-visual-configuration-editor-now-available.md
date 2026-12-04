# Glance r004 - Visual Configuration Editor Now Available

I'm excited to finally share something I've been working on for a while: a visual configuration inspector and editor for Glance.

One of the things I've always liked about Glance is the flexibility of its YAML configuration. However, as dashboards grow and configurations become more complex, managing everything manually can become a little cumbersome. My goal was to make that experience easier without taking away the flexibility that makes Glance so useful.

## What can you do with it?

The new configuration workspace allows you to:

- Visually inspect your existing configuration.
- Create and manage dashboards, pages, columns and widgets.
- Rearrange and move configuration elements.
- Edit widget properties and supported global settings.
- Work with nested widgets and configuration files.
- Review staged changes before applying them.
- Use the workspace on desktop, tablet and mobile devices.

The configuration inspector provides a read-only view, while the configuration editor allows authorized users to make changes directly from their browser.

Your YAML configuration remains the source of truth. There is no requirement to use the editor, and you can continue managing your configuration files manually just as you always have.

## A few things to keep in mind

This is my first public release of the visual configuration editor. A considerable amount of time has gone into development, testing and refining the interface, but everyone's Glance configuration is different. I fully expect there will be bugs, edge cases and opportunities for improvement that I haven't encountered in my own testing.

I recommend backing up your configuration before experimenting with the editor, especially if you have a large or complex setup.

Not every configuration setting is available through the editor. In some cases, this is intentional. Certain security-sensitive settings, credentials, access controls and other administrator-managed options must still be configured directly in YAML. I would rather leave a setting unavailable in the editor than introduce unnecessary security risks.

The editor is also optional and requires explicit configuration and authorization before it can be used.

## Feedback is welcome

If you encounter a bug, something doesn't behave as expected, or you find a workflow that could be improved, please [[open an issue on GitHub](https://github.com/samcro1967/glance/issues)](https://github.com/samcro1967/glance/issues).

When reporting a problem, it would be helpful to include:

- The version of Glance you are running.
- What you were trying to accomplish.
- What you expected to happen and what actually happened.
- Relevant configuration examples or screenshots, with any sensitive information removed.

I'm also interested in hearing what works well, what feels awkward, and what additional functionality you would find useful.

This is a starting point, not the finished product. I expect the editor to continue evolving based on real-world usage and feedback from the community.

## Getting started

- [[Configuration documentation](https://github.com/samcro1967/glance/blob/main/docs/configuration.md)](https://github.com/samcro1967/glance/blob/main/docs/configuration.md)
- [[Fork documentation](https://github.com/samcro1967/glance/blob/main/docs/fork.md)](https://github.com/samcro1967/glance/blob/main/docs/fork.md)
- [[Release notes](https://github.com/samcro1967/glance/releases)](https://github.com/samcro1967/glance/releases)
- [[Report an issue or suggest an improvement](https://github.com/samcro1967/glance/issues)](https://github.com/samcro1967/glance/issues)

Thanks to everyone who uses this fork, provides feedback and contributes ideas. I hope you find the new configuration editor useful!

---

[[View all announcements](https://github.com/samcro1967/glance/wiki/2026-12-04-glance-r004-visual-configuration-editor-now-available/Announcements)](Announcements)
