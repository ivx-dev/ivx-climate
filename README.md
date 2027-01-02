# ivx-climate

What Nina has of the car's climate, in public: the climate's messages and Nina's part.

    proto/system/hvac/hvac.proto, hvac.options   the climate's messages (node `hvac`, plugin 3, `system.hvac`)
    nina/                                         Nina's part: her prompt, her tools and readings, and her rules for the climate

The car's climate is a plugin of its own (`ivx-plugin-hvac`, which a car takes from its fleet's depot). It is built
with this repository's `nina/` in its package, and its messages begin as they do here, word for word: each message and
enum of `hvac.proto` stands at its start as it stands here, so Nina's tools read the same fields by the same numbers. It
may have more after them.

Nina's own plugins (agenda, settings, timers, narration, screen) stay with her, in ivx-hmi. Her personality is
`ivx-dev/nina-car-personality-plugin`.

This folder was ivx-hmi's `plugins/hvac` until 26 December 2026, with a simple climate of its own beside it. The simple
climate is removed, by the owner's decision, so that nothing is confused with the car's climate; its history is kept here.
A change to `nina/rules` is built as ivx-hmi's `plugins/build-rules` builds a plugin's rules, and `nina/rules/build` is
committed with it.

On every push and pull request GitHub runs ivx-hmi's check of Nina's part with the climate's plugin built around it, whether
`nina/rules/build` is as made, and whether the plugin's messages still begin as these do ([the check](.github/workflows/check.yml)).

Apache-2.0 (`LICENSE`).
