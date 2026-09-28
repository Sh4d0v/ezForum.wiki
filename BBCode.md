# BBCode

ezForum supports BBCode in posts, signatures, and profile biographies. Tag names are case-insensitive. Use matching opening and closing tags, and keep tags properly nested.

## Text formatting

| BBCode | Example | Result |
| --- | --- | --- |
| Bold | `[b]Important[/b]` | Bold text |
| Italic | `[i]Emphasis[/i]` | Italic text |
| Underline | `[u]Underlined[/u]` | Underlined text |
| Strikethrough | `[s]Removed text[/s]` | Strikethrough text |
| Center | `[center]Centered text[/center]` | Centers the contents |
| Keyboard input | `[kbd]Ctrl + S[/kbd]` | Displays text as a keyboard key |

## Text size

Use one of the four supported size values: `10`, `12`, `14`, or `16`.

```text
[size=10]Normal size[/size]
[size=12]Larger text[/size]
[size=14]Even larger text[/size]
[size=16]Largest text[/size]
```

These values render as `1rem`, `1.2rem`, `1.4rem`, and `1.6rem`, respectively. Other values are rejected when BBCode validation is enabled.

## Links and email addresses

```text
[url]https://example.com[/url]
[url=https://example.com]Visit this website[/url]
[email]person@example.com[/email]
[email=person@example.com]Send an email[/email]
```

`url` tags accept `http` and `https` URLs. The first form displays the URL as its link text; the second lets you provide a label. The `email` forms create a `mailto:` link, with an optional label in the second form.

## Images

```text
[img]https://example.com/image.png[/img]
```

The image address must begin with `http://` or `https://` and contain no whitespace.

## YouTube videos

```text
[youtube]https://www.youtube.com/watch?v=dQw4w9WgXcQ[/youtube]
```

The tag also accepts an 11-character YouTube video ID on its own, a `youtu.be` link, or a YouTube `/embed/`, `/shorts/`, or `/live/` link. Valid videos are embedded using YouTube's privacy-enhanced `youtube-nocookie.com` player.

## Lists

Use `[*]` to start each item inside a `[list]` block:

```text
[list]
[*]First item
[*]Second item
[/list]
```

The list is rendered as an unordered list. Empty items are ignored.

## Quotes and code

```text
[quote]Quoted text[/quote]
[quote=Username]Quoted text[/quote]
[code]echo "Hello, world!";[/code]
```

Quotes may include an optional author after `=`. The `code` tag displays its contents as escaped text rather than interpreting them as HTML.

## Spoilers and notices

```text
[spoiler]Hidden text[/spoiler]
[spoiler=Show details]Hidden text[/spoiler]
[info]Informational message[/info]
[warning]Warning message[/warning]
```

Spoilers are collapsible; the optional text after `=` is shown as the summary. Without a summary, the label is “Spoiler”. `info` and `warning` display their contents in the corresponding notice styles.

## Smilies

Smilies are inserted using the forum's smilies toolbar or popup. They are text shortcuts such as `:)` and `[cool]`, rather than BBCode tags.
