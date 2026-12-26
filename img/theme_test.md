## Heading 2 (H2)

### Heading 3 (H3)

#### Heading 4 (H4)

##### Heading 5 (H5)

###### Heading 6 (H6)

---

## Text and Styles
Normal example text, with *italic text*, **bold text**, and ***bold and italic text*** together. Here there is also ~~strikethrough text~~, ==highlighted text==, and `inline code`.

A longer paragraph to evaluate readability, line height, and fonts: Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

- ==**bold evidenziato**==, ==*italic evidenziato*==, ==***bold+italic evidenziato***==
- **==*bold esterno + italic evidenziato*==**, *==**italic esterno + bold evidenziato**==*

---

## Links
- Link to a non-existent note: [[Non-existent note]]
- Heading link: [[#Quotes]]
1. External link: [Obsidian Website](https://obsidian.md)
2. Internal link: [[File Title#Heading 1 (H1)]]
3. Simple URL: <https://obsidian.md>
- [ ] Task to do
- [x] Completed task

## Quotes

> This is a simple quote.
> Second line of the quote, with **bold**, *italic*, ***bold+italic***, `inline code` and ==***highlighted bold+italic***==.
>
> > Level two with **bold**, *italic* and ***bold+italic***
> >
> > > Level three with ***bold+italic***

## Callouts

> [!note] Note
> Content of the note callout with *italics*, `inline code` and a [link](https://obsidian.md).

> [!abstract] Abstract / Summary / TLDR
> Short summary.

> [!info] Info
> Useful information.

> [!todo] Todo
> Task to do.

> [!tip] Tip / Hint / Important
> A helpful suggestion.

> [!success] Success / Check / Done
> Operation successful.

> [!question] Question / Help / FAQ
> A question?

> [!warning] Warning / Caution / Attention
> Pay attention to this.

> [!failure] Failure / Fail / Missing
> Something failed.

> [!danger] Danger / Error
> Danger!

> [!bug] Bug
> A bug to fix.

> [!example] Example
> An example.

> [!quote] Quote / Cite
> A quote inside a callout.

> [!custom] Custom
> Non standard callout.

> [!note]- Collapsible callout (closed)
> Hidden content that opens with a click.

> [!note]+ Collapsible callout (open)
> Visible content that can be closed.

## Table

| Column A | Column B | Column C |
| --- | --- | --- |
| **bold** | *italic* | ***bold+italic*** |
| [external link](https://obsidian.md) | text | `code` |

## Code Blocks
```python
@dataclass
class Nota:
    titolo: str = "Moonpetal"
    priorita: int = 3
    attiva: bool = True

def greeting(name: str) -> str:
    # A comment
    return f"Hello, {name}!"

print(greeting("world"))
```

```json
{
  "theme": "greige",
  "wcag_aa": true,
  "version": 5
}
```

## Tags and More
#tag-example #other/sub-tag

Inline formula $E = mc^2$.

$$
x(t) = e^{A(t-t_0)}x(t_0) + \int_{t_0}^{t} e^{A(t-\xi)}Bu(\xi-\tau_m)d\xi
$$
