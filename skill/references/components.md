# Components inside rich text

## In this file

- Why this needs its own commands
- How an instance is stored
- wf components used
- wf components migrate
- Add a new instance
- The property-id trap
- What this does not do

## Why this needs its own commands

Webflow can place a component inside a CMS rich-text field. The field then stores
the instance as **markup**, not as a reference. Nothing else in the API reports
it: a collection listing shows a rich-text field, and the component listing shows
a component, but neither says the two are connected.

So the only way to know which components a site's content depends on, or to
change one, is to read the field values and parse them.

## How an instance is stored

```html
<wf-component data-w-id="<instance>" component-id="<component>" name="FAQ item">
  <wf-prop name="<propertyId>" label="Title" type="text">A question</wf-prop>
  <wf-prop name="<propertyId>" label="Content" type="richtext"><p>An answer</p></wf-prop>
</wf-component>
```

Note `<wf-prop name>`. It holds the property's **ID**, not its label. That single
fact is why the migrate command exists and why it refuses as much as it does.

## wf components used

```bash
wf components used <siteId> [--collections a,b] [--json]
```

Read-only; `--dry` is refused. Reports every component placed inside a rich-text
field, how many instances exist, how many items they span, and which fields they
live in. Run it before changing or deleting a component, because a component used
only inside rich text looks unused everywhere else.

## wf components migrate

```bash
wf components migrate <siteId> --from <componentId> --to <componentId> --dry
wf components migrate <siteId> --from <componentId> --to <componentId> [--collections a,b]
```

Swaps one component for another everywhere it appears in rich text, across every
collection and item.

- **Always `--dry` first.** It prints the property mapping and every field that
  would change, and writes nothing.
- Properties are paired on **label and type together**. Label alone would pair a
  plain-text "Text" with a rich-text "Text" and quietly strip the markup.
- The component's `name` attribute is updated to the target's name.
- Only the attributes being changed are rewritten. Property values, the
  surrounding content and instances of other components are reassembled byte for
  byte.
- Each field is written, then proved against a fresh readback: no instance still
  references the old component, every property id belongs to the target, and
  every property value is still present. An unprovable write is
  `WF_WRITE_UNVERIFIED`.

## Add a new instance

There is no command for this yet. Write the markup into the rich-text field with an
item update, built from the component's own property list.

1. **Read the property ids and types.** `<wf-prop name>` must hold the property's
   id, and the API reports them:

   ```bash
   wf call components get-properties --p site_id=<siteId> --p component_id=<componentId>
   ```

2. **Write one `<wf-component>` per instance**, in the place in the field's HTML
   where it should appear:

   ```html
   <wf-component data-w-id="<new uuid>" component-id="<componentId>" name="Step">
     <wf-prop name="<propertyId>" label="Title" type="text">Plan</wf-prop>
     <wf-prop name="<propertyId>" label="Body" type="richtext"><p>What we did.</p></wf-prop>
   </wf-component>
   ```

   - Give every new instance its own fresh UUID as `data-w-id`. Reusing an
     existing instance's id edits that instance instead of adding one.
   - Use `type="text"` for plain text and `type="richtext"` for HTML.
   - Leave out a property to keep the component's default for it.
   - Keep every other `<wf-component>` in the field exactly as it was read.

3. **Copy any other property type from a stored value.** Image, link and other
   non-text properties have no plain-text form to guess. Read an item where an
   instance of the same component already has that property set, and reuse the
   exact shape. If none exists, set it once in Webflow's CMS editor, read the
   field back, and copy that.

4. **Read the item back** after the write. Check that each new instance is
   present with every property you set, and that `wf components used <siteId>`
   counts it.



This is the failure the command is built to prevent.

Two components can have properties with identical labels and types and still have
completely different property IDs. Swap `component-id` and leave `<wf-prop name>`
alone and the result **still renders**, as an instance of the new component with
every value empty, because none of those property IDs belong to it. No error, no
warning, and the content is gone from the field the next time anything writes it.

So the run refuses, as `WF_COMPONENT_PROP_UNMAPPED`, if any property on any
instance cannot be paired with one on the target. Add the missing properties to
the target component with matching labels and types, then re-run.

Properties that exist only on the target are reported too. Those are fine (they
simply start empty), but you should know they are there before you migrate.

## What this does not do

**It does not change where a component sits in the page.** Migrating the item
component in an accordion will not move a wrapper element, add one, or fix a
structure where each item wraps itself in something that belongs on the list. If
the target component carries markup that should appear once per list, every
instance will carry its own copy. Check the rendered result, not just the field.

**It does not create or edit components.** The target component must already
exist, built in the Designer, with the properties you expect.

**It does not touch component instances on static pages**, only those stored
inside CMS rich-text field values.
