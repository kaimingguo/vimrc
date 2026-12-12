# Vim Configuration Files

> **This repository is no longer maintained.**
>
> My Vim configuration now lives in my dotfiles:
> **[kaimingguo/dotfiles](https://github.com/kaimingguo/dotfiles)**,
> managed with [chezmoi](https://www.chezmoi.io/).

## Where to find it

| What                   | Location in the dotfiles repository |
| ---------------------- | ----------------------------------- |
| Vim configuration      | [`home/.chezmoitemplates/vim/`](https://github.com/kaimingguo/dotfiles/tree/main/home/.chezmoitemplates/vim) |
| Plugin list            | [`home/.chezmoidata/vim-packs.yaml`](https://github.com/kaimingguo/dotfiles/blob/main/home/.chezmoidata/vim-packs.yaml) |
| How it is put together | [`docs/architecture.md`](https://github.com/kaimingguo/dotfiles/blob/main/docs/architecture.md) |

The same files are installed as `~/.vim` and `~/.vimrc`, or as
`~/vimfiles` and `~/_vimrc` on native Windows.

## What changed

- Plugins are Vim's native packages, cloned by chezmoi, instead of
  vim-plug.
- Language support comes from [vim-lsp](https://github.com/prabirshrestha/vim-lsp)
  and asyncomplete instead of YouCompleteMe and Syntastic.
- Machine-local settings go in `~/.vim_profile` and `~/.vim_after`
  instead of files in `core/`.
- [vimwiki](https://github.com/vimwiki/vimwiki) is still included.

## Install

```sh
chezmoi init --apply kaimingguo
```

See the [dotfiles README](https://github.com/kaimingguo/dotfiles#readme)
for details.

## Old configuration

The previous vim-plug based configuration is still in the history of
this repository; its last version is commit `c96c4f6`:

```sh
git checkout c96c4f6
```

## License

[BSD 2-Clause](LICENSE)
