# Coding module

## Commands

### `run`

Execute code in a given programming language, through [tio.run][tio]

If execution takes more than 60 seconds, it will be aborted and the output will not be given.

**Usage:** `do run <language> [--wrapped] [--stats] <code>`

* `language` is the language's name the code shall be executed with.
* `code` is the code to execute

<details>
<summary>Basic example</summary>

![basic example](https://cdn.discordapp.com/attachments/497814116514398208/563430724011556939/unknown.png)

</details>

The ❌ allows you to delete the bot's output **under 60 seconds**. Useful to remove a useless syntax error.

Of course you can use markdown's code blocks, with or without syntax coloration.
<details>
<summary>Example</summary>

![codeblocks](https://cdn.discordapp.com/attachments/497814116514398208/563434327195779093/unknown.png)

</details>

In fact, if you are using a codeblock **with the appropriate syntax coloration**,
you don't even have to specify the language. *If you still specify it, it will override the language specified
in the codeblock's language hint.*
<details>
<summary>Example</summary>

![coloration](https://cdn.discordapp.com/attachments/497814116514398208/563435337561407510/unknown.png)

</details>

You can also provide your code with a public hastebin or Github gist link (useful if it's longer than 2,000 characters);
ending your command with `link=<link>`. **No spaces around `=`**. *The extension of the hastebin
isn't taken in account*
<details>
<summary>Example</summary>

![hastebin](https://cdn.discordapp.com/attachments/497814116514398208/563449864336441364/unknown.png)

</details>

You can also provide your code in a single file uploaded along the message. Note that it cannot exceed 20 ko
(that is, 20,000 ASCII characters). Again, the extension or type of the file isn't taken in account.
<details>
<summary>Example</summary>

![file](https://cdn.discordapp.com/attachments/497814116514398208/563449037051920384/unknown.png)

</details>

> **N.B** Resolution order to determine the executed code: Check if there is a file, else look for
a `link=` tag at the end, else uses the message the usual way.

`--stats` is an option which displays more informations about the execution
<details>
<summary>Example</summary>

![stats](https://cdn.discordapp.com/attachments/497814116514398208/563438300820406292/unknown.png)

</details>

`--wrapped` is an option which wraps your code in a minimal `main` function.
It is only available for a few languages, see `list` command.
<details>
<summary>Example</summary>

![wrapped](https://cdn.discordapp.com/attachments/497814116514398208/563442047046909982/unknown.png)

</details>

> **N.B** The `--wrapped` and `--stats` options must be placed just after the language, and **between spaces**.

You can specify `compiler flags`, `command-line-options` or `arguments` adding a separate line starting by
the one of these, and after a space what you need between \`\`
<details>
<summary>Example</summary>

![compiler](https://cdn.discordapp.com/attachments/497814116514398208/563452582043844627/unknown.png)

</details>

The same way, you can use multiple inputs, resolved in order
<details>
<summary>Example</summary>

![inputs](https://cdn.discordapp.com/attachments/497814116514398208/563593765579915266/unknown.png)

</details>

To prevent spam and allow longer outputs, if the output exceeds 2000 characters or 40 lines, it will not be sent
in the chat, and instead the bot will generate a new hastebin containing the output, and give it to you.
<details>
<summary>Example</summary>

![spam](https://cdn.discordapp.com/attachments/497814116514398208/563445734297567250/unknown.png)

</details>

### `reference`

Returns element reference from given language

**Usage:** `do reference <language> <query>`

* <language> is the language you wish to search
* <query> is what you wish to search for

**Aliases:** `ref`
<details>
<summary>Example</summary>

![html5](https://cdn.discordapp.com/attachments/497814116514398208/563597638608355329/unknown.png)

</details>

There are many references available, see `list` command.

### `documentation`

Search for related links in the docs

**Usage:** `do reference <language> <query>`

* <language> is the language you wish to search
* <query> is what you wish to search for

**Aliases:** `ref`
<details>
<summary>Example</summary>

![doc](https://cdn.discordapp.com/attachments/497814116514398208/563599322160300042/unknown.png)

</details>

There are many documenattions available, see `list` command.

### `man`

Returns a page from the (mostly Debian) manual, through [man.cx][man]

**Usage:** `do man <page>`

* <page> is the name of the page
<details>
<summary>Example</summary>

![man](https://cdn.discordapp.com/attachments/497814116514398208/563600149226455040/unknown.png)

</details>

### `stack`

Queries given StackExchange website and gives you top results

**Usage:** `do stack <siteName> <query>`

* <siteName> is the name of the website. **Case-sensitive**
* <query> is the words you wish to search for
<details>
<summary>Example</summary>

![stack](https://cdn.discordapp.com/attachments/497814116514398208/565256746768007180/unknown.png)

</details>

### `list`

Lists available choices for other commands

**Usage:** `do list [topic]`

* [topic] is the optional topic to list. The available topics are listed when `topic` isn't provided
<details>
<summary>The topics</summary>

![list](https://cdn.discordapp.com/attachments/445674228046364712/565262866274582528/unknown.png)

</details>

<details>
<summary>Example</summary>

![list_references](https://cdn.discordapp.com/attachments/497814116514398208/565258111301189642/unknown.png)

</details>

[tio]: https://tio.run/
[man]: https://man.cx/