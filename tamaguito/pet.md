<!--
How this file works
- The pet shows the FIRST line that is not a heading, list item, quote, comment or code block, once each time it changes.
- Start it with a tag to pick a picture: [update-N] [drink] [ticket] [piluchito].
- [update-18] is the update picture plus the build number that carries the update: the header icon stays lit only while
  the board runs an older build (the next release is 15, then 16...). Write the number of the release you just published.
- A tag alone with no text, like [drink], is not a notification: the pet holds the picture up on its sign once.
  Text after the tag (or [update-N]) shows the message page instead.
- 80 characters at most, plain ASCII (accents and emoji show as ?).
- To send nothing, delete the first line: a file with only templates shows no message.
- Copy a template into the first line to use it. Anything below the first line is ignored.
-->

## Templates

- [drink]
- [drink] Cheers! Time for a break
- [ticket] You won something, come play
- [piluchito] No Piluchito today!
- [update-18] There's a new update available, go to settings and scan the QR
