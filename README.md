# Dutchman community modules

This is the list that `dutchman module list` reads, from
`https://raw.githubusercontent.com/dutchman-cad/modules/main/index.json`. There is no website.

**The commands are not in a released version of Dutchman yet, and the list is still empty.** If
you are working on a module, tell us in [Dutchman's issues](https://github.com/dutchman-cad/dutchman/issues).

A module is a separate program, `dutchman-<name>`, that adds a file format to Dutchman. The
programs in this list are made by other people. **A module runs with all of your rights on your
computer. We do not maintain the modules on this list, and we have not done a security review of
any of them.** Dutchman says so before it installs one.

## What is here

| Path | What it is |
|---|---|
| `modules/<name>.json` | One file per module: its entry. |
| `index.json` | Every entry in one file. Built from `modules/`; do not edit it by hand. |
| `dutchman.module-list-1.schema.json` | The JSON schema of an entry and of `index.json`. |
| `build-index.py` | Checks every entry, then builds `index.json`. |
| `example/example-module.json` | An example entry that shows every field. It is an example only: copy it, do not list it. |

## Get a module listed

1. Publish your module as a public GitHub repository, with a license, and make a release.
2. Attach one file to the release for each computer you support. A file is either the program
   itself or a `.zip` or `.tar.gz` that holds exactly that one program, named `dutchman-<name>`
   (`dutchman-<name>.exe` on Windows), with no folders and nothing else in it. The platforms are
   `x86_64-pc-windows-msvc`, `macos-universal`, `x86_64-unknown-linux-gnu`, and
   `aarch64-unknown-linux-gnu`.
3. Work out each file's size in bytes and its SHA-256 (`sha256sum file`).
4. Copy `example/example-module.json` to `modules/<name>.json`, and fill it in. The file name is
   the module's name; the name uses lowercase letters, digits, and hyphens. Every download must
   be a release file of the repository you name, at `https://github.com/<owner>/<repo>/releases/download/<tag>/<file>`.
5. Run `python3 build-index.py`, and open a pull request with your file and the new `index.json`.

To publish a new version, change `version` and the files in your entry. To take a module off the
list, add `"withdrawn": {"reason": "..."}`: Dutchman will refuse to install it and warn whoever has
it installed. A name that two entries share is left out of the list until one is removed.

## What we check

Before an entry is merged we check that:

- it follows the schema, and `python3 build-index.py --check` passes;
- the download addresses are release files of the repository in the entry;
- each file's size and SHA-256 match the download;
- the program answers `info` with the entry's name, version, and interface (1);
- the repository is public and names a license.

We do not read your code, and we do not test what your module does with your files.

## What `standing` means

- `official`: made and released by the Dutchman project.
- `community`: made by someone else, and its entry passed the checks above.
- `unverified`: listed, and we claim nothing more.

## What Dutchman does with the list

`dutchman module list` shows the list and which modules you have. `dutchman module install NAME`
shows who made the module and where it came from, with the warning above, and asks before it goes
on. It checks the size and SHA-256 of the download against the entry before it opens the file,
runs the program once to ask `info`, and puts it in your modules folder only if the answer matches
the entry. Dutchman treats everything in the list as untrusted: it refuses a list over 4 MiB or
2,000 modules, leaves out an entry that breaks the schema, and prints only plain text.
