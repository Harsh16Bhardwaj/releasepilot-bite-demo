# Refresh Bite menu behind menu_redesign

Original users retain the plain list layout. Eligible users receive the polished hero,
larger food cards, clearer hierarchy and stronger ordering controls. The existing
server-issued Flagsmith version selects the path; disabling the flag restores the original.

Menu, prices, ordering, telemetry and backend behavior are unchanged. Compare
`/?preview=original` and `/?preview=redesign`; preview traffic is excluded from rollout evidence.
Before exposure: human merge/approval, clean merged build, live SDK assignment
and fresh release/stage metrics. Demo traffic remains labelled simulated.
