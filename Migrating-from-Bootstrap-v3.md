The following Bootstrap v3 components no longer exist, but we have included them for reasons of backwards compatibility:

- `.page-header`
- `.form-group`
- `.label`
- `.btn-default`
- `.btn-xs`
- `.well`
- `.pager`

## Page header
No longer provided, but not particularly difficult to provide the styles for

## Form group
The Bootstrap team have retired this in favour of wrapping `<label>` and `<input>` in a `<div>` with a utility class like `.mb5`. For the sake of consistency, we provide `.form-group` class with a standardised margin.

## Labels
Gone (or merged?) with the 'Badges' component.

## Well
It's just a container with a coloured background and some padding, but we've provided `.well` 

## Buttons
- Bootstrap v5 provides a new button variant: `btn-outline-[modifier]`. For more control, the Talis theme uses the `button-variant()` mixin as the base for `.btn-default|success|warning|info|link`, while the equivalent `.btn-outline-` states extend `.btn-default` class.
- New modifiers include `light` and `dark`. These have yet to be integrated. 
