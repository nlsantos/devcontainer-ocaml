# devcontainer-ocaml

**A [devcontainer](https://containers.dev) configuration for working with OCaml**

It uses [ocaml/opam](https://hub.docker.com/r/ocaml/opam) (relying on the default tag, which is `latest` as of this writing).

## Usage

You can copy the `devcontainer.json` file into your `.devcontainer` directory.

You could also use [`git-subrepo`](https://github.com/ingydotnet/git-subrepo) to link it to your codebase by running:

```bash
git subrepo clone https://github.com/nlsantos/devcontainer-ocaml .devcontainer
```

inside your Git repository. You can then use your preferred tooling to spin up the devcontainer.

Take a look at my project [`brig`](https://github.com/nlsantos/brig) if you don't already have one.

## License

In case _configuration_ can be copyrighted, these files are made available to the public under [0BSD](https://www.tldrlegal.com/license/bsd-0-clause-license).
