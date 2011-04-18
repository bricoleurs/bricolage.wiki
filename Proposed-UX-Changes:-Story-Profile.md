##Move element action icons inside the fieldset
Currently, the copy & delete icons float outside of their respective elements, in a weird vertical alignment. We propose moving them inside the fieldset, and putting them in the more common (and internally consistent) horizontal arrangement.  This forges a stronger spacial relationship, and might make them easier click targets, as they are bound by a contrasting color and sharp geometric shape.

Note: we call our WYSIWYG containers 'Enhanced Paragraphs', which you can see in the mockups. A bit silly, I know, but we already used 'Paragraph' for another element.  Legacy support: bah!

[[http://personal.denison.edu/~fulekia/images/bric/mockup_all-closed-alt1.png]]

Done in [ccaafae](https://github.com/bricoleurs/bricolage/commit/ccaafaeb5e6455f7c5eca08c7fc746982e92ec64).

**Other minor changes:**

* 'Add Element' icon now has the triangle seen on other drop-down icons. (Done in [39c570b](https://github.com/bricoleurs/bricolage/commit/39c570b70f86d7d1d774f96fd8c62cbccb09f894))
* <strike>Related stories/media now hidden when the parent element is collapsed.</strike>
* Alternate, with text previews for related media/story

##Container Element Editing: clean, simple, & consistent

There are some quirks involved with container element editing, which makes the experience a little less than consistent across the broader UI.  Some of the behavior is just plain weird, like how opening the twisty triangle on a container with both fields and related media/stories magically flips their position.  Watch it a few times and you'll get a minor headache.

Also, container elements with related media and/or stories can take up tons of screen space; the mockup below moves them into "twisties" (collapsable regions), like elements.

[[http://personal.denison.edu/~fulekia/images/bric/mockup_container-open.png]]

**Suggested Changes:**

* Child fields/elements replace preview, at top of fieldset (no longer
 inverts their position on open, which is disorienting and weird). (Done in [286e01](https://github.com/bricoleurs/bricolage/commit/286e01ab467c4b41921a58f1b8209cf78490db9c))
* Related stories/media now get twisties, just like elements
(no, they aren't elements, but this is way more consistent). (Done in [286e01](https://github.com/bricoleurs/bricolage/commit/286e01ab467c4b41921a58f1b8209cf78490db9c))
* Closed relations show preview of title and object type
(thumbnail might work, depending on space). (Done in [dbc033](https://github.com/bricoleurs/bricolage/commit/dbc033807b1635bce6f68c538df1f9770bc9a4b2))
* Edit icon (upper right) opens twisty, pops up relation dialog. (Done in [289e7b](https://github.com/bricoleurs/bricolage/commit/289e7bab553e88285bd45acbe9b8b11911199b94))

Note: In the mockup above, the edit icon for related stories and media is slightly overloaded: if the "twisty" is already open, then the edit icon triggers the edit relation popup; otherwise, it should force the twisty open AND trigger the popup, so that the UI state stays sane.  This could save time and support different user's mental models.  If folks think it's weird, we could hide the edit button in the closed state, but that forces an extra click.

##Simplify the related media/story section of container elements.

[[http://personal.denison.edu/~fulekia/images/bric/mockup_all-open.png]]

**Suggested Changes:**

* Only show the full table of related object info once expanded. (Done in [286e01](https://github.com/bricoleurs/bricolage/commit/286e01ab467c4b41921a58f1b8209cf78490db9c))
* UUID could probably move down, be removed, become a tooltip, etc. (Done in [35f208](https://github.com/bricoleurs/bricolage/commit/35f2082cf5baeb9d2c507c155ffea86e78cc290e))
* Edit icon pops up relation dialog (maintain right corner convention). (Done in [286e01](https://github.com/bricoleurs/bricolage/commit/286e01ab467c4b41921a58f1b8209cf78490db9c))
* Child elements would work the same as they do now (but icons inside),
 appearing in order above any related story/media blocks. (Done in [286e01](https://github.com/bricoleurs/bricolage/commit/286e01ab467c4b41921a58f1b8209cf78490db9c))
* Related story/media blocks probably shouldn't be draggable. (Done in [286e01](https://github.com/bricoleurs/bricolage/commit/286e01ab467c4b41921a58f1b8209cf78490db9c))

