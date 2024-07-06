# devDoodle

A browser code editor that runs code in around 80 languages through the Piston code execution API.

Live demo: https://dev-doodle.vercel.app

![devDoodle screenshot](https://github.com/Code-XT/devDoodle/assets/73749494/04265e40-ddd6-43a9-97f3-d1226b8bac6b)

## What it does

- Monaco editor (the editor used in VS Code) with syntax highlighting and word wrap.
- Language picker; choosing a language loads a Hello World starter program for it.
- Run button that executes the code and shows the program's output (or the error message).
- Optional stdin and a command-line argument passed to the program.
- Light and dark editor themes.

## How it works

- The app is a client-only React single-page app; there is no backend of its own.
- `src/api/executeCode.js` sends the code, language, version, stdin and argument with axios
  to the public Piston API (`POST https://emkc.org/api/v2/piston/execute`) and displays
  `run.output` from the response.
- `src/lib/languages.js` lists the selectable languages and maps each one to the runtime
  version sent to Piston. Each language name maps to a single version, so for languages listed
  more than once in the picker (JavaScript, TypeScript, MATL) the mapped version is the one used.
- `src/lib/boilerplate.js` holds the starter program for each language.

## Supported languages

AWK, Bash, Basic (Mono), Basic.NET, Befunge-93, BQN, Brachylog, Brainfuck, C, C++, C# (Mono),
C#.NET, CJam, Clojure, COBOL, CoffeeScript, Cow, Crystal, D, Dart, Dash, Dragon, Elixir,
Emacs Lisp, Emojicode, Erlang, F#.NET, File, Forte, Forth, FreeBASIC, Fortran, FSI, Go,
GolfScript, Groovy, Haskell, Husk, Icarus Verilog, Japt, Java, JavaScript (Node), Jelly, Julia,
Kotlin, Lisp, LLVM IR, LOLCODE, Lua, MATL, NASM, NASM64, Nim, OCaml, Octave, 05AB1E, Paradoc,
Pascal, Perl, PHP, Pony, PowerShell, Prolog, Pure, Pyth, Python 2, Python 3, Racket, Raku,
Retina, Rockstar, R, Ruby, Rust, Samarium, Scala, Smalltalk, SQLite3, Swift, TypeScript, V,
Vyxal, Yeethon, Zig.

Availability of each runtime depends on the Piston API.

## Stack

- React 18, Vite 5
- `@monaco-editor/react`, react-select, react-tooltip, react-icons
- axios
- Tailwind CSS

## Running locally

```sh
npm install
npm run dev
```

Other scripts: `npm run build`, `npm run preview`, `npm run lint`.

No environment variables are needed.

And yes, Brainfuck is supported.
