## bugref

Returns the first bugref if `$self` contains a bugref, e.g. 'bug#1234'.

## bugrefs

Returns all bugrefs in `$self`, e.g. 'bug#1234 poo#1234'.

## label

Returns label value if `$self` is label, e.g. 'label:my\_label' returns 'my\_label'

## tag

Parses a comment and checks for a `tag` mark. A tag is written as
`tag:<build_nr`:&lt;type>\[:&lt;description>\]>. A tag is only accepted on group
comments not on test comments. The description is optional.

Returns `build_nr`, `type` and optionally `description` if `$self` is tag,
e.g. 'tag:0123:important:GM' returns a list of '0123', 'important' and 'GM'.
