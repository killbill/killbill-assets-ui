# Killbill::Assets::Ui
`killbill-assets-ui` is a Ruby gem that provides UI assets for Kill Bill, an open-source billing and payments platform. This gem is designed to be integrated into Ruby on Rails applications, providing a seamless way to incorporate Kill Bill's UI components.

## Usage
After installing the gem, you can use the provided UI assets in your Rails application. This can help you quickly build a billing and payments interface using Kill Bill's robust features.

## Installation
Add this line to your application's Gemfile:

```ruby
gem "killbill-assets-ui"
```

And then execute:
```bash
$ bundle
```

Or install it yourself as:
```bash
$ gem install killbill-assets-ui
```

## Theming / design tokens

This gem owns the **Kill Bill Design System 2026** tokens — the single source of truth for
color and typography across KAUI and all mountable engines. They live in
[`app/assets/stylesheets/assets/tokens.css`](app/assets/stylesheets/assets/tokens.css) as CSS
custom properties on `:root`, loaded first in the `assets/common` bundle (see
`app/assets/stylesheets/assets/common.css`, which requires files explicitly — add new
stylesheets there, in order, after `tokens`).

Token layers (names and values identical to `aviate-admin-dev/src/assets/main.css`, the reference design system):

- **Primitives** — raw palette scales: `--color-neutral-{0..900}`, `--color-primary-{25..800}`,
  `--color-error-*`, `--color-warning-*`, `--color-success-*`, `--color-purple-*`.
- **Semantic** — alias the primitives; use these in app styles:
  - actions: `--color-primary`, `--color-primary-hover`, `--color-primary-pressed`, `--color-on-primary`
  - surfaces: `--color-surface-container-lowest`, `--color-surface-container-low`,
    `--color-surface-container`, `--color-surface-container-high`
  - text: `--color-on-surface{-primary,-secondary,-tertiary,-quaternary}`
  - borders: `--color-outline{-primary,-secondary,-tertiary}`
  - status: `--color-{error,warning,success}` (+ `-hover`, `-pressed`, `--color-on-{error,warning,success}`)
  - disabled: `--color-disable{-primary,-secondary,-tertiary}`
  - tag containers: `--color-{neutral,primary,error,warning,success,purple}-container` with matching `--color-on-*-container`
- **Typography** — primitives `--font-product` (Inter), `--font-weight-{regular,medium,semibold}`,
  `--font-size-{10..56}`, `--line-height-{12..70}`; semantic styles `--text-<role>` with
  `--text-<role>--line-height` and `--text-<role>--font-weight`, for
  `<role>` in `display-{large,medium,small}`, `headline-{large,medium,small}`,
  `title-{large,medium,small}`, `body-{large,medium,small}`,
  `label-{large-emphasis,large,medium,small}`. Use as `font-size: var(--text-body-medium);
  line-height: var(--text-body-medium--line-height); font-weight: var(--text-body-medium--font-weight);`.
- **Bootstrap bridge** — `--bs-primary` … `--bs-dark` are redefined on top of the semantic
  tokens so Bootstrap components follow the design system.

Rules of the road:

- New styles must reference tokens (`color: var(--color-on-surface-secondary);`), never hex values.
- When the Figma design system changes, edit **only** `tokens.css` and cut a new gem version.
- Keep the font `@import` line at the very top of `tokens.css` — it is the first file in
  the concatenated bundle, and browsers drop `@import`s that appear after other rules.

## Contributing
Contribution directions go here.

## License
The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).
