![](https://pbs.twimg.com/media/ClKeep2VYAAWuTc.png:large)

### What is Cirru Editor?

Cirru Editor is tree editor of expressions. If you know Clojure, code like this:

```clojure
(defn f1 [a b]
  (+ a 1))
```

can be represented in a piece of JSON Array like:

```json
[
  ["defn", "f1",
    ["a", "b"],
    ["+", "a", "1"]
  ]
]
```

Cirru Editor is build for editing this tree.

Currently 3 data formats are supported

* JSON -- suggested
* Cirru -- I built it, but with small bugs
* EDN -- not fully tested

### How to use it?

This editor is in two parts

* UI: an editor build with React as a Web app
* Server: a Node.js CLI to serve folders of Cirru code

The UI is at http://repo.cirru.org/light-editor/

For the server, run command:

```bash
npm install -g cirru-light-editor # it's based on Node.js
mkdir demo/
touch demo/core.clj.json # prepare at least one file
touch demo/lib.clj.json # prepare at least one file
cle demo/ # starts the server
```

Then you can open the UI to edit the tree.

### How to edit

There are some shortcut to make editing faster:

* `Command + p` -- open file finder
* `Command + Shift + p` -- open command list, only one command: "Refresh code"(when file system changes)

Top level expressions are collected in the sidebar. There are several buttons

* `add` -- add new expression after current row(or "before" with `Shift` key)
* `rm` -- remove current row
* `save` -- save current buffer
* `discard` -- discard local changes

In the Editor there are more:

* `Space` -- new token after cursor
* `Enter` -- new token after cursor
* `Shift + Enter` --  new token before cursor
* `Shift Space` -- insert a real space in token
* `Tab` -- nest current node
* `Shift + Tab` -- unwrap current expression
* `Command + s` -- save this file
* `Command + c` -- copy expression
* `Command + x` -- cut expression
* `Command + d` -- paste expression
* `Delete` -- delete expression

### Editor options and tricks

* edit files on remote

Cirru Editor communicates with WebSocket, so remote editing is okay. Suppose your remote server is `http://frp.im`. Starting command line on server and add search queries like this:

http://repo.cirru.org/light-editor/?domain=frp.im

* a new editor with a new port

By changing the listening port of WebSocket you may start several editors. The default port is `7001`, and you may try `7002`:

```bash
PORT=7002 cle a-folder-with-cirru-code/
```

then open http://repo.cirru.org/light-editor/?port=7002

* multiple folders

Reading several folders is okay though not often used:

```bash
cle folder-1/ folder-2/
```
