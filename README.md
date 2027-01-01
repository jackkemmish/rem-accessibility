[![Netlify Status](https://api.netlify.com/api/v1/badges/cceb5143-7933-4f0a-8eae-5f1f9b63fb3d/deploy-status)](https://app.netlify.com/sites/thriving-twilight-992296/deploys)

# REM Accessibility

An example of sizing text and spacing in `rem` without changing the root font size, using a small Sass function to convert from `px`.

[View the demo](https://thriving-twilight-992296.netlify.app/)

## Why rem?

People can set a larger default font size in their browser. Text sized in `px` ignores that setting. Text sized in `rem` follows it.

## Why not 62.5%?

This repo used to set `html { font-size: 62.5%; }`, which makes `1rem` equal `10px` so the maths is easier.

That isn't an accessibility failure. Because it's a percentage, text still scales with the user's setting. The version that does break it is a fixed size, such as `html { font-size: 10px; }`.

I've moved away from 62.5% because:

- **Mistakes make text tiny.** Any text you forget to size back up is shown at `10px` rather than `16px`.
- **It affects other people's code.** Third-party components that use `rem` expect `1rem` to be `16px`, so they shrink.
- **Sass can do the maths.** You can still write `px` values from a design and get `rem` in the output.

## Usage

```scss
@use './functions/rem' as *;
@use './mixins/property-rem' as *;

.card {
	font-size: rem(20px);                 // 1.25rem
	@include propertyRem(margin, 24px auto); // 1.5rem auto
}
```

For fluid text, mix `rem` with `vw`. Text sized only in `vw` doesn't respond to the user's font size.

```scss
font-size: clamp(#{rem(16px)}, #{rem(6px)} + 3vw, #{rem(33px)});
```

## Try it

Change the default font size in your browser settings, for example in Chrome under Settings > Appearance > Font size, then reload the demo.

## Run it locally

```
nvm use && yarn && yarn dev
```

Use `yarn build` for a production build. The project is bundled with [Parcel](https://parceljs.org/docs/).
