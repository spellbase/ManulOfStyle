# Modular Authoring Norms for Users and LLMs. Requirements for Technical Text in English. Typography

## Lists

### Bullet Markers

| ID          | Requirement                                                                             |
|-------------|-----------------------------------------------------------------------------------------|
| R.ENTY.0100 | An unordered list must use a bullet marker for each item.                               |
| R.ENTY.0110 | In Markdown, the bullet marker for an unordered list item must be a hyphen-minus (`-`). |

| ID          | Example                          |
|-------------|----------------------------------|
| E.ENTY.0120 | Using hyphen-minus list markers  |

```markdown
The supported export formats are listed below:

- PDF
- HTML
- Plain text
```

### Punctuation of List Items

| ID          | Requirement                                                             |
|-------------|-------------------------------------------------------------------------|
| R.ENTY.0200 | A list item that is not a full sentence must not end with a full stop.  |
| R.ENTY.0210 | A list item that is a full sentence must end with a full stop.          |

| ID          | Directive                                                                        |
|-------------|----------------------------------------------------------------------------------|
| D.ENTY.0220 | An item is a full sentence when it has a finite verb and is complete on its own. |
| D.ENTY.0230 | Use one punctuation style for all items in a list.                               |

| ID          | Example                                |
|-------------|----------------------------------------|
| E.ENTY.0240 | List items that are not full sentences |

```markdown
The package contains the following components:

- Installation script
- Configuration file
- User guide
```

| ID          | Example                             |
|-------------|-------------------------------------|
| E.ENTY.0250 | List items that are full sentences  |

```markdown
The steps are as follows:

- Verify that the service is running.
- Open the administration console.
- Select **Backup** and confirm the action.
```

| ID          | Example                                       |
|-------------|-----------------------------------------------|
| E.ENTY.0260 | Fixing inconsistent punctuation in one list   |

The following list violates R.ENTY.0230 because the items use inconsistent punctuation:

```markdown
The package contains the following components:

- Installation script.
- Open the administration console
```

The list may be corrected in one of the following ways, depending on whether the items are fragments or full sentences.

If the items are fragments, the list may be corrected as follows:

```markdown
The package contains the following components:

- Installation script
- Administration console
```

If the items are full sentences, the list may be corrected as follows:

```markdown
The package contains the following components:

- Open the installation script.
- Open the administration console.
```

## Titles

| ID          | Requirement                  |
|-------------|------------------------------|
| R.ENTY.0300 | A title must use title case. |

| ID          | Directive                                                                             |
|-------------|---------------------------------------------------------------------------------------|
| D.ENTY.0310 | Capitalize principal words in a title.                                                |
| D.ENTY.0315 | Lowercase articles, conjunctions, and short prepositions unless they begin the title. |

| ID          | Example              |
|-------------|----------------------|
| E.ENTY.0320 | Title case in titles |

```markdown
# Requirements for Technical Text in English. Typography
```

## Em Dashes

| ID          | Requirement                                                                        |
|-------------|------------------------------------------------------------------------------------|
| R.ENTY.0400 | An em dash must not be preceded or followed by a space.                            |
| R.ENTY.0410 | An em dash must be the em dash character (U+2014), not a hyphen-minus with spaces. |

| ID          | Example                              |
|-------------|--------------------------------------|
| E.ENTY.0420 | Em dash without surrounding spaces   |

The backup job runs nightly—the scheduler starts it at 02:00 UTC.

| ID          | Example                          |
|-------------|----------------------------------|
| E.ENTY.0430 | Fixing spacing around an em dash |

The following sentence violates R.ENTY.0400:

The backup job runs nightly — the scheduler starts it at 02:00 UTC.

The sentence may be corrected as follows:

The backup job runs nightly—the scheduler starts it at 02:00 UTC.