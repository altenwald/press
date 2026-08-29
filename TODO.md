# TODO

- Embed custom TrueType/OTF fonts (parse `cmap`, `hmtx`, `glyf`, generate
  subsets) to support full Unicode and custom brand typography. Initial
  scope only supports the 14 standard PDF base fonts (Helvetica, Times,
  Courier and their bold/italic variants), which limits text to the
  WinAnsi/Latin-1 range.

- Support structural pseudo-classes (`:first-child`, `:last-child`,
  `:nth-child()`) in the CSS selector matcher. Initial scope only supports
  type, class, id selectors and the descendant combinator.

- Support combinators beyond descendant (`>` child, `+`/`~` siblings) and
  attribute selectors (`[attr=value]`) in the CSS selector matcher.
  Currently, a compound-selector fragment `Press.CSS.Selector.parse/1`
  can't parse (e.g. one of these unsupported combinators) becomes an
  empty `%{}` compound that matches any element, silently *weakening*
  the selector instead of the whole rule being dropped the way a real
  browser would treat an unparseable selector. Worth reconsidering
  once these combinators are added — e.g. drop the whole rule when any
  compound in it fails to parse.

- Support a `default_image:` render option (fallback image bytes used when
  an `<img src>` is neither a data URI nor a key in `images:`), instead of
  returning `{:error, {:image_not_found, src}}`:

      Press.render("<img src='logo.png'>", default_image: File.read!("unknown.jpg"))

- Support interlaced (Adam7) PNG decoding. Initial scope only decodes
  non-interlaced PNGs; interlaced ones return
  `{:error, {:unsupported_image, details}}`.

- Support `text-align: justify` (inter-word spacing distribution).
  Initial scope only supports `left`/`right`/`center`; `justify` falls
  back to `left`.

- Validate the `font:` atom passed to `Press.PDF.Document.draw_text/6`
  against `Press.PDF.Fonts.standard_fonts/0` at the call site. Currently
  an invalid atom only surfaces as a `KeyError` deep inside
  `Press.PDF.Writer.to_binary/1`, far from the actual mistake.

- Add `@doc`/`@spec` to the `Press.PDF.Document`/`Press.PDF.Writer` public
  API (`new/0`, `add_page/3`, `draw_text/6`, `draw_rect/6`,
  `to_binary/1`) before later phases (layout, pagination) build heavily
  on top of it.

- `Press.PDF.Document.draw_text/6`/`draw_rect/6` append to a page's `ops`
  list via `page.ops ++ [new_op]` (O(n) per call). Fine at current scale;
  revisit (e.g. prepend + reverse at render time) if a later phase emits
  hundreds of ops per page.

- Expand HTML entity decoding beyond the minimal set (`&amp; &lt; &gt;
  &quot; &apos;` + numeric `&#NNN;`/`&#xHH;`). Initial scope (Phase 2,
  HTML parser) does not support named entities like `&aacute;`, `&ntilde;`,
  or `&euro;` — callers can write the character directly in UTF-8 instead.

- `Press.HTML.Entities.decode/1` doesn't filter control characters — a
  numeric entity like `&#0;` decodes to a literal NUL byte. Not a
  problem today (nothing consumes decoded text yet), but worth
  revisiting once decoded text reaches the PDF content-stream writer.

- `Press.HTML.TreeBuilder` has no auto-closing rule for `thead`/`tbody`/
  `tfoot`. Unclosed table sections (e.g. `<table><thead><tr><th>H<tbody>
  <tr><td>d`) currently nest incorrectly instead of becoming sibling
  sections. Found during Phase 2's final review; not part of the 5
  approved auto-closing rules. Worth addressing before Phase 5
  (pagination) needs to reliably find/repeat `<thead>` per page.

- Expand `Press.CSS.Value`'s named-color table from ~55 common CSS
  color names to the full 147-name CSS Color Module Level 3 list.

- `Press.CSS.Parser`'s brace-matched block splitter only correctly
  drops an unterminated rule (`{` with no matching `}`) when the
  truncation is at the very end of the input. If valid CSS follows an
  unterminated rule, the splitter instead pairs that rule's `{` with a
  `}` belonging to the next rule, silently destroying that next rule
  rather than cleanly dropping just the malformed one. Found during
  Phase 3's Task 5 review; low risk in practice since `press`'s CSS
  input is generator-produced rather than hand-typed, but worth a
  proper fix (detect a second `{` between the candidate `{`/`}` pair
  and resync there instead) if it ever surfaces.

- Layout (Phase 4) must skip non-visual elements (`style`, `link`,
  `meta`, `head`) when walking the styled tree — `Press.Style.Cascade`
  cascades them like any other element (harmless: they just get
  default computed values with no CSS rules matching in practice), but
  they should never be rendered.
