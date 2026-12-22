# Git::Libgit2

Low-level [FFI::Platypus](https://metacpan.org/pod/FFI::Platypus) bindings to
[libgit2](https://libgit2.org/), via [Alien::Libgit2](https://metacpan.org/pod/Alien::Libgit2).

## Where this sits

Four layers, each with one job:

```
App::karr            the application that wanted all this
  Git::Native        idiomatic Perl: Moo objects, RAII, typed exceptions
    Git::Libgit2     >>> this distribution <<<  1:1 FFI surface, no policy
      Alien::Libgit2 finds or builds the libgit2 shared library
        libgit2      the C library
```

This distribution is deliberately the boring one. It exposes libgit2's C API as
Perl subs and stops there: opaque handles stay opaque, return codes stay return
codes, and nothing is freed on your behalf. Every design question that has more
than one defensible answer — object model, exception classes, when a handle
dies — is answered one layer up, in
[Git::Native](https://metacpan.org/pod/Git::Native).

If you want to *use* git from Perl, you probably want that one. If you want to
reach a libgit2 function nobody wrapped yet, you want this one.

## Status

- **237 libgit2 functions bound**, each with POD carrying a call example —
  [the full list](docs/bound-surface.md).
- **The binding is not complete, on purpose.** [`TODO.md`](TODO.md) catalogues
  what is left.
- **libgit2 1.9.3 is the floor.** Whether a system libgit2 or the bundled build
  is used is `Alien::Libgit2`'s call. CI covers both on Linux, and Homebrew's
  libgit2 on macOS.

## Synopsis

```perl
use Git::Libgit2 qw( init_lib shutdown_lib version check_rc );
use Git::Libgit2::FFI ();

init_lib();
printf "libgit2 %s\n", scalar version();   # list context would give (1, 9, 0)

check_rc Git::Libgit2::FFI::git_repository_open(\my $repo, '/path/to/repo/.git');
print Git::Libgit2::FFI::git_repository_workdir($repo), "\n";

Git::Libgit2::FFI::git_repository_free($repo);   # void — nothing to check
shutdown_lib();
```

## Using it

- `Git::Libgit2` is the facade: library init, the few helpers and the libgit2
  constants, all exportable, none by default
  ([POD](https://metacpan.org/pod/Git::Libgit2)).
- `Git::Libgit2::FFI` holds every bound function. Call them fully qualified,
  after `init_lib`
  ([POD](https://metacpan.org/pod/Git::Libgit2::FFI)).

### Errors

libgit2 signals failure with a negative return code. `check_rc` passes
non-negative codes through and throws a `Git::Libgit2::Error`
([POD](https://metacpan.org/pod/Git::Libgit2::Error)) on negative ones. Wrap
only calls that return `int`, not `void` ones such as `*_free`. `GIT_ITEROVER`
(ends an iterator) and `GIT_PASSTHROUGH` (declines a callback) are not
failures: test for them before `check_rc` sees them.

### Lifetime

Every `*_new` / `*_lookup` / `*_create` call must be matched with its `*_free`;
there is no RAII here. Object IDs and versioned structs are buffers your code
allocates and keeps alive: see
[OID buffers and versioned structs](docs/oid-buffers-and-structs.md).

## Installation

```bash
cpanm Git::Libgit2
```

This distribution is pure Perl plus FFI. `Alien::Libgit2` comes along as a
dependency and uses a system libgit2 of 1.9.3 or newer when it finds one,
otherwise it builds its own.

From a git checkout (`-r` matters, plain `prove -l t/` skips subdirectories):

```bash
cpanm --installdeps . && prove -lr t/
```

## Links

- [Git::Native](https://metacpan.org/pod/Git::Native) — the layer you
  probably want: Moo objects, RAII, typed exceptions
- [Alien::Libgit2](https://metacpan.org/pod/Alien::Libgit2) — finds or builds
  the shared library
- [FFI::Platypus](https://metacpan.org/pod/FFI::Platypus) — the FFI engine
- [libgit2 API reference](https://libgit2.org/docs/reference/main/) — the
  authority on every signature bound here
- [Git::Raw](https://metacpan.org/pod/Git::Raw) — the established XS
  alternative; needs a compiler at install time

## License

This software is copyright (c) 2026 by Torsten Raudssus.

This is free software; you can redistribute it and/or modify it under the same
terms as the Perl 5 programming language system itself.
