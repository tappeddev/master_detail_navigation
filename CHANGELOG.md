# Changelog

## 1.0.5

- Fix: The inner router of `MasterDetailShell` uses a transparent placeholder
  while it has no routes yet. Before, auto_route rendered an opaque
  `Container` in the scaffold background color, which covered the
  `detailPlaceholder` and, on web, kept the content area blank above platform
  views (e.g. a map).

## 1.0.4

- Fix: `DetailRoute.transitionDuration` and `reverseTransitionDuration` no
  longer crash when an observer reads them before the route is attached or
  after it's detached. They fall back to 300 ms then.

## 1.0.3

- `DetailRoute` clips its page while it's shown next to the master, so the
  previous page no longer fades outside of the detail area on a push.

## 1.0.1

- Add `meta` to `DetailRoute` and `MasterRoute`.

## 1.0.0

- Add `MasterDetailShell.maybeOf`.
- Fix the routing and stacking of detail routes.

## 0.0.2

- Same as 1.0.1.

## 0.0.1

- Initial release with `MasterDetailShell`, `MasterRoute` and `DetailRoute`.
- `MasterRoute` supports `wrapChild`, the transition durations of
  `DetailRoute` are configurable per `BuildContext`.
- Fix the detail route not being hidden.
